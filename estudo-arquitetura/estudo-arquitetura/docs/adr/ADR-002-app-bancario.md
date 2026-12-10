# ADR-002 — App Bancário: Monolito Modular

**Status:** Aceito
**Data:** 2026-12-04
**Autor:** Jonas Colin
**Sistemas:** App Bancário

### 1. Contexto de negócio

O App Bancário é o canal principal de um banco digital de varejo. Por ele o cliente consulta saldo e extrato, faz Pix e TED, bloqueia e desbloqueia cartão, contrata empréstimo consignado e aplica em produtos de investimento simples. O objeto do sistema não é informação: é dinheiro de terceiros sob contrato de depósito. Cada linha do extrato precisa ser explicável para o próprio cliente, para a auditoria interna e para o regulador, inclusive meses depois da operação.

O ambiente normativo impõe restrições de projeto. O Banco Central define requisitos de funcionamento do Pix, de segurança de transações, de guarda de registros e de prevenção a fraudes e à lavagem de dinheiro. A Lei Geral de Proteção de Dados limita o uso de dados pessoais e exige base legal, finalidade e rastreamento de acesso. Esta ADR não interpreta essas normas: reconhece que elas mudam com frequência e transformam requisito legal em requisito de software, com prazo de entrada em vigor.

Duas rotinas organizam o dia do banco. A primeira é a autorização em tempo real: o cliente aperta "enviar" e espera resposta curta e definitiva. A segunda é a reconciliação diária, quando o banco confronta seus registros com os sistemas de liquidação e com os parceiros de cartão e fecha o dia contábil. Uma diferença de centavos exige investigação; uma diferença sistêmica pode interromper operações.

O time é pequeno para a responsabilidade: quarenta a setenta engenheiros, em células por área de produto. A evolução de produto é mais lenta do que em um aplicativo de consumo, porque cada mudança passa por análise de risco, homologação e, muitas vezes, comunicação prévia ao regulador. O custo de erro é altíssimo e assimétrico: uma funcionalidade que atrasa duas semanas custa receita; um saldo errado custa confiança, multa e, em cenário extremo, a licença de operação. O contexto premia correção e previsibilidade antes de premiar velocidade de experimentação.

### 2. RNFs críticos priorizados

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 (2011) |
| --- | --- | --- | --- |
| Atomicidade de transferência | 100% das transferências internas debitam e creditam na mesma transação; zero saldo intermediário | P1 | Confiabilidade (tolerância a falhas / capacidade de recuperação) |
| Disponibilidade do Pix | 99,95% ao mês no horário de maior uso; indisponibilidade planejada fora de janela de pagamento | P1 | Confiabilidade (disponibilidade) |
| Latência de autorização | p95 abaixo de 400 ms na autorização, p99 abaixo de 1 s | P1 | Eficiência de desempenho (comportamento temporal) |
| Autenticação forte e segurança de sessão | Fator adicional obrigatório em operação sensível; sessão invalidável em segundos | P1 | Segurança (autenticidade, integridade) |
| Auditabilidade e imutabilidade | 100% das movimentações registradas com autor, origem e horário; registro não editável nem apagável | P1 | Segurança (responsabilização, não repúdio) |
| Privacidade e LGPD | Dado pessoal acessível apenas por finalidade declarada; acesso registrado | P2 | Segurança (confidencialidade) |
| Tolerância a falha parcial com compensação | Falha em parceiro externo não deixa operação pendurada por mais de uma janela de conciliação | P2 | Confiabilidade (tolerância a falhas) |
| Manutenibilidade regulatória | Mudança de regra concentrada em um módulo, com prazo de semanas e não de meses | P2 | Manutenibilidade (modificabilidade, modularidade) |

A disponibilidade do Pix e a atomicidade disputam o topo da fila, e a atomicidade ganha o desempate: um Pix indisponível por vinte minutos gera reclamação; um Pix aplicado em dobro gera prejuízo contábil e suspeita de fraude.

### 3. Atributo decisivo

Segurança e Confiabilidade, na forma de consistência forte, decidem a arquitetura. Nenhum outro atributo compensa a perda de qualquer um dos dois: o sistema move saldos, e saldo é grandeza contábil, sujeita à identidade "débito igual a crédito" em todo instante observável. Consistência eventual no saldo significa aceitar, por um intervalo, um estado em que o dinheiro aparece em dois lugares ou em nenhum. Esse intervalo não é um detalhe de engenharia: é a janela em que um cliente vê saldo errado, saca duas vezes o mesmo valor ou recebe uma cobrança que já foi estornada.

