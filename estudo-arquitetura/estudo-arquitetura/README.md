# Estudo de caso — escolha de estilos arquiteturais para três sistemas

**Entrega:** 04/12/2026 · **Integrante:** Jonas Colin · **Status:** Aceito
**Disciplina:** Arquitetura de Software — estudo de caso em grupo, 100% teórico (modelagem, sem código).

Este repositório documenta a escolha de um estilo arquitetural para três sistemas fictícios — um e-commerce, um app bancário e um jogo multiplayer — e, mais importante, o raciocínio que sustenta cada escolha. O documento principal são as três ADRs da Parte 2: contexto, decisão, alternativas descartadas e consequências. Os slides, os diagramas C4 e o roteiro de apresentação completam a defesa oral.

## Sumário

1. [O problema](#1-o-problema)
2. [Decisões em uma tabela](#2-decisões-em-uma-tabela)
3. [Parte 1 — Requisitos não-funcionais](#3-parte-1--requisitos-não-funcionais)
4. [Parte 2 — ADRs](#4-parte-2--adrs)
5. [Parte 3 — Apresentação, C4 e simulação de crise](#5-parte-3--apresentação-c4-e-simulação-de-crise)
6. [Parte 4 — Reflexão](#6-parte-4--reflexão)
7. [Referências](#7-referências)
8. [Publicação](#8-publicação)

---

## 1. O problema

Três sistemas fictícios, um enunciado comum: escolher o estilo arquitetural definitivo de cada um e defendê-lo diante de uma "diretoria". A entrega é 100% teórica — o que se avalia aqui é a qualidade da decisão e da justificativa, não a implementação.

A tentação, nesse tipo de trabalho, é responder com a arquitetura da moda e justificar com adjetivos. Este documento faz o contrário: parte do requisito não-funcional que o negócio não pode violar, identifica qual característica da ISO/IEC 25010 esse requisito ocupa e só então escolhe o estilo. A consequência é que as três respostas são diferentes — e que cada uma tem um preço explícito.

O método tem quatro passos, aplicados igualmente aos três casos:

1. **Contexto** — quem usa, qual a escala, qual a sazonalidade, qual a restrição de orçamento e de time.
2. **RNF com métrica** — uma meta numérica ilustrativa por requisito, priorizada em P1, P2 e P3.
3. **Atributo ISO/IEC 25010** — qual característica vence a disputa e o que aceitamos sacrificar.
4. **Estilo + ADR** — a decisão, as alternativas descartadas, as consequências e os gatilhos que fariam o time revisitar a escolha.

RNF sem métrica é opinião. "Rápido", "seguro" e "escalável" não orientam decisão; p95, taxa de oversell, RTT e janela de reconciliação orientam. Todas as metas deste trabalho são ilustrativas: existem para comparar alternativas e definir critério de aceite, não para simular medições que o grupo não realizou.

## 2. Decisões em uma tabela

| Sistema | Estilo escolhido | RNF que venceu | Atributo ISO/IEC 25010 | O que ganhamos | O que aceitamos pagar |
|---|---|---|---|---|---|
| E-commerce | Microsserviços + Orientado a Eventos | pico de 10x em 1 hora, com deploy independente por squad | Eficiência de desempenho + Confiabilidade | escala e deploy independentes; falha de pagamento não derruba a vitrine | complexidade operacional, consistência eventual fora do dinheiro |
| App Bancário | Monolito Modular | consistência forte e rastreabilidade de cada centavo | Segurança + Confiabilidade | transação única, auditoria imutável, deploy simples | release acoplado e escala por unidade inteira |
| Jogo Multiplayer | Cliente-Servidor autoritativo + Eventos | latência de input→render e sincronização de estado | Eficiência de desempenho | jogo justo (anti-cheat) e responsivo, com falha contida por partida | frota regional, netcode e custo por sessão |

Vista lado a lado, a tabela mostra que arquitetura não é preferência estética: é a tradução de um risco. Onde o risco é perder venda no pico, o sistema se distribui. Onde o risco é um saldo errado, o sistema se concentra. Onde o risco é a sensação de resposta, o servidor vira a única autoridade.

## 3. Parte 1 — Requisitos não-funcionais

Os requisitos abaixo são os que efetivamente restringem a arquitetura. A lista completa — oito RNFs por sistema, a matriz ISO/IEC 25010 com pesos e a tabela de conflitos entre requisitos — está em [docs/01-requisitos-e-rnf.md](docs/01-requisitos-e-rnf.md).

### E-commerce

| RNF crítico | Meta ilustrativa | Atributo ISO/IEC 25010 |
|---|---|---|
| Absorver o pico de campanha | 10x o tráfego nominal em 1 hora, sem fila no checkout | Eficiência de desempenho |
| Busca e página de produto | p95 de 400 ms na busca e 800 ms na página | Eficiência de desempenho |
| Disponibilidade da compra | 99,95% ao mês no checkout | Confiabilidade |
| Correção do estoque | nenhuma venda acima do disponível | Confiabilidade |

**Atributo dominante:** eficiência de desempenho, com confiabilidade como condição de entrada. O pico dura horas e não volta: lentidão no instante da campanha perde receita que nenhuma recuperação posterior recompõe.

### App Bancário

| RNF crítico | Meta ilustrativa | Atributo ISO/IEC 25010 |
|---|---|---|
| Atomicidade da transferência | 100% das operações com efeito tudo-ou-nada | Confiabilidade |
| Disponibilidade do Pix | 99,95% ao mês no horário de maior uso | Confiabilidade |
| Latência de autorização | p95 abaixo de 400 ms | Eficiência de desempenho |
| Auditoria e imutabilidade | 100% das movimentações com autor, origem e horário | Segurança |

**Atributo dominante:** segurança com consistência forte. O erro é assimétrico e irreversível: credencial vazada ou lançamento pela metade não têm desfazer, enquanto uma transferência lenta gera reclamação e nova tentativa.

### Jogo Multiplayer

| RNF crítico | Meta ilustrativa | Atributo ISO/IEC 25010 |
|---|---|---|
| Latência de input→render | abaixo de 100 ms no p95 | Eficiência de desempenho |
| Tick autoritativo | 20 a 30 Hz por partida | Eficiência de desempenho |
| Autoridade contra cheat | o cliente nunca define dano, posição ou resultado | Segurança |
| Escala por partida | 2 mil partidas simultâneas, alocadas em minutos | Eficiência de desempenho |

**Atributo dominante:** eficiência de desempenho, medida em latência e não em vazão. Estado correto entregue tarde é tão inútil quanto estado errado — e autoridade no servidor é o que impede que a economia do jogo vire ficção.

## 4. Parte 2 — ADRs

Cada ADR segue o formato de mercado — contexto, decisão, status e consequências — acrescido de quatro seções que tornam a decisão auditável: alternativas descartadas, rastreabilidade RNF → mecanismo, simulação de crise e gatilhos de revisão.

As três decisões também existem em arquivos separados, para leitura modular: [ADR-001](docs/adr/ADR-001-ecommerce.md), [ADR-002](docs/adr/ADR-002-app-bancario.md) e [ADR-003](docs/adr/ADR-003-jogo-multiplayer.md). O conteúdo é o mesmo deste README.

### ADR-001 — E-commerce: Microsserviços + Orientado a Eventos

**Status:** Aceito · **Data:** 2026-12-04 · **Autor:** Jonas Colin · **Sistemas:** E-commerce

#### Contexto de negócio

O E-commerce é uma loja de varejo generalista. Vende de eletrodoméstico a item de mercado, com margem unitária apertada, e a receita se forma pela combinação de volume de pedidos, mix de produto e frete. O ticket médio é baixo em relação ao custo de aquisição, então custo por pedido e eficiência logística pesam tanto quanto a taxa de conversão. A operação tem seis squads organizados por domínio de negócio — catálogo, checkout, pagamentos, logística, identidade e crescimento — e cada squad responde pelo ciclo completo do próprio fluxo.

A sazonalidade é brutal. A Black Friday concentra uma fatia desproporcional do faturamento anual em poucos dias, e o pico real chega a uma ordem de grandeza acima do tráfego nominal dentro de uma única hora (meta ilustrativa: 10x em 60 minutos). Fora das campanhas, boa parte da capacidade fica ociosa. Esse perfil — vale profundo e curto — encarece a decisão: dimensionar para o pico significa pagar por capacidade parada durante o ano inteiro; dimensionar para a média significa perder venda exatamente no dia em que o trimestre se decide.

Os canais são múltiplos e não evoluem no mesmo ritmo: web, aplicativo próprio e catálogo exposto em marketplace de terceiros. Cada um tem contrato, frequência de mudança e requisito de latência próprios. O pagamento aceita cartão, Pix e boleto, e o boleto é o caso mais desconfortável, porque a confirmação chega de forma assíncrona, horas ou dias depois, num intervalo em que o estoque já pode ter sido reservado para outro comprador. A logística depende de transportadoras parceiras, e a devolução exige estorno financeiro depois que o pedido já foi faturado.

As restrições de projeto apontam em direções opostas. Há uma janela de mercado: novas categorias e novos regimes de promoção precisam entrar no ar antes da próxima campanha, o que favorece squads que entregam sem release coordenado. E existe um orçamento de nuvem limitado, com o custo de infraestrutura precisando caber na margem do pedido, o que pune arquiteturas que multiplicam bancos, tópicos e ferramentas de observabilidade sem critério.

#### RNFs críticos priorizados

As metas abaixo são ilustrativas e servem para comparar alternativas, não como benchmark de mercado. P1 é o que não pode falhar durante a campanha; P2 entra no plano de capacidade e no aceite de cada release; P3 é ajuste contínuo.

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 (2011) |
|---|---|---|---|
| Absorver o pico de campanha | 10x o tráfego nominal em 1h, sem fila no checkout | P1 | Eficiência de Desempenho |
| Latência de busca e página de produto | p95 abaixo de 400 ms na busca e 800 ms na página de produto | P1 | Eficiência de Desempenho |
| Disponibilidade do caminho de compra | 99,95% ao mês em checkout e pagamento (ordem de grandeza) | P1 | Confiabilidade |
| Correção do estoque | nenhuma venda acima do disponível; divergência tolerada por segundos, nunca por minutos | P1 | Confiabilidade |
| Segurança do meio de pagamento | nenhum dado de cartão armazenado na loja; tokenização desde o cliente | P1 | Segurança |
| Isolamento de falha de pagamento | indisponibilidade do adquirente não interrompe catálogo, busca ou carrinho | P2 | Confiabilidade |
| Consistência do catálogo | preço e disponibilidade propagados em até 60 s são aceitáveis | P2 | Confiabilidade |
| Rastreabilidade do pedido | histórico completo de estados consultável em até 5 s, retido por 5 anos | P2 | Manutenibilidade |

#### Atributo de qualidade decisivo

Vencem Eficiência de Desempenho e Confiabilidade, com uma concessão explícita: consistência forte apenas onde circula dinheiro ou se promete mercadoria. Fora desse perímetro, o sistema aceita consistência eventual e paga o preço em convergência monitorada.

O raciocínio é de risco de negócio, não de elegância técnica. Cada 100 ms adicionados ao checkout derrubam conversão de forma perceptível, e o carrinho abandonado no pico não volta: o comprador que vê lentidão na Black Friday compra no concorrente e não retorna na semana seguinte. Do outro lado, um pedido pago sem estoque confirmado custa estorno, taxa de chargeback, atendimento e reputação no marketplace — o tipo de incidente que sobrevive ao dia da campanha. Já um preço de catálogo com trinta segundos de atraso não produz consequência financeira relevante, desde que o checkout reprecifique antes de fechar o pedido.

Por isso a decisão separa dois regimes. Estoque e pagamento exigem decisão forte ou compensação explícita com registro auditável; catálogo, busca, recomendações e notificações operam com consistência eventual, atraso declarado e reconciliação periódica. Quando a consistência eventual ameaça o dinheiro, ela é proibida por desenho, não por disciplina do time.

#### Decisão

Adotamos microsserviços com fronteiras de domínio e comunicação assíncrona por eventos. Os serviços e seus limites:

- **Catálogo** — dono do produto, atributos, preço base e mídia. Não decide disponibilidade nem preço final de campanha.
- **Busca** — índice derivado, somente leitura, reconstruível a partir do catálogo. Não é fonte de verdade de nada.
- **Carrinho** — estado temporário por comprador, tolerante a perda e sem autoridade sobre preço.
- **Pedidos** — dono do ciclo de vida do pedido e orquestrador da saga de compra; é o único que conhece o estado consolidado.
- **Pagamentos** — integração com adquirentes e Pix, tokenização, autorização, captura, estorno e conciliação. Não conhece catálogo.
- **Estoque** — reserva, confirmação e liberação por SKU e por localidade; expõe reserva com prazo, não saldo bruto.
- **Identidade** — autenticação, sessão, perfis e consentimentos; emite credencial para os demais serviços.
- **Notificações** — e-mail, push e avisos de pedido, consumidos por evento e sem bloquear o fluxo de compra.

Na frente, um API Gateway concentra autenticação, limite de taxa e roteamento, com BFF dedicado para web e para aplicativo. No meio, um barramento de eventos no estilo Kafka, com tópicos versionados e schema registry. A busca usa CQRS leve: o modelo de escrita fica no catálogo e o modelo de leitura é o índice denormalizado, alimentado por eventos. Cada serviço tem banco próprio — relacional para pedidos, pagamentos e estoque; chave-valor para carrinho; índice de texto para busca — e nenhum serviço lê o banco do outro. A publicação de eventos usa outbox transacional no banco do serviço, com relay e consumidores idempotentes por identificador de evento, para não perder evento nem duplicar efeito. A saga de compra é orquestrada pelo serviço de Pedidos, com compensações explícitas: liberar reserva, estornar autorização, cancelar nota e avisar o cliente.

A fronteira é o domínio, não a camada técnica, porque camada não tem dono nem ciclo de mudança. Um "serviço de persistência" ou um "serviço de validação" seria compartilhado por todos os squads e passaria a exigir release coordenado a cada mudança de qualquer domínio — exatamente o acoplamento que a decisão quer eliminar. O domínio, ao contrário, tem linguagem própria, limite natural de consistência transacional e um time que responde por ele. Cortar por camada produz dezenas de serviços que mudam juntos; cortar por domínio produz serviços que mudam por motivos diferentes.

#### Alternativas consideradas e por que foram descartadas

| Alternativa | O que ganharia | Por que perdeu aqui |
|---|---|---|
| Monolito Modular | Transações ACID simples, um deploy, custo operacional baixo, refatoração de fronteira barata | Os seis squads colidiriam no mesmo artefato e no mesmo pipeline; a escala é uniforme, e busca e catálogo precisam de escala muito diferente da do checkout. Seria a escolha certa se o time fosse de 5 pessoas |
| SOA clássico com ESB | Contratos mediados, reuso de serviços, governança central | O ESB vira ponto único de falha e gargalo de latência; a lógica de integração se concentra num artefato que ninguém do domínio entende; o custo de operação e licenciamento não cabe no orçamento |
| Monolito com filas assíncronas | Menor custo, assíncrono absorve picos, caminho de migração gradual | Não entrega isolamento de falha: um vazamento de memória ou um deploy ruim derruba catálogo e checkout juntos. A escala continua sendo a do processo inteiro |
| Serverless puro | Escala automática, custo ocioso próximo de zero, operação mínima | Cold start incompatível com p95 de busca; limite de duração prejudica saga longa de boleto; custo imprevisível em pico sustentado de uma hora; acoplamento ao provedor dificulta saída |

Nenhuma dessas alternativas é ingênua: o monolito modular resolve a maior parte dos problemas de uma loja deste porte com uma fração do custo operacional. O monolito modular perdeu por causa do tamanho do time e do formato do pico, não por ser tecnicamente inferior.

#### Consequências

**Prós.** Ganhamos isolamento de falha no caminho de pagamento, escala seletiva nos serviços que realmente veem 10x, e autonomia de deploy por domínio. A busca pode cair sem impedir a compra; o pagamento pode degradar sem derrubar o catálogo; cada squad evolui o próprio serviço sem renegociar release.

**Contras.** Perdemos a transação única. Consistência entre pedido, estoque e pagamento passa a ser coreografada e auditável, o que exige compensação para cada passo. O custo operacional cresce: oito serviços significam oito pipelines, oito políticas de banco, oito conjuntos de dashboards e alertas. O diagnóstico de um pedido atravessa vários sistemas, e a depuração local de um fluxo completo deixa de existir.

**Dívidas técnicas assumidas de forma consciente:** contratos de evento versionados manualmente no início; saga com compensação implementada caso a caso antes de existir biblioteca interna; observabilidade construída depois dos serviços, não junto; e ambiente de desenvolvimento integrado que cobre apenas o caminho feliz.

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Saga sem compensação deixa pedido órfão (reserva presa, pagamento autorizado sem pedido) | Média | Alto | Monitorar transações órfãs por tempo de espera; reconciliação diária; alerta de reserva expirada sem pedido |
| Evento duplicado ou fora de ordem gera efeito duplo | Alta | Médio | Consumidor idempotente por identificador; versão de agregado no evento; descarte de evento antigo |
| Divergência de estoque entre reserva e baixa real | Média | Alto | Reserva com prazo e liberação automática; reconciliação contra o inventário físico; bloqueio de venda acima do disponível |
| Explosão de serviços e custo de observabilidade fora de controle | Média | Médio | Catálogo de serviços com dono obrigatório; orçamento de telemetria por serviço; revisão trimestral |
| Acoplamento por contrato de evento sem versionamento | Média | Alto | Schema registry com compatibilidade retroativa; tópico novo em vez de quebra no existente |
| Latência do checkout crescendo pelo encadeamento de chamadas síncronas | Alta | Alto | Limite de chamadas síncronas no caminho crítico; pré-cálculo de frete e imposto; assíncrono onde possível |

#### Rastreabilidade RNF → mecanismo

| RNF P1 | Componente ou mecanismo que atende | Como o time verifica |
|---|---|---|
| Pico de 10x em 1h | Escala horizontal por serviço, BFF e cache de leitura; consumidores em grupos com partições dimensionadas | Ensaio de carga trimestral no caminho de compra, com meta de 30% de folga |
| Latência de busca e produto | Índice denormalizado com CQRS leve, cache de página e pré-cálculo de atributos | Medição de p95 por painel, com alerta antes do limite |
| Disponibilidade do checkout | Serviços independentes, timeout e circuit breaker nas chamadas externas, degradação controlada | Teste de caos mensal derrubando pagamento e busca |
| Correção do estoque | Reserva com prazo no serviço de Estoque, confirmação transacional com outbox, liberação automática | Reconciliação diária e alerta de venda acima do disponível |
| Segurança do pagamento | Tokenização no cliente, gateway sem trânsito de PAN, credenciais por serviço | Revisão de escopo de dados e teste de vazamento em cada release do serviço |

#### Simulação de crise: crescer 10x em um mês

O que aguenta sem mudança: o caminho de leitura. Catálogo e busca escalam horizontalmente, o índice é reconstruível e o cache absorve a maior parte do tráfego de campanha. O gateway e as Notificações, stateless, acompanham o crescimento com réplica adicional.

O que quebra primeiro é o banco de Pedidos: escrita concentrada, pool de conexões saturado e índices crescendo durante a campanha. Em seguida quebra a partição quente do barramento, quando a chave de partição escolhida (por SKU, por exemplo) concentra um item viral numa única partição e o consumo atrasa. Depois vem a contenção no Estoque, com muitas transações disputando a mesma linha do mesmo SKU. O custo aparece por último e cobra a conta: réplicas, egress de dados, retenção de logs e traces multiplicam o gasto mensal.

Plano de 30 dias em quatro semanas. Semana 1: medir com carga real, instrumentar o caminho de compra e cortar desperdício — cache, consultas repetidas, payload grande. Semana 2: banco de Pedidos — pooler, particionamento por data, réplica de leitura para consulta de histórico. Semana 3: barramento e estoque — aumentar partições com tópico novo, trocar a chave de partição para o identificador do pedido, adotar reserva otimista com reconciliação. Semana 4: ensaio de pico e caos, ajuste de limites de taxa e congelamento de mudanças na véspera.

Custo estimado: 3 a 5 vezes o gasto mensal de infraestrutura atual, ordem de grandeza, sem contrato cotado. É estimativa, não orçamento. Nenhum passo do plano muda a fronteira dos serviços: o gargalo é capacidade e configuração, não desenho de domínio.

#### Gatilhos de revisão

- Serviços sem dono definido passarem de 40, ou o número de serviços crescer mais rápido que o número de squads.
- Custo de observabilidade passar de 20% do custo total de infraestrutura por dois meses consecutivos (limite ilustrativo).
- Qualquer pedido pago sem reserva de estoque confirmada, ou divergência de estoque acima de 0,1% dos pedidos no mês.
- Time de engenharia cair abaixo de 15 pessoas ou os squads serem consolidados em menos de três.


### ADR-002 — App Bancário: Monolito Modular

**Status:** Aceito · **Data:** 2026-12-04 · **Autor:** Jonas Colin · **Sistemas:** App Bancário

#### Contexto de negócio

O App Bancário é o canal principal de um banco digital de varejo. Por ele o cliente consulta saldo e extrato, faz Pix e TED, bloqueia e desbloqueia cartão, contrata empréstimo consignado e aplica em produtos de investimento simples. O objeto do sistema não é informação: é dinheiro de terceiros sob contrato de depósito. Cada linha do extrato precisa ser explicável para o próprio cliente, para a auditoria interna e para o regulador, inclusive meses depois da operação.

O ambiente normativo impõe restrições de projeto. O Banco Central define requisitos de funcionamento do Pix, de segurança de transações, de guarda de registros e de prevenção a fraudes e à lavagem de dinheiro. A Lei Geral de Proteção de Dados limita o uso de dados pessoais e exige base legal, finalidade e rastreamento de acesso. Esta ADR não interpreta essas normas: reconhece que elas mudam com frequência e transformam requisito legal em requisito de software, com prazo de entrada em vigor.

Duas rotinas organizam o dia do banco. A primeira é a autorização em tempo real: o cliente aperta "enviar" e espera resposta curta e definitiva. A segunda é a reconciliação diária, quando o banco confronta seus registros com os sistemas de liquidação e com os parceiros de cartão e fecha o dia contábil. Uma diferença de centavos exige investigação; uma diferença sistêmica pode interromper operações.

O time é pequeno para a responsabilidade: quarenta a setenta engenheiros, em células por área de produto. A evolução de produto é mais lenta do que em um aplicativo de consumo, porque cada mudança passa por análise de risco, homologação e, muitas vezes, comunicação prévia ao regulador. O custo de erro é altíssimo e assimétrico: uma funcionalidade que atrasa duas semanas custa receita; um saldo errado custa confiança, multa e, em cenário extremo, a licença de operação. O contexto premia correção e previsibilidade antes de premiar velocidade de experimentação.

#### RNFs críticos priorizados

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

#### Atributo decisivo

Segurança e Confiabilidade, na forma de consistência forte, decidem a arquitetura. Nenhum outro atributo compensa a perda de qualquer um dos dois: o sistema move saldos, e saldo é grandeza contábil, sujeita à identidade "débito igual a crédito" em todo instante observável. Consistência eventual no saldo significa aceitar, por um intervalo, um estado em que o dinheiro aparece em dois lugares ou em nenhum. Esse intervalo não é um detalhe de engenharia: é a janela em que um cliente vê saldo errado, saca duas vezes o mesmo valor ou recebe uma cobrança que já foi estornada.

Escalabilidade horizontal extrema perde para consistência transacional porque resolve um problema que o banco ainda não tem, ao preço de criar um problema que ele não pode ter. O volume de um banco digital de varejo, mesmo em pico, é absorvido por um banco relacional bem indexado, com réplica de leitura e escala vertical; o que não é absorvível é uma transferência perdida. Além disso, consistência entre serviços distribuídos exige compensação, saga, idempotência e deduplicação — cada uma uma nova forma de errar. Em um domínio onde o erro é assimétrico, a arquitetura deve reduzir o número de estados intermediários, não multiplicá-los.

Segurança também pesa: um perímetro único de dados, com um ponto único de controle de acesso, é mais fácil de auditar do que dez bancos com dez políticas. A superfície de ataque cresce com o número de credenciais, filas e endpoints.

#### Decisão

Adotamos um monólito modular: uma única unidade de deploy, um único banco relacional e transações ACID cobrindo as operações de movimentação. O sistema se organiza em módulos com fronteiras explícitas — contas, transferências e Pix, cartões, crédito, antifraude, notificações e back-office. Cada módulo expõe um contrato interno publicado (interface de aplicação com operações nomeadas e tipos próprios) e nenhum módulo lê ou escreve diretamente nas tabelas de outro. O acesso a dado alheio passa pelo contrato.

A contabilidade vive em um ledger de partidas dobradas append-only. Toda movimentação vira lançamento imutável com débito e crédito correspondentes; correção não altera lançamento, apenas acrescenta lançamento de estorno. O saldo é derivado do ledger, com cache materializado para leitura e verificação periódica contra o somatório dos lançamentos. Essa escolha entrega prova contábil, base para auditoria e um teste de consistência que roda todo dia.

O deploy é único, com feature flags para liberar funcionalidade por cliente ou por segmento e para desligar um módulo problemático sem derrubar o restante. A trilha de auditoria é append-only, fora do alcance de escrita dos módulos de negócio e com registro de quem leu dado sensível. Réplicas de leitura atendem extrato, relatório e consulta gerencial; escrita e autorização vão para o primário, sempre.

"Modular" é o que impede o monolito de apodrecer. Monólito sem fronteira vira emaranhado: qualquer mudança toca qualquer tabela, o teste de uma área quebra por causa de outra e o time perde a previsibilidade. Com contrato interno, dono por módulo e verificação de dependências na integração contínua — um módulo não pode importar o interno de outro — o monolito mantém a coesão e ganha a disciplina que normalmente se atribui a serviços separados. O custo de uma fronteira mal desenhada é uma refatoração; o custo de uma fronteira inexistente é a reescrita.

#### Alternativas consideradas e descartadas

| Alternativa | O que ganharia | Por que perdeu | Quando voltaria a ser a escolha |
| --- | --- | --- | --- |
| Microsserviços por domínio | Escala e deploy independentes por área; isolamento de falha por serviço | Exige consistência distribuída justamente na movimentação de saldo; multiplica credenciais, filas e pontos de auditoria para um time de dezenas de engenheiros | Acima de ~100 engenheiros, com times autônomos e domínios com ciclos de mudança muito distintos |
| Event Sourcing / CQRS completo | Histórico completo por construção, leitura otimizada, auditoria natural | Custo de operação e de aprendizado alto; projeções divergentes criam a mesma inconsistência que se quer evitar; o ledger append-only já entrega a maior parte do benefício | Quando a reconstrução de estado por evento for requisito de negócio, não só de auditoria |
| SOA com barramento (ESB) | Reuso de serviços e mediação central de integrações | Barramento vira ponto único de falha e de acoplamento; a lógica de negócio migra para o meio, onde ninguém é dono | Integração com ecossistema legado heterogêneo, de fornecedores distintos, que não pode ser reescrito |
| Monolito "big ball of mud" | Velocidade inicial e simplicidade aparente | Sem fronteira, o custo de mudança cresce até inviabilizar a evolução; auditoria fica impossível de provar | Nunca como escolha deliberada; apenas como estado a ser corrigido |
| Monolito modular (adotada) | Transação única, auditoria central, deploy simples, fronteiras testáveis | Acoplamento de release e limite de escala por unidade | É a escolha atual; revisar pelos gatilhos da seção 9 |

A comparação com o E-commerce é instrutiva: lá, catálogo e pedido toleram consistência eventual; aqui o objeto é saldo, e o cálculo se inverte.

#### Consequências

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

#### Rastreabilidade RNF → mecanismo

| RNF P1 | Como a arquitetura atende |
| --- | --- |
| Atomicidade de transferência | Transação ACID única no banco relacional; débito e crédito no mesmo commit; ledger append-only como fonte da verdade |
| Disponibilidade do Pix | Deploy único com réplica de leitura e failover do primário; circuit breaker para parceiros; degradação por flag em vez de queda total |
| Latência de autorização | Chamada local entre módulos, sem salto de rede; índice por conta e por chave Pix; cache de saldo materializado |
| Autenticação forte e segurança de sessão | Ponto único de autenticação e autorização; sessão centralizada e invalidável; fator adicional exigido por política no próprio contrato do módulo |
| Auditabilidade e imutabilidade | Trilha append-only fora da escrita dos módulos de negócio; autor, origem e horário em cada lançamento; estorno em vez de edição |

#### Simulação de crise: crescer 10x em 1 mês

Cenário: uma campanha de aquisição multiplica usuários e transações por dez em trinta dias, sem mudança de arquitetura.

O que aguenta: o banco relacional absorve o volume com escala vertical, índices adequados e réplica de leitura para extrato e relatório. O ledger append-only cresce por acréscimo, sem reescrita. A autorização continua sendo chamada local, sem salto de rede.

O que quebra primeiro: os picos de Pix na janela de pagamento, porque a concorrência sobre as mesmas contas dispara e as travas de linha se acumulam; em seguida, a fila de avaliação de crédito, que passa a esperar minutos; por fim, a janela de reconciliação, que deixa de fechar dentro do horário previsto e atrasa o dia contábil. O antifraude, rodando no mesmo processo, começa a competir por CPU com a autorização exatamente no pior momento.

Plano de 30 dias: dias 1 a 5, medir e instrumentar as três filas e o tempo de trava por conta; dias 6 a 12, escalar verticalmente o primário, subir réplicas de leitura adicionais e mover relatórios para elas; dias 13 a 20, tirar o antifraude do caminho crítico, avaliando casos de baixo risco de forma assíncrona e mantendo síncrono apenas o que bloqueia a transação; dias 21 a 30, conciliação incremental ao longo do dia e revisão de índices.

Quebrar em microsserviços às pressas é a pior resposta porque troca um problema de capacidade por um problema de consistência, no momento em que o erro custa mais caro: a movimentação de saldo passaria a atravessar rede, com estados intermediários novos, sem que o time tivesse tempo de projetar compensação, idempotência e observabilidade. A arquitetura atual não é o gargalo dos primeiros trinta dias; a capacidade e a fila são.

#### Gatilhos de revisão

1. O time passa de ~100 engenheiros no mesmo repositório, com filas de merge acima de dois dias e releases atrasados por acoplamento entre módulos.
2. O antifraude consome mais de 40% da capacidade do deploy de forma recorrente e precisa de escala própria em horário de pico.
3. O banco entra em três ou mais jurisdições com exigências distintas de residência e retenção de dados.
4. Uma linha de negócio (crédito ou investimentos) ganha ciclo regulatório, SLA ou cadência de release próprios, incompatíveis com o deploy único.

Qualquer um desses sinais reabre esta ADR. Nenhum deles está presente hoje.


### ADR-003 — Jogo Multiplayer: Cliente-Servidor Autoritativo + Orientado a Eventos

**Status:** Aceito · **Data:** 2026-12-04 · **Autor:** Jonas Colin · **Sistemas:** Jogo Multiplayer

#### Contexto de negócio

O Jogo Multiplayer é um jogo de ação em arena, 4 contra 4, com partidas de 8 a 15 minutos, matchmaking por habilidade, ranking competitivo por temporada, loja de cosméticos e progressão de perfil. A receita vem da venda de cosméticos e do engajamento recorrente das temporadas; nenhuma das duas existe sem partidas que as pessoas queiram jogar de novo.

A retenção depende de o jogo "sentir" certo. O jogador julga a qualidade pelo intervalo entre apertar um botão e ver a reação na tela e pelo quanto o mundo parece sólido e justo: se o tiro acerta onde a mira estava, se o adversário não teleporta, se a morte foi legítima. Um jogo de arena com 60 quadros por segundo no cliente e resposta pior que a de um concorrente perde o jogador na primeira sessão, antes de qualquer discussão sobre preço de cosmético.

Anti-cheat é requisito de produto, não item de infraestrutura. A economia do jogo é cosmética, e o ranking é a moeda social da comunidade. Um cliente que decide o resultado da partida transforma o ranking em ficção e destrói a confiança que sustenta a loja e as temporadas. A posição do grupo é que a autoridade sobre o estado do jogo não é negociável por desempenho.

O negócio tem um padrão de carga agudo e previsível: o lançamento de temporada concentra a audiência em poucas horas, e o pico passa. Fora dos picos, manter frota dedicada parada custa caro; no pico, fila de matchmaking e partidas ruins custam mais caro ainda. A audiência é geograficamente distribuída, com jogadores em várias regiões e latências de rede muito diferentes, e a experiência é sensível a essa distância.

Por fim, a maior parte do produto não é a partida. Perfil, loja, ranking, histórico, temporadas e progressão são sistemas de leitura e escrita administrativa, com requisitos de consistência e disponibilidade diferentes dos da simulação. A decisão de arquitetura precisa separar esses dois mundos em vez de tratá-los como um só.

#### Requisitos não funcionais críticos priorizados

A tabela abaixo ordena os requisitos que efetivamente restringem a arquitetura. As metas são ilustrativas, na ordem de grandeza que o grupo adotou para comparar alternativas; não são medições de um produto real.

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 (2011) |
| --- | --- | --- | --- |
| Latência de input→render | < 100 ms fim-a-fim no p95, considerando a região do jogador | P1 | Eficiência de Desempenho |
| Tick rate do servidor | 20–30 Hz de simulação autoritativa por partida | P1 | Eficiência de Desempenho |
| Sincronização de estado | divergência perceptual invisível, com correção de predição abaixo de um personagem na maior parte dos casos | P1 | Eficiência de Desempenho |
| Tolerância a perda de pacote e jitter | partida jogável com 3–5% de perda e jitter de 30–50 ms | P1 | Confiabilidade |
| Autoridade contra cheat | o cliente nunca define dano, posição final, itens ou resultado | P1 | Segurança |
| Disponibilidade do matchmaking | 99,9% ao mês para entrar na fila e ser pareado | P2 | Confiabilidade |
| Escalabilidade horizontal por partida | capacidade adicional em minutos, sem duas partidas disputando o mesmo processo | P1 | Eficiência de Desempenho (capacidade) |
| Custo por sessão | custo de computação por partida dentro de uma faixa por região | P2 | Eficiência de Desempenho (utilização de recursos) |

#### Atributo decisivo

Eficiência de Desempenho, na forma de latência, vence a disputa. Em um jogo de ação, a sensação de resposta é o produto: não há funcionalidade que compense um tiro que sai tarde. Toda decisão estrutural seguinte é avaliada por quanto ela adiciona ao caminho entre o input e o quadro renderizado.

O atributo que cede é a consistência forte do estado da partida. Se o cliente precisa prever o movimento antes de o servidor confirmar, ele opera temporariamente com uma cópia divergente da verdade. Aceitamos essa divergência porque ela é de curta duração, mensurável e corrigível: o servidor continua sendo a fonte da verdade, e o cliente reconcilia a cada snapshot. O que não aceitamos é transformar essa divergência em regra, como faria um modelo em que o cliente informa sua posição final e o servidor apenas acredita. Consistência perceptual, não consistência transacional, é o alvo dentro da partida.

Segurança e autoridade não são negociáveis porque o custo do ataque recai sobre a economia inteira. Uma posição validada pelo cliente permite teleporte, aimbot e duplicação de itens; o ranking perde sentido, a temporada perde credibilidade e a loja perde a base que a justifica. Preferimos perder alguns milissegundos de fidelidade a admitir um cliente com voto sobre o resultado. Essa é a razão pela qual o modelo P2P puro sai da mesa principal, e não por preferência estética.

#### Decisão

Adotamos servidor autoritativo com simulação em tick. O servidor de partida roda a simulação em 20–30 Hz (meta ilustrativa), aplica os inputs recebidos na ordem correta e publica o estado resultante. O cliente renderiza a 60 quadros por segundo ou mais, mas o faz interpolando snapshots passados e prevendo localmente o próprio movimento; quando a confirmação do servidor chega divergente, o cliente reconcilia. O tráfego é reduzido com snapshot completo na entrada da partida e deltas a partir daí, com confirmação de recebimento e reenvio seletivo do que se perdeu.

Cada partida é uma unidade de implantação isolada em servidor dedicado regional, criado sob demanda pelo orquestrador e descartado ao final. Um gateway de sessão autentica, mantém a conexão persistente e encaminha o jogador ao servidor da partida. O matchmaking consome fila por região e por faixa de habilidade, e devolve ao jogador um servidor já provisionado; a alocação é elástica, guiada pela demanda de partidas simultâneas, e não por servidores fixos por região. Um problema em uma partida não derruba outra: o raio de explosão é a própria partida.

P2P fica restrito a voz. Ele resolve bem o áudio entre oito jogadores e não carrega estado de jogo; qualquer uso além disso devolve ao cliente a autoridade que a decisão anterior recusou.

Os sistemas fora da partida — perfil, loja, ranking, temporadas, histórico — ficam desacoplados por eventos. A partida publica um evento de resultado; o serviço de ranking, o de progressão e o de histórico consomem esse evento de forma assíncrona, idempotente e eventualmente consistente. A loja é transacional e não participa da simulação. Isso permite que a partida escale e falhe sem arrastar a loja, e que a loja mude sem tocar no servidor de jogo.

##### A fronteira: tempo real dentro da partida, eventual fora dela

Dentro da partida, coerência forte e ordem total: um servidor, um tick, uma verdade. Fora dela, o tempo real não importa: um ranking que atualiza alguns segundos depois da partida é aceitável, e um pedido de compra repetido deve ser idempotente, não rápido. A fronteira é explícita para evitar duas armadilhas: simular a partida em serviços distribuídos, o que introduz latência e ordenação parcial onde não há espaço para elas, e tratar ranking e loja como parte do servidor de jogo, o que acopla o pico da temporada à disponibilidade da economia.

#### Alternativas consideradas e descartadas

| Alternativa | O que ganharia | Por que perdeu | Em que cenário voltaria |
| --- | --- | --- | --- |
| P2P puro com lockstep/determinístico | custo de servidor quase nulo e latência direta entre jogadores | cada cliente é autoridade sobre sua parte; cheat é indetectável e a divergência de simulação é cara de reconciliar em 4v4 | jogo cooperativo de dois jogadores, ou partidas em turnos, sem ranking competitivo |
| Cliente-servidor com estado no cliente (não autoritativo) | netcode simples e barato, com pouca banda de subida | entrega o resultado ao cliente; qualquer modificação vira vantagem competitiva e corrompe o ranking | protótipo fechado, demonstração interna ou modo solo |
| Microsserviços para a simulação da partida | escala independente por função e times separados | a simulação é uma unidade coerente de estado com laço de tempo curto; distribuir adiciona saltos de rede e ordenação parcial no caminho crítico | nunca para a partida; faz sentido para os sistemas fora dela |
| Monolito único para tudo | operação simples no início e uma única transação | acopla o pico da temporada à loja e ao ranking, e força escalar tudo para atender a partida | versão inicial com uma região e audiência pequena, antes do primeiro pico |

#### Consequências

**Prós.** A autoridade fica onde o cheat não alcança, e o ranking pode ser tratado como dado confiável. A latência fica sob controle porque o caminho crítico é curto e a região do servidor é escolhida perto do jogador. O isolamento por partida dá escalabilidade horizontal real e falha contida. Os sistemas fora da partida evoluem sem risco para o jogo e absorvem picos de loja e ranking separadamente.

**Contras.** O custo operacional é maior: frota regional, orquestração de servidores por partida, observabilidade de netcode e engenharia de reconciliação. A experiência degrada de forma visível para quem está longe de uma região atendida, e a resposta é abrir região, não comprimir a rede. O time precisa de competência em simulação e redes, que é mais escassa do que competência em CRUD.

**Dívidas técnicas assumidas.** O protocolo de replicação nasce sob medida e exige versionamento cuidadoso entre cliente e servidor. A reconciliação de predição tende a acumular casos de borda por habilidade e por tipo de colisão. O barramento de eventos precisa de idempotência, ordenação por chave e replay para reprocessar resultados sem duplicar progressão. A telemetria de latência por região começa simples e vira requisito de capacidade.

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Custo de frota ociosa fora do pico | Alta | Médio | encerrar partida ociosa, desligar servidor ao fim da sessão, capacidade mínima por região e reserva elástica |
| Complexidade de netcode atrasar a entrega | Alta | Alto | entradas de partida com predição e interpolação desde o primeiro marco; telemetria de divergência por build |
| Região sem servidor produz latência ruim | Média | Alto | medir latência por região e abrir região ou relay antes de campanha de marketing na área |
| Cheat por automação de input e hardware | Média | Alto | autoridade no servidor, análise de padrões, limites de taxa e revisão de resultados suspeitos |
| Pico de temporada esgotar capacidade regional | Média | Alto | fila com admissão controlada, prioridade para partidas em andamento e provisionamento antecipado por calendário |

#### Rastreabilidade RNF → mecanismo

| RNF P1 | Como a arquitetura atende |
| --- | --- |
| Latência de input→render < 100 ms | servidor regional próximo, tick de 20–30 Hz, predição local e interpolação no cliente; gateway evita saltos extras |
| Tick rate de 20–30 Hz | laço de simulação fixo no servidor dedicado, desacoplado do quadro do cliente |
| Sincronização de estado | snapshot completo na entrada e deltas depois, com confirmação e reconciliação de predição |
| Tolerância a perda e jitter | confirmação de pacotes, reenvio seletivo e buffer de interpolação dimensionado pela variação medida |
| Autoridade contra cheat | servidor aplica dano, colisão, itens e resultado; cliente só envia intenção de input |
| Escalabilidade por partida | uma partida por processo isolado, provisionada sob demanda pelo orquestrador |

#### Simulação de crise: crescer 10x em um mês

Um aumento de 10x em jogadores simultâneos em trinta dias é o cenário de lançamento de temporada somado a um evento externo. O que aguenta: o modelo elástico por partida, porque capacidade nova é criada por partida e não por servidor fixo; o matchmaking particionado por região e faixa de habilidade, que escala em paralelo; e o isolamento dos sistemas fora da partida, que absorvem volume de loja e ranking sem tocar na simulação.

O que quebra primeiro é a capacidade regional: uma região com poucas máquinas passa a ter fila, e jogadores aceitam latência pior para jogar. Depois, o custo, que cresce quase linearmente com partidas simultâneas e não com receita. Em seguida, a fila de matchmaking perde qualidade, porque parear rápido demais amplia a diferença de habilidade. Por fim, o cold start de servidores vira gargalo: provisionar e inicializar uma partida leva tempo, e o pico chega antes da frota.

Plano de 30 dias: dias 1–5, medir latência e fila por região e fixar metas de admissão; dias 6–12, provisionamento antecipado por calendário de temporada e imagem de servidor menor para reduzir cold start; dias 13–20, matchmaking com fila elástica e faixas de habilidade ajustáveis por região; dias 21–30, teste de carga em região única e plano de degradação aceita, com fila e prioridade para partidas em andamento.

Conta de custo, como estimativa grosseira e não como orçamento: se uma partida consome cerca de 2 vCPU e o preço é da ordem de US$ 0,05 por vCPU-hora, 2.000 partidas simultâneas custam por volta de US$ 200 por hora; 10x isso, 20.000 partidas, fica na casa de US$ 2.000 por hora, ou algo como US$ 1,4 milhão em um mês contínuo. O número serve para mostrar a ordem de grandeza e a necessidade de desligar capacidade ociosa, não para prever a fatura.

#### Gatilhos de revisão

- Latência de input→render no p95 acima de 120 ms em uma região por duas semanas seguidas: reavaliar presença regional e caminho até o servidor.
- Custo por sessão acima da faixa aceita por dois ciclos de temporada: revisar tamanho de partida, tick rate e política de desligamento.
- Taxa de reconciliação de predição acima do limite definido por build: revisar modelo de predição e orçamento de banda.
- Demanda por modo cooperativo de dois jogadores ou por partidas em turnos: reabrir a alternativa P2P, que hoje está descartada apenas para o competitivo 4v4.


## 5. Parte 3 — Apresentação, C4 e simulação de crise

**Slides:** [slides/apresentacao.pptx](slides/apresentacao.pptx) (editável, 17 slides) e [slides/apresentacao.pdf](slides/apresentacao.pdf) (versão de entrega). A fala de cada slide, o tempo e as respostas para as perguntas prováveis estão em [docs/roteiro-apresentacao.md](docs/roteiro-apresentacao.md).

**Diagramas C4:** [docs/diagramas.md](docs/diagramas.md) — contexto e containers do e-commerce, containers do banco e do jogo, em Mermaid. Abaixo, a visão de containers do e-commerce:

```mermaid
flowchart TB
    subgraph canais["Canais"]
        web["Web SPA"]
        app["App mobile"]
    end
    gw["API Gateway"]
    subgraph servicos["Serviços de domínio — um banco por serviço"]
        cat["Catálogo"]
        busca["Busca — CQRS leve"]
        car["Carrinho"]
        ped["Pedidos — saga"]
        pag["Pagamentos"]
        est["Estoque"]
        ident["Identidade"]
        notif["Notificações"]
    end
    bus[("Event bus — tópicos versionados + outbox")]
    web --> gw
    app --> gw
    gw --> cat
    gw --> busca
    gw --> car
    gw --> ped
    gw --> pag
    gw --> est
    gw --> ident
    cat -.->|"evento de catálogo"| busca
    ped <--> bus
    pag <--> bus
    est <--> bus
    notif <--> bus
```

**Bônus — "e se crescer 10x em um mês?"**

| Sistema | O que aguenta | O que quebra primeiro | Plano de 30 dias |
|---|---|---|---|
| E-commerce | caminho de leitura: catálogo, busca e carrinho escalam na horizontal | banco de Pedidos, depois a partição quente do barramento | medir carga real, pooler e particionamento, reparticionar eventos, ensaio de pico |
| App Bancário | transação local e ledger que cresce por acréscimo | picos de Pix na janela de pagamento e a fila de crédito | escala vertical, antifraude fora do caminho crítico, conciliação incremental |
| Jogo Multiplayer | frota elástica por partida e falha contida | capacidade regional, custo e cold start de servidores | medir por região, provisionar por calendário, fila elástica e metas de admissão |

**Checklist de apresentação:** abrir com a tese (não existe bala de prata) → mostrar o método → um bloco por sistema (contexto, decisão, preço) → quadro comparativo → C4 → crise de 10x → reflexão → fechar com a frase de bolso. Se o tempo apertar, condensar os três slides de contexto em um.

## 6. Parte 4 — Reflexão

**Trabalho:** Arquitetura de Software (graduação) — Parte 4 do enunciado · **Integrante:** Jonas Colin · **Data:** 04/12/2026

Este texto reúne a reflexão crítica sobre as decisões tomadas nos três sistemas estudados. Ele não repete o roteiro da apresentação: procura explicar por que o registro da decisão é tão importante quanto o desenho, por que não existe estilo universalmente superior e como traduzir uma escolha técnica para quem decide com orçamento e prazo.

---

### 6.1 Por que o ADR vale tanto quanto o diagrama

Um diagrama de arquitetura responde a uma pergunta específica: o que existe e como as partes se conectam. Ele é útil, comunicável e exigido em qualquer avaliação minimamente séria. Mas o diagrama é mudo a respeito do que mais importa quando o contexto muda. Ele mostra que existe um broker de eventos entre o serviço de pedido e o de estoque; não mostra que o broker foi adotado porque o pagamento precisava ficar fora da consistência eventual, nem que a alternativa síncrona foi descartada por causa do acoplamento temporal entre squads. Essa informação não está no desenho. Está na decisão, e a decisão só sobrevive se for registrada.

O Architecture Decision Record existe para guardar exatamente o que o diagrama não guarda: o porquê e o contra o quê. O porquê é a cadeia de raciocínio que liga um requisito não funcional a uma escolha técnica. O contra o quê é a alternativa que foi considerada e recusada, com o motivo da recusa. Sem esses dois elementos, uma decisão fica indistinguível de um capricho, e um capricho não sobrevive à primeira troca de gestão.

O custo de perder essa memória é concreto e costuma aparecer de três formas. A primeira é a reversão sem contexto: alguém decide trocar o monolito modular por serviços porque leu que monolito não escala, sem saber que a escala não era o gargalo daquele sistema e que a troca destrói a garantia transacional do ledger. A segunda é a decisão refeita: o time passa semanas reavaliando um problema que já havia sido resolvido, porque ninguém encontra o registro do que foi descartado nem das condições em que a escolha valia. A terceira é o onboarding: o novo integrante aprende a arquitetura por observação, absorvendo os costumes do grupo em vez das razões, e passa a reproduzir o desenho sem entender os limites que o justificavam.

Por isso o ADR deve ser tratado como ativo de equipe, e não como burocracia. Um bom registro é curto, tem contexto, decisão, alternativas consideradas e consequências aceitas, e é datado. Ele também declara o que faria a decisão ser revista, o que transforma o documento em instrumento de manutenção e não em peça de arquivo. O que ele não deve ser é ata de reunião, porque ata registra quem falou o quê e não o que ficou decidido; nem documentação de interface, porque contrato de API descreve uso e não justificativa. O ADR é o lugar onde a equipe deixa escrito o que aceitou pagar, e é essa informação que permite a alguém, meses depois, discordar com argumento em vez de discordar com impressão.

---

### 6.2 Não existe bala de prata: o contexto de negócio manda

Todo estilo arquitetural é um pacote de trade-offs, e nenhum deles entrega ganho sem cobrar em outro lugar. Microsserviços resolvem problemas reais de escala organizacional e de deploy independente, mas transferem a complexidade do código para a operação: broker, observabilidade, tracing, versionamento de contrato e consistência eventual passam a ser responsabilidade cotidiana. Um monolito acelera o começo, mantém transações simples e reduz o custo de infraestrutura, mas apodrece sem disciplina, porque nada no modelo impede que as fronteiras internas se dissolvam. O monolito modular tenta o meio do caminho, e cobra rigor de verificação para não virar apenas um monolito com nome novo. Já o cliente-servidor autoritativo protege a integridade do estado ao preço de infraestrutura por sessão e de latência dependente de proximidade física.

A escolha entre esses pacotes não se resolve por qualidade intrínseca, porque não existe qualidade intrínseca. Ela depende de orçamento disponível, do tamanho e da maturidade do time, do tempo de mercado que o negócio tolera e do estágio da empresa. Um time pequeno com prazo curto que adota microsserviços não está sendo moderno; está transferindo para a operação um custo que ele ainda não tem estrutura para pagar. Uma empresa madura que mantém tudo em um monolito sem fronteiras não está sendo conservadora; está acumulando dívida que vai cobrar juros na primeira mudança estrutural. O contexto não é pano de fundo, é a variável que decide.

Isso não significa que qualquer escolha se justifica. Significa que a justificativa precisa ser explícita e verificável, e que ela tem prazo de validade. A decisão tomada para o e-commerce faz sentido enquanto existirem picos sazonais e squads independentes; se o negócio estabilizar e o time encolher, a mesma decisão passa a ser custo sem contrapartida. O mesmo raciocínio vale para o banco: a simplicidade do monolito modular é vantagem enquanto o volume couber em escala vertical e a coordenação do time couber em um deploy único. Arquitetura é, portanto, uma aposta situada, e a competência principal não é escolher o estilo da moda, e sim reconhecer quando a premissa que sustentava a escolha deixou de valer.

A síntese que o grupo adota é deliberadamente simples: o melhor estilo é o que o seu time consegue operar no próximo ano. Não o que rende mais elogio em conferência e não o que seria ideal com um time que a empresa não tem. Operar significa conseguir implantar, monitorar, corrigir e evoluir sem que a arquitetura consuma a capacidade que deveria estar produzindo valor. É um critério modesto, e é justamente por ser modesto que ele sobrevive ao contato com orçamento, prazo e rotatividade.

---

### 6.3 Traduzindo arquitetura em dinheiro e prazo

Quem decide orçamento e prazo raramente quer discutir estilo arquitetural, e isso não é um defeito. Cabe a quem propõe a decisão fazer a tradução, porque o bloqueio quase sempre nasce dela, não da falta de argumento técnico. Dizer que eventos desacoplam serviços não significa nada para quem assina o contrato; dizer que o sistema deixa de manter servidor dimensionado para o pior dia do ano e passa a crescer com a demanda é uma frase que se entende numa reunião de orçamento. A regra prática é converter cada escolha em consequência de custo, receita ou data.

No e-commerce, a tradução é de custo ocioso: eventos e fila absorvem o pico da Black Friday, em vez de manter infraestrutura para o pior dia o ano todo. A frase de bolso é: a gente paga por pico, não por média. No app bancário, a tradução é de prazo e risco: o monolito modular evita gastar meses construindo plataforma de serviços antes da primeira funcionalidade relevante e preserva a garantia transacional que a auditoria exige; erro contábil não se mede em ordem de grandeza de infraestrutura. A frase de bolso é: a gente prefere gastar em correção a gastar em plataforma. No jogo multiplayer, a tradução é de receita: servidor autoritativo impede que o cliente determine o estado, e trapaça em jogo competitivo custa jogador, a métrica do negócio. A frase de bolso é: quem manda no estado é o servidor, porque trapaça custa jogador.

Três cuidados evitam que a tradução vire promessa vazia. O primeiro é nunca apresentar número sem rótulo de estimativa, porque número sem ressalva vira compromisso. O segundo é mostrar o custo total, com operação e pessoas, não só a conta de nuvem, já que a diferença mora no time. O terceiro é declarar o que se ganha e o que se perde na mesma frase, porque trade-off pela metade é desmontado por quem pergunta pelo outro lado. Feito isso, a conversa deixa de ser técnica contra negócio e passa a ser decisão conjunta sobre o risco que a empresa aceita.


## 7. Referências

- ISO/IEC 25010:2011 — *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models*.
- NYGARD, Michael. *Documenting Architecture Decisions* (2011) — formato de ADR com contexto, decisão, status e consequências.
- BROWN, Simon. *The C4 model for visualising software architecture* — níveis de contexto, container, componente e código.
- BROOKS, Frederick P. *No Silver Bullet — Essence and Accidents of Software Engineering* (1986) — a ausência de solução única para a complexidade de software.
- RICHARDS, Mark; FORD, Neal. *Fundamentals of Software Architecture* (2020) — catálogo de estilos e critérios de trade-off.

## 8. Publicação

O repositório ainda não foi publicado: os arquivos foram gerados localmente, sem commit. Quando o grupo for publicar no GitHub, o roteiro é:

```bash
git init
git add .
git commit -m "Estudo de caso: ADRs de e-commerce, app bancário e jogo multiplayer"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

Depois de publicar, o link do repositório deve constar na entrega da atividade, e as referências a `[link do repositório]` na capa dos slides podem ser substituídas pelo endereço final.
