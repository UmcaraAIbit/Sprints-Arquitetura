# Parte 1 — Análise dos sistemas e requisitos não-funcionais

Integrante: Jonas Colin — 04/12/2026

Esta parte diagnostica os três sistemas antes de qualquer escolha de estilo arquitetural, em quatro passos fixos. Primeiro descrevo o contexto de uso: quem opera, o que o sistema entrega, em que escala e sob qual sazonalidade. Depois converto as expectativas das partes interessadas em requisitos não-funcionais com metas numéricas ilustrativas, porque requisito sem número não é verificável. Em seguida classifico cada requisito em P1, P2 ou P3, separando o que reprova do que apenas melhora. Por fim mapeio os requisitos nas oito características da ISO/IEC 25010 (modelo 2011) e identifico o atributo dominante. A escolha de estilo arquitetural fica para a Parte 2.

## E-commerce

### Contexto

O E-commerce é a loja virtual de uma rede varejista de médio porte, com eletrônicos, itens de casa e produtos de mercado no catálogo. Usam o sistema clientes, o time de operação que acompanha pedidos e parceiros que publicam ofertas em marketplace. Ele entrega vitrine, busca, carrinho, pagamento, frete e rastreio. A escala é ilustrativa: de 20 mil a 100 mil sessões simultâneas em dia normal, com picos da ordem de dez vezes o tráfego nominal dentro de uma única hora. A sazonalidade define o domínio: Black Friday, Natal e volta às aulas concentram receita e risco nas mesmas horas. O modelo é transacional, com margem por pedido, comissão de parceiros e custo de infraestrutura elástica.

### Requisitos não-funcionais

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 |
| --- | --- | --- | --- |
| Escalabilidade elástica | 10× o tráfego normal em 1 hora, sem fila no checkout | P1 | Eficiência de desempenho |
| Latência percebida | p95 abaixo de 400 ms na busca e 800 ms na página de produto | P1 | Eficiência de desempenho |
| Disponibilidade da compra | 99,95% ao mês no checkout, com o catálogo degradando antes dele | P1 | Confiabilidade |
| Integridade do pedido pago | nenhum pedido pago perdido; reprocesso em até 5 min | P1 | Confiabilidade |
| Consistência de estoque | oversell abaixo de 0,1% dos pedidos em campanha | P1 | Confiabilidade |
| Segurança de pagamento | nenhum cartão em repouso; autenticação forte no checkout | P1 | Segurança |
| Interoperabilidade com parceiros | adquirente, frete e ERP sem lote noturno | P2 | Compatibilidade |
| Autonomia de evolução | cada domínio em produção ao menos uma vez por semana | P2 | Manutenibilidade |

### Atributo dominante

O atributo dominante é eficiência de desempenho, não confiabilidade nem segurança. A forma da demanda explica: o pico promocional dura horas e não retorna, então a resposta lenta no instante da campanha perde receita que nenhuma recuperação posterior recompõe. Confiabilidade e segurança seguem críticas e restringem o desenho, mas atuam como condição de entrada. Falhar aqui significa fila no checkout, abandono de carrinho e venda transferida ao concorrente na mesma janela de oferta.

## App Bancário

### Contexto

O App Bancário é o canal digital de um banco de varejo fictício, usado por clientes pessoa física para consultar saldo e extrato, pagar contas, transferir valores, contratar crédito e gerenciar cartões. Usam também o sistema os atendentes de suporte, que consultam o mesmo histórico em uma contestação. Ele entrega operações com valor monetário e registro contábil, não conteúdo. A escala é ilustrativa: 2 a 5 milhões de clientes ativos, com cerca de 300 mil sessões simultâneas no horário de almoço e no quinto dia útil. A sazonalidade é baixa, com picos no pagamento de salários e nas datas de tributos. O modelo é de retenção: receita de tarifas, spread e permanência, e falha de integridade custa mais que economia de infraestrutura.