Escalabilidade horizontal extrema perde para consistência transacional porque resolve um problema que o banco ainda não tem, ao preço de criar um problema que ele não pode ter. O volume de um banco digital de varejo, mesmo em pico, é absorvido por um banco relacional bem indexado, com réplica de leitura e escala vertical; o que não é absorvível é uma transferência perdida. Além disso, consistência entre serviços distribuídos exige compensação, saga, idempotência e deduplicação — cada uma uma nova forma de errar. Em um domínio onde o erro é assimétrico, a arquitetura deve reduzir o número de estados intermediários, não multiplicá-los.

Segurança também pesa: um perímetro único de dados, com um ponto único de controle de acesso, é mais fácil de auditar do que dez bancos com dez políticas. A superfície de ataque cresce com o número de credenciais, filas e endpoints.

### 4. Decisão

Adotamos um monólito modular: uma única unidade de deploy, um único banco relacional e transações ACID cobrindo as operações de movimentação. O sistema se organiza em módulos com fronteiras explícitas — contas, transferências e Pix, cartões, crédito, antifraude, notificações e back-office. Cada módulo expõe um contrato interno publicado (interface de aplicação com operações nomeadas e tipos próprios) e nenhum módulo lê ou escreve diretamente nas tabelas de outro. O acesso a dado alheio passa pelo contrato.

A contabilidade vive em um ledger de partidas dobradas append-only. Toda movimentação vira lançamento imutável com débito e crédito correspondentes; correção não altera lançamento, apenas acrescenta lançamento de estorno. O saldo é derivado do ledger, com cache materializado para leitura e verificação periódica contra o somatório dos lançamentos. Essa escolha entrega prova contábil, base para auditoria e um teste de consistência que roda todo dia.

O deploy é único, com feature flags para liberar funcionalidade por cliente ou por segmento e para desligar um módulo problemático sem derrubar o restante. A trilha de auditoria é append-only, fora do alcance de escrita dos módulos de negócio e com registro de quem leu dado sensível. Réplicas de leitura atendem extrato, relatório e consulta gerencial; escrita e autorização vão para o primário, sempre.

"Modular" é o que impede o monolito de apodrecer. Monólito sem fronteira vira emaranhado: qualquer mudança toca qualquer tabela, o teste de uma área quebra por causa de outra e o time perde a previsibilidade. Com contrato interno, dono por módulo e verificação de dependências na integração contínua — um módulo não pode importar o interno de outro — o monolito mantém a coesão e ganha a disciplina que normalmente se atribui a serviços separados. O custo de uma fronteira mal desenhada é uma refatoração; o custo de uma fronteira inexistente é a reescrita.

### 5. Alternativas consideradas e descartadas

| Alternativa | O que ganharia | Por que perdeu | Quando voltaria a ser a escolha |
| --- | --- | --- | --- |
| Microsserviços por domínio | Escala e deploy independentes por área; isolamento de falha por serviço | Exige consistência distribuída justamente na movimentação de saldo; multiplica credenciais, filas e pontos de auditoria para um time de dezenas de engenheiros | Acima de ~100 engenheiros, com times autônomos e domínios com ciclos de mudança muito distintos |
| Event Sourcing / CQRS completo | Histórico completo por construção, leitura otimizada, auditoria natural | Custo de operação e de aprendizado alto; projeções divergentes criam a mesma inconsistência que se quer evitar; o ledger append-only já entrega a maior parte do benefício | Quando a reconstrução de estado por evento for requisito de negócio, não só de auditoria |
| SOA com barramento (ESB) | Reuso de serviços e mediação central de integrações | Barramento vira ponto único de falha e de acoplamento; a lógica de negócio migra para o meio, onde ninguém é dono | Integração com ecossistema legado heterogêneo, de fornecedores distintos, que não pode ser reescrito |
| Monolito "big ball of mud" | Velocidade inicial e simplicidade aparente | Sem fronteira, o custo de mudança cresce até inviabilizar a evolução; auditoria fica impossível de provar | Nunca como escolha deliberada; apenas como estado a ser corrigido |
| Monolito modular (adotada) | Transação única, auditoria central, deploy simples, fronteiras testáveis | Acoplamento de release e limite de escala por unidade | É a escolha atual; revisar pelos gatilhos da seção 9 |

A comparação com o E-commerce é instrutiva: lá, catálogo e pedido toleram consistência eventual; aqui o objeto é saldo, e o cálculo se inverte.

### 6. Consequências

Prós: transferências resolvem em uma transação local, sem saga nem compensação para o caso comum; a auditoria tem uma fonte única e imutável; o ambiente de desenvolvimento é simples de subir; o time inteiro raciocina sobre o sistema; e a mudança regulatória pode ser absorvida em um módulo.

