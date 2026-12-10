# ADR-001 — E-commerce: Microsserviços + Orientado a Eventos

**Status:** Aceito · **Data:** 2026-12-04 · **Autor:** Jonas Colin · **Sistemas:** E-commerce

### Contexto de negócio

O E-commerce é uma loja de varejo generalista. Vende de eletrodoméstico a item de mercado, com margem unitária apertada, e a receita se forma pela combinação de volume de pedidos, mix de produto e frete. O ticket médio é baixo em relação ao custo de aquisição, então custo por pedido e eficiência logística pesam tanto quanto a taxa de conversão. A operação tem seis squads organizados por domínio de negócio — catálogo, checkout, pagamentos, logística, identidade e crescimento — e cada squad responde pelo ciclo completo do próprio fluxo.

A sazonalidade é brutal. A Black Friday concentra uma fatia desproporcional do faturamento anual em poucos dias, e o pico real chega a uma ordem de grandeza acima do tráfego nominal dentro de uma única hora (meta ilustrativa: 10x em 60 minutos). Fora das campanhas, boa parte da capacidade fica ociosa. Esse perfil — vale profundo e curto — encarece a decisão: dimensionar para o pico significa pagar por capacidade parada durante o ano inteiro; dimensionar para a média significa perder venda exatamente no dia em que o trimestre se decide.

Os canais são múltiplos e não evoluem no mesmo ritmo: web, aplicativo próprio e catálogo exposto em marketplace de terceiros. Cada um tem contrato, frequência de mudança e requisito de latência próprios. O pagamento aceita cartão, Pix e boleto, e o boleto é o caso mais desconfortável, porque a confirmação chega de forma assíncrona, horas ou dias depois, num intervalo em que o estoque já pode ter sido reservado para outro comprador. A logística depende de transportadoras parceiras, e a devolução exige estorno financeiro depois que o pedido já foi faturado.

As restrições de projeto apontam em direções opostas. Há uma janela de mercado: novas categorias e novos regimes de promoção precisam entrar no ar antes da próxima campanha, o que favorece squads que entregam sem release coordenado. E existe um orçamento de nuvem limitado, com o custo de infraestrutura precisando caber na margem do pedido, o que pune arquiteturas que multiplicam bancos, tópicos e ferramentas de observabilidade sem critério.

### RNFs críticos priorizados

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

### Atributo de qualidade decisivo

Vencem Eficiência de Desempenho e Confiabilidade, com uma concessão explícita: consistência forte apenas onde circula dinheiro ou se promete mercadoria. Fora desse perímetro, o sistema aceita consistência eventual e paga o preço em convergência monitorada.

O raciocínio é de risco de negócio, não de elegância técnica. Cada 100 ms adicionados ao checkout derrubam conversão de forma perceptível, e o carrinho abandonado no pico não volta: o comprador que vê lentidão na Black Friday compra no concorrente e não retorna na semana seguinte. Do outro lado, um pedido pago sem estoque confirmado custa estorno, taxa de chargeback, atendimento e reputação no marketplace — o tipo de incidente que sobrevive ao dia da campanha. Já um preço de catálogo com trinta segundos de atraso não produz consequência financeira relevante, desde que o checkout reprecifique antes de fechar o pedido.

Por isso a decisão separa dois regimes. Estoque e pagamento exigem decisão forte ou compensação explícita com registro auditável; catálogo, busca, recomendações e notificações operam com consistência eventual, atraso declarado e reconciliação periódica. Quando a consistência eventual ameaça o dinheiro, ela é proibida por desenho, não por disciplina do time.

### Decisão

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

### Alternativas consideradas e por que foram descartadas