### Requisitos não-funcionais

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 |
| --- | --- | --- | --- |
| Atomicidade das operações | 100% das transferências com efeito tudo-ou-nada | P1 | Confiabilidade |
| Autenticação e credenciais | MFA em dispositivo novo; sessão curta; criptografia ponta a ponta | P1 | Segurança |
| Rastreabilidade | trilha imutável de todas as operações por cinco anos | P1 | Segurança |
| Disponibilidade do canal | 99,95% no horário bancário, com manutenção fora dele | P1 | Confiabilidade |
| Desempenho percebido | p95 de 400 ms na autorização; p99 abaixo de 1 s | P1 | Eficiência de desempenho |
| Interoperabilidade com arranjos | liquidação e conciliação sem intervenção manual em 99% | P2 | Compatibilidade |
| Evolução de regras | nova regra em produção em até quatro semanas | P2 | Manutenibilidade |
| Usabilidade | transferência em até quatro telas, com confirmação explícita | P3 | Usabilidade |

### Atributo dominante

O atributo dominante é segurança, e a adequação funcional entra no mesmo patamar porque dela depende a exatidão do saldo. O erro é assimétrico: uma transferência lenta gera reclamação e nova tentativa, enquanto credencial vazada ou lançamento aplicado pela metade não têm desfazer. Desempenho e disponibilidade têm metas, mas cedem quando competem com autenticação, autorização e auditoria. Falhar aqui não custa conversão: custa confiança, corrida de saques, exposição regulatória e remediação mais cara que qualquer atraso.

## Jogo Multiplayer

### Contexto

O Jogo Multiplayer é um jogo de ação em partidas curtas, com oito jogadores por partida — quatro contra quatro — e duração de 8 a 15 minutos. Usam o sistema jogadores em PC e console doméstico, além de um time de operações que acompanha partidas e aplica correções de balanceamento. Ele entrega simulação de estado autoritativa, matchmaking, comunicação em tempo real e progressão de conta. A escala é ilustrativa: cerca de 16 mil jogadores simultâneos no lançamento de uma temporada, na ordem de 2 mil partidas ao mesmo tempo, com picos de três a cinco vezes nas primeiras horas. A sazonalidade acompanha temporadas e eventos, com quedas longas fora deles. O modelo combina venda do jogo, cosméticos e assinatura, e depende de retenção: partida com atraso afasta o jogador e esvazia as filas.

### Requisitos não-funcionais

| RNF | Meta ilustrativa | Prioridade | Atributo ISO/IEC 25010 |
| --- | --- | --- | --- |
| Latência de rede | input→render abaixo de 100 ms no p95; 20 a 30 ticks por segundo | P1 | Eficiência de desempenho |
| Autoridade do servidor | dano, loot e economia validados no servidor | P1 | Segurança |
| Sincronização de estado | divergência corrigida em até 200 ms, sem salto visível | P1 | Eficiência de desempenho |
| Recuperação de sessão | reconexão em até 10 s; queda de nó não encerra outras salas | P2 | Confiabilidade |
| Escala por sala | 2 mil partidas simultâneas, alocadas em minutos | P1 | Eficiência de desempenho |
| Resposta local ao comando | retorno visual em até 50 ms no cliente | P2 | Usabilidade |
| Ajuste de balanceamento | publicar regra sem derrubar partidas em andamento | P2 | Manutenibilidade |
| Alcance de plataformas | mesmo serviço para PC e console, com builds separados | P3 | Portabilidade |

### Atributo dominante

O atributo dominante é eficiência de desempenho, medida em latência e não em vazão. Estado correto entregue tarde é tão inútil quanto estado errado, porque a sensação de controle exige ver a consequência do comando dentro do orçamento de um quadro. Adequação funcional e segurança continuam críticas: a simulação precisa ser exata e a autoridade final não pode sair do servidor. Falhar aqui é imediato: abandono de partidas, avaliações negativas e migração para o concorrente na semana de lançamento.

## Mapa ISO/IEC 25010 consolidado