Contras: o release é único, então uma alteração de baixo risco espera a janela de outra área; a escala é da unidade inteira, não do módulo sob pressão; e a fronteira só se sustenta com disciplina de revisão, porque o compilador não impede um atalho.

Dívidas técnicas assumidas: separação física de dados fica adiada (schema único, com prefixo por módulo); o antifraude roda no mesmo processo e disputa CPU com a autorização; a migração de dados históricos para o ledger ainda está incompleta; e a verificação automática de fronteiras cobre dependências de código, não de banco.

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Acoplamento de release: uma mudança trava as demais | Alta | Médio | Feature flags, pipeline com testes por módulo, janela de release diária e rollback rápido |
| Ponto único de falha lógico: defeito derruba autorização e extrato juntos | Média | Alto | Testes de carga e caos no primário, circuit breaker para parceiros, degradação controlada por flag |
| Dificuldade de escalar só o antifraude | Alta | Médio | Módulo preparado para virar processo separado; fila de avaliação assíncrona para casos de baixo risco |
| Fronteira de módulo corroída por atalhos | Média | Alto | Dono por módulo, revisão obrigatória e teste de arquitetura que falha o build |
| Janela de reconciliação estourar em pico | Média | Alto | Conciliação incremental ao longo do dia, não só no fechamento |
| Vazamento de dado pessoal por acesso interno indevido | Baixa | Alto | Acesso por finalidade, registro de leitura e revisão periódica de permissões |

### 7. Rastreabilidade RNF → mecanismo

| RNF P1 | Como a arquitetura atende |
| --- | --- |
| Atomicidade de transferência | Transação ACID única no banco relacional; débito e crédito no mesmo commit; ledger append-only como fonte da verdade |
| Disponibilidade do Pix | Deploy único com réplica de leitura e failover do primário; circuit breaker para parceiros; degradação por flag em vez de queda total |
| Latência de autorização | Chamada local entre módulos, sem salto de rede; índice por conta e por chave Pix; cache de saldo materializado |
| Autenticação forte e segurança de sessão | Ponto único de autenticação e autorização; sessão centralizada e invalidável; fator adicional exigido por política no próprio contrato do módulo |
| Auditabilidade e imutabilidade | Trilha append-only fora da escrita dos módulos de negócio; autor, origem e horário em cada lançamento; estorno em vez de edição |

### 8. Simulação de crise: crescer 10x em 1 mês

Cenário: uma campanha de aquisição multiplica usuários e transações por dez em trinta dias, sem mudança de arquitetura.

O que aguenta: o banco relacional absorve o volume com escala vertical, índices adequados e réplica de leitura para extrato e relatório. O ledger append-only cresce por acréscimo, sem reescrita. A autorização continua sendo chamada local, sem salto de rede.

O que quebra primeiro: os picos de Pix na janela de pagamento, porque a concorrência sobre as mesmas contas dispara e as travas de linha se acumulam; em seguida, a fila de avaliação de crédito, que passa a esperar minutos; por fim, a janela de reconciliação, que deixa de fechar dentro do horário previsto e atrasa o dia contábil. O antifraude, rodando no mesmo processo, começa a competir por CPU com a autorização exatamente no pior momento.

Plano de 30 dias: dias 1 a 5, medir e instrumentar as três filas e o tempo de trava por conta; dias 6 a 12, escalar verticalmente o primário, subir réplicas de leitura adicionais e mover relatórios para elas; dias 13 a 20, tirar o antifraude do caminho crítico, avaliando casos de baixo risco de forma assíncrona e mantendo síncrono apenas o que bloqueia a transação; dias 21 a 30, conciliação incremental ao longo do dia e revisão de índices.

Quebrar em microsserviços às pressas é a pior resposta porque troca um problema de capacidade por um problema de consistência, no momento em que o erro custa mais caro: a movimentação de saldo passaria a atravessar rede, com estados intermediários novos, sem que o time tivesse tempo de projetar compensação, idempotência e observabilidade. A arquitetura atual não é o gargalo dos primeiros trinta dias; a capacidade e a fila são.

### 9. Gatilhos de revisão

1. O time passa de ~100 engenheiros no mesmo repositório, com filas de merge acima de dois dias e releases atrasados por acoplamento entre módulos.
2. O antifraude consome mais de 40% da capacidade do deploy de forma recorrente e precisa de escala própria em horário de pico.
3. O banco entra em três ou mais jurisdições com exigências distintas de residência e retenção de dados.
4. Uma linha de negócio (crédito ou investimentos) ganha ciclo regulatório, SLA ou cadência de release próprios, incompatíveis com o deploy único.

Qualquer um desses sinais reabre esta ADR. Nenhum deles está presente hoje.