| Alternativa | O que ganharia | Por que perdeu aqui |
|---|---|---|
| Monolito Modular | Transações ACID simples, um deploy, custo operacional baixo, refatoração de fronteira barata | Os seis squads colidiriam no mesmo artefato e no mesmo pipeline; a escala é uniforme, e busca e catálogo precisam de escala muito diferente da do checkout. Seria a escolha certa se o time fosse de 5 pessoas |
| SOA clássico com ESB | Contratos mediados, reuso de serviços, governança central | O ESB vira ponto único de falha e gargalo de latência; a lógica de integração se concentra num artefato que ninguém do domínio entende; o custo de operação e licenciamento não cabe no orçamento |
| Monolito com filas assíncronas | Menor custo, assíncrono absorve picos, caminho de migração gradual | Não entrega isolamento de falha: um vazamento de memória ou um deploy ruim derruba catálogo e checkout juntos. A escala continua sendo a do processo inteiro |
| Serverless puro | Escala automática, custo ocioso próximo de zero, operação mínima | Cold start incompatível com p95 de busca; limite de duração prejudica saga longa de boleto; custo imprevisível em pico sustentado de uma hora; acoplamento ao provedor dificulta saída |

Nenhuma dessas alternativas é ingênua: o monolito modular resolve a maior parte dos problemas de uma loja deste porte com uma fração do custo operacional. O monolito modular perdeu por causa do tamanho do time e do formato do pico, não por ser tecnicamente inferior.

### Consequências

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

### Rastreabilidade RNF → mecanismo

| RNF P1 | Componente ou mecanismo que atende | Como o time verifica |
|---|---|---|
| Pico de 10x em 1h | Escala horizontal por serviço, BFF e cache de leitura; consumidores em grupos com partições dimensionadas | Ensaio de carga trimestral no caminho de compra, com meta de 30% de folga |
| Latência de busca e produto | Índice denormalizado com CQRS leve, cache de página e pré-cálculo de atributos | Medição de p95 por painel, com alerta antes do limite |
| Disponibilidade do checkout | Serviços independentes, timeout e circuit breaker nas chamadas externas, degradação controlada | Teste de caos mensal derrubando pagamento e busca |
| Correção do estoque | Reserva com prazo no serviço de Estoque, confirmação transacional com outbox, liberação automática | Reconciliação diária e alerta de venda acima do disponível |
| Segurança do pagamento | Tokenização no cliente, gateway sem trânsito de PAN, credenciais por serviço | Revisão de escopo de dados e teste de vazamento em cada release do serviço |

### Simulação de crise: crescer 10x em um mês

O que aguenta sem mudança: o caminho de leitura. Catálogo e busca escalam horizontalmente, o índice é reconstruível e o cache absorve a maior parte do tráfego de campanha. O gateway e as Notificações, stateless, acompanham o crescimento com réplica adicional.

O que quebra primeiro é o banco de Pedidos: escrita concentrada, pool de conexões saturado e índices crescendo durante a campanha. Em seguida quebra a partição quente do barramento, quando a chave de partição escolhida (por SKU, por exemplo) concentra um item viral numa única partição e o consumo atrasa. Depois vem a contenção no Estoque, com muitas transações disputando a mesma linha do mesmo SKU. O custo aparece por último e cobra a conta: réplicas, egress de dados, retenção de logs e traces multiplicam o gasto mensal.

Plano de 30 dias em quatro semanas. Semana 1: medir com carga real, instrumentar o caminho de compra e cortar desperdício — cache, consultas repetidas, payload grande. Semana 2: banco de Pedidos — pooler, particionamento por data, réplica de leitura para consulta de histórico. Semana 3: barramento e estoque — aumentar partições com tópico novo, trocar a chave de partição para o identificador do pedido, adotar reserva otimista com reconciliação. Semana 4: ensaio de pico e caos, ajuste de limites de taxa e congelamento de mudanças na véspera.

Custo estimado: 3 a 5 vezes o gasto mensal de infraestrutura atual, ordem de grandeza, sem contrato cotado. É estimativa, não orçamento. Nenhum passo do plano muda a fronteira dos serviços: o gargalo é capacidade e configuração, não desenho de domínio.

### Gatilhos de revisão

- Serviços sem dono definido passarem de 40, ou o número de serviços crescer mais rápido que o número de squads.
- Custo de observabilidade passar de 20% do custo total de infraestrutura por dois meses consecutivos (limite ilustrativo).
- Qualquer pedido pago sem reserva de estoque confirmada, ou divergência de estoque acima de 0,1% dos pedidos no mês.
- Time de engenharia cair abaixo de 15 pessoas ou os squads serem consolidados em menos de três.