A matriz cruza os três sistemas com as oito características do modelo de 2011. O peso vem do conjunto de RNFs e da consequência da falha, não do número de linhas da tabela.

| Característica (ISO/IEC 25010, 2011) | E-commerce | App Bancário | Jogo Multiplayer |
| --- | --- | --- | --- |
| Adequação funcional | Relevante | Crítico | Crítico |
| Eficiência de desempenho | Crítico | Relevante | Crítico |
| Compatibilidade | Relevante | Relevante | Secundário |
| Usabilidade | Relevante | Secundário | Relevante |
| Confiabilidade | Crítico | Crítico | Relevante |
| Segurança | Crítico | Crítico | Crítico |
| Manutenibilidade | Relevante | Relevante | Relevante |
| Portabilidade | Secundário | Secundário | Secundário |

Legenda de pesos: Crítico, quando a falha reprova o sistema e a característica entra nos critérios de aceitação; Relevante, quando influencia decisões de arquitetura e tolera degradação controlada; Secundário, quando medida por métricas, sem direcionar projeto.

## Leitura transversal

Os três sistemas usam o mesmo vocabulário de qualidade e chegam a pesos diferentes porque peso expressa exposição a risco, não preferência. No E-commerce o pico concentra receita em poucas horas e converte cada segundo de latência em dinheiro perdido. No App Bancário o erro é monetário e irreversível, o que coloca adequação funcional e segurança no topo. No Jogo o orçamento de tempo por quadro é o próprio produto, e por isso a latência vence a completude visual. Cada sistema tem três características críticas, mas os conjuntos não coincidem.

A escolha de estilo decorre desse diagnóstico. Microsserviços e eventos no E-commerce respondem à necessidade de elasticidade e de degradação parcial; o monolito modular do banco responde à exigência de transação única e de fronteira clara de auditoria; a autoridade no servidor com eventos no jogo responde ao orçamento de latência e à necessidade de um estado único de verdade. Inverter as escolhas produziria sistemas que falham exatamente no atributo que o negócio não pode perder. A coincidência de dois sistemas no uso de eventos esconde finalidades distintas: no E-commerce o evento desacopla e escala sob carga, no jogo ele propaga estado com atraso mínimo.

Fica o alerta metodológico: RNF sem métrica é opinião. "Rápido", "seguro" e "escalável" não orientam decisão; p95, taxa de oversell, RTT e janela de recuperação orientam. As metas deste documento são ilustrativas e existem para permitir comparação, priorização e teste, não para simular medições que o grupo não realizou.

## Conflitos de RNF e resolução adotada

Cada sistema tem pares de requisitos que puxam em direções opostas. A tabela registra onde a arquitetura cede e por quê.

| Sistema | Conflito | Resolução e onde cede |
| --- | --- | --- |
| E-commerce | Consistência forte de estoque × disponibilidade no pico | A consistência cede para reserva assíncrona com compensação; a disponibilidade vence porque a demanda do pico não retorna. |
| E-commerce | Segurança do checkout × atrito de conversão | A segurança vence no dado sensível, com tokenização e autenticação forte; o atrito cede nas demais etapas. |
| App Bancário | Usabilidade × segurança | A usabilidade cede: confirmação e segundo fator ficam, porque fraude é perda irreversível e tela adicional é reversível. |
| App Bancário | Disponibilidade × consistência forte | A disponibilidade cede em partição: o sistema recusa a operação a exibir saldo divergente, porque leitura errada destrói mais confiança que indisponibilidade. |
| App Bancário | Velocidade de evolução × auditoria | A velocidade cede; toda mudança passa por auditoria e regressão, porque lançamento inconsistente não se corrige com deploy. |
| Jogo Multiplayer | Segurança e autoridade × latência | A autoridade não cede em dano, loot e economia; cede em posição e previsão no cliente, porque atraso de entrada é notado antes da inconsistência. |
| Jogo Multiplayer | Latência × consistência visual entre clientes | A consistência visual cede para interpolação; a latência vence porque estado igual em todos, porém atrasado, quebra o controle. |

