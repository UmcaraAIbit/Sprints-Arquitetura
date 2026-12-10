# Roteiro do pitch — PratoJá

### Slide 1 — Capa: PratoJá, arquitetura de um delivery em pico

**Objetivo (1 linha):** Abrir pelo problema.

**Fala:** Boa noite. A pergunta deste trabalho não é qual tecnologia usar; é o que a gente sustenta com o que tem. São 150 mil pedidos por dia, pico das 19h às 21h a três vezes a média, 900 entregadores simultâneos e teto de R$ 180 mil por mês. Quatorze engenheiros, dois squads, sem SRE dedicado. A arquitetura que vou mostrar é a resposta possível a essas linhas, não a resposta ideal.

**O que apontar na tela:** O título e a linha de números.

**Tempo:** 40 s

**Transição:** Antes da solução, o problema.

### Slide 2 — O cenário em números e as restrições que amarram a solução

**Objetivo (1 linha):** Fixar cenário e restrições.

**Fala:** O PratoJá opera em oito cidades, com 6.000 restaurantes, 2,4 milhões de clientes por mês e ticket de R$ 62. São 150 mil pedidos por dia; no pico, três vezes a média. O que dita o desenho é a restrição: R$ 180 mil de teto, 14 pessoas em dois squads sem SRE, nove meses para mais duas cidades, ERP fiscal em SOAP a 5 requisições por segundo, LGPD de 90 dias e 3G na vitrine.

**O que apontar na tela:** As duas colunas.

**Tempo:** 55 s

**Transição:** Com o cenário na mesa, o método.

### Slide 3 — Método: do cenário aos atributos, dos atributos à arquitetura

**Objetivo (1 linha):** Arquitetura derivada.

**Fala:** A gente não começou pelo diagrama. O cenário vira atributos mensuráveis, os atributos viram restrições, as restrições viram decisões. Cada decisão aqui tem um número que a sustenta, ou está rotulada como estimativa. Isso importa muito porque a banca pergunta por quê, e a resposta precisa ser rastreável ao enunciado, não ao nosso repertório. É o que permite defender uma escolha conservadora, com motivo, sem soar como falta de ambição.

**O que apontar na tela:** As três setas do meio.

**Tempo:** 45 s

**Transição:** O primeiro degrau são os atributos.

### Slide 4 — Atributos priorizados (ISO 25010) e o que ficou fora do top 5

**Objetivo (1 linha):** O top 5 e o que ficou fora.

**Fala:** Nosso top cinco. Disponibilidade: checkout a 99,9% no pico. Desempenho: p95 abaixo de 3 segundos e vitrine abaixo de 3 segundos em 3G. Confiabilidade: erro de ETA abaixo de 3 minutos, nota fiscal em 30 segundos, push a 95% em 10 segundos. Atualidade do dado: posição a cada 5 segundos. Segurança, por causa da LGPD e do cartão tokenizado. Fora do top cinco: portabilidade, substituibilidade e interoperabilidade ampla, porque custam tempo de time.

**O que apontar na tela:** Os cinco cartões.

**Tempo:** 55 s

**Transição:** Cinco atributos, uma frase.

### Slide 5 — A arquitetura em uma frase: núcleo modular + três satélites

**Objetivo (1 linha):** Dar a frase que fica.

**Fala:** Resumindo em uma frase: um núcleo modular com sete módulos, mais três satélites que saem do núcleo por motivo de carga ou de risco. O núcleo recebe toda a escrita do pedido e é um monolito modular. Os satélites são Rastreio, Notificações e Integração Fiscal. Entre eles, um barramento de eventos. Não é arquitetura de transição para microsserviços; é a que cabe no time e no orçamento. Sete módulos, três satélites, uma frase.

**O que apontar na tela:** O bloco central.

**Tempo:** 45 s

**Transição:** Vamos abrir o bloco grande.

### Slide 6 — Diagrama de componentes

**Objetivo (1 linha):** O caminho do pedido.

**Fala:** Aqui está o caminho de um pedido. O cliente abre a vitrine pela CDN e chega no API Gateway; o BFF monta a resposta, sem o app conhecer os módulos. O pedido entra no módulo de Pedido, passa por Pagamento e sai como evento no barramento. Catálogo, Promoções, Restaurante, Entregador e Fidelidade fecham os sete. Embaixo, PostgreSQL Multi-AZ com réplica, Redis e S3. Os satélites escutam o barramento e não bloqueiam o checkout.

**O que apontar na tela:** A seta do pedido.

**Tempo:** 60 s

**Transição:** E por que não sete serviços?

### Slide 7 — Por que não microsserviços puros com 14 pessoas

**Objetivo (1 linha):** Justificar com aritmética.

**Fala:** Por que não microsserviços puros? Porque não é gosto, é conta. Sete serviços viram sete pipelines, sete deploys, sete plantões e sete contratos para versionar. Com 14 pessoas e nenhum SRE, isso consome o time em operação e sobra pouco para o produto. Escolhemos modularidade dentro do processo, não na rede: fronteiras claras no código, com opção de extrair depois. Extrair um módulo é barato; juntar sete serviços que já conversam por rede é caro.

**O que apontar na tela:** A conta das sete operações.

**Tempo:** 45 s

**Transição:** Um satélite nasce de um cálculo.

### Slide 8 — Rastreio em tempo real: o satélite que se justifica pela carga

**Objetivo (1 linha):** Isolar sai de um número.

**Fala:** O Rastreio se justifica por um cálculo curto. São cerca de 900 entregadores simultâneos no pico, mandando posição a cada 5 segundos. Isso dá, em estimativa, 180 gravações por segundo, contra 150 mil pedidos por dia. O perfil é outro: escrita curta e frequente, leitura por mapa. Por isso vive fora, com Redis na frente, escrita em lote e série temporal para os 90 dias. Isolar protege o checkout de um tráfego diferente do dele.

**O que apontar na tela:** A seta dos entregadores, fora do núcleo.

**Tempo:** 55 s

**Transição:** Isolar resolve carga; falta ver onde roda.

### Slide 9 — Diagrama de implantação

**Objetivo (1 linha):** Uma região, três AZs.

**Fala:** Na implantação, uma região e três zonas de disponibilidade. O banco em Multi-AZ, com réplica de leitura para relatórios. Rastreio, Notificações e Fiscal em pools separados, para um pico de posição não comer a CPU do checkout. Gateway atrás de balanceador, Redis e S3 com CDN. Observabilidade com OpenTelemetry em todos os pontos, porque sem SRE quem investiga é quem escreveu o código. Uma região é risco declarado: multi-região dobraria o custo fixo.

**O que apontar na tela:** As três faixas de AZ.

**Tempo:** 60 s

**Transição:** E isso cabe nos R$ 180 mil?

### Slide 10 — As decisões de infraestrutura e a conta do orçamento

**Objetivo (1 linha):** A conta calculada.

**Fala:** A conta dos R$ 180 mil, em estimativa. O banco Multi-AZ é a maior fatia, perto de um terço. Compute e Rastreio vêm depois. Tráfego de saída e CDN crescem com o mapa. Observabilidade fica na casa de 11%, e filas com Redis fecham o resto. Guardamos folga de cerca de 14% para o pico e para o mês do ERP atrasado. Se o egress estourar, o corte é resolução de mapa, não checkout.

**O que apontar na tela:** A barra empilhada.

**Tempo:** 55 s

**Transição:** O item frágil não é dinheiro, é o fornecedor fiscal.

### Slide 11 — Integração fiscal: anticorrupção, fila e o limite de 5 req/s

**Objetivo (1 linha):** Como 5 por segundo não derruba.

**Fala:** O ERP fiscal é o ponto mais frágil. Ele fala SOAP, aceita 5 requisições por segundo e não tem sandbox. Não deixamos esse modelo vazar: uma camada anticorrupção traduz a nota para o nosso vocabulário, e uma fila consome no máximo 5 por segundo. Se a fila enche, o pedido não falha; ele espera. A meta de 30 segundos é de fila, não de emissão. Cada mensagem tem chave de idempotência: reemitir nota é pior que atrasar.

**O que apontar na tela:** O adaptador na frente do ERP e o degrau da fila.

**Tempo:** 55 s

**Transição:** Tudo isso tem risco, e dizemos antes.

### Slide 12 — Riscos e trade-offs que assumimos

**Objetivo (1 linha):** O que pode dar errado.

**Fala:** Os riscos que assumimos, com nome e sobrenome. Um: região única, que protege contra AZ, não contra catástrofe regional. Dois: ERP fiscal fora por horas, coberto pela fila. Três: o monolito virando emaranhado, mitigado por fronteiras e revisão de dependência. Quatro: time pequeno, o risco real, porque não tem SRE para absorver plantão. Cinco: egress e LGPD. Assumimos risco consciente, não arquitetura cara. O que não aceitamos é descobrir isso no pico.

**O que apontar na tela:** A tabela de riscos.

**Tempo:** 45 s

**Transição:** Então vamos ao pior dia possível.

### Slide 13 — Crise: o jantar triplica e uma AZ cai

**Objetivo (1 linha):** Arquitetura sob falha.

**Fala:** Sete da noite, o jantar triplica e a AZ-b cai. O que acontece, na ordem. O banco faz failover para a AZ-a; o checkout erra por segundos, não cai. O gateway degrada a vitrine para cache. O Rastreio reduz a posição de 5 para 10 segundos e enfileira o resto; perder precisão é melhor que perder pedido. Promoções e Fidelidade entram em somente leitura. O Fiscal continua drenando a 5 por segundo. Ninguém acorda às sete da noite.

**O que apontar na tela:** A sequência de degradação.

**Tempo:** 65 s

**Transição:** Fecha com o aprendizado e a crítica.

### Slide 14 — Reflexão (implantação e peer review) + fechamento

**Objetivo (1 linha):** Fechar com o que mudaria.

**Fala:** A implantação foi em ambiente de teste com carga sintética; não houve produção, e não vou fingir que houve. A reflexão vem do peer review. O revisor apontou que nosso maior acoplamento escondido está entre Pedido e Pagamento, e concordamos. O que faria diferente: mediria a fila fiscal antes de prometer os 30 segundos. O que fica é que arquitetura é decisão sob restrição, e a nossa restrição principal não foi técnica, foi gente. Obrigado.

**O que apontar na tela:** As três linhas finais, sem imagem.

**Tempo:** 40 s

**Transição:** Fico à disposição.

## Gestão de tempo

Soma: 40+55+45+55+45+60+45+55+60+55+55+45+65+40 = 720 s, 12 minutos. A folga é zero: ensaio de 12 vira 13 no dia.

Dez minutos, 600 s: slide 3 para 20 s, slide 7 para 25 s e slide 10 para 35 s, menos 65 s; os slides 1, 2, 4, 5, 11 e 12 perdem de 5 a 10 s cada, menos 55 s.

Nunca cortar: 6, 9 e 13. O 6 é onde a banca localiza cada peça; o 9 prova que uma região com três AZs foi decisão; o 13 mostra a arquitetura sob falha.

## Perguntas prováveis da banca

**Por que não microsserviços?** Porque o custo dominante não é escrever serviço, é operá-lo. Sete serviços com 14 pessoas e nenhum SRE viram sete plantões e sete pipelines. A modularidade que precisamos está no código.

**Por que uma região só e não multi-região?** Multi-região cobre catástrofe regional, que é raro, e cobra custo fixo todo mês. O Multi-AZ em três zonas cobre a falha provável, a perda de uma AZ. Declaramos o risco residual.

**R$ 180 mil cabe mesmo?** Cabe no desenho proposto, com as fatias do slide 10 em estimativa e cerca de 14% de folga. A maior parte vai para banco Multi-AZ. O que não cabe é escalar compute por reflexo.

**O monolito modular não vira emaranhado?** Vira se ninguém cuida da fronteira, então tratamos como risco de engenharia. Cada módulo tem dono, contrato interno e proibição de importar o outro. O teste é extrair um módulo amanhã sem arrastar os demais.

**E se o ERP fiscal ficar 4 horas fora?** O checkout continua confirmando, porque a emissão não está no caminho crítico. A fila segura os eventos e drena a 5 por segundo na volta; a nota sai atrasada, não perdida. A meta de 30 segundos é de fila.

**Vocês não estão copiando o padrão do mercado?** Usamos padrões conhecidos de propósito: com 14 pessoas, inventar padrão é caro. O que não é cópia é a combinação, e cada peça tem um número do cenário atrás. Se o cenário fosse outro, o desenho seria outro.

**Como o checkout chega a 99,9% sem SRE?** Com menos superfície para falhar e degradação desenhada, não com plantão heroico. Dependência externa fica atrás de fila ou cache, e o resto sai do caminho crítico. A observabilidade deixa o autor ver o problema em minutos.

**Por que PostgreSQL e não série temporal no Rastreio?** Porque o valor está no histórico recente e na relação com o pedido, e o PostgreSQL resolve isso sem mais um banco. A série temporal entra só no arquivo dos 90 dias. Um banco a menos é um plantão a menos.

**Como a LGPD é atendida na posição?** Posição é dado pessoal com finalidade declarada, 90 dias de retenção e registro de acesso. O rastreio grava o mínimo para mapa e ETA, e o expurgo é automático. Acesso a posição tem trilha de auditoria.

**O que muda quando as outras seis cidades entrarem?** Nada no desenho, e esse foi o critério. As cidades entram como partição de dados e de tráfego; o que cresce é volume. Regra fiscal diferente vira variação do adaptador.

## Frases de bolso

- A gente não escala o que não dói.
- Modularidade é fronteira no código, não cabo de rede.
- O pico não é tráfego médio com pressa.
- Fila é dívida com juros conhecidos.
- Uma região é risco declarado, não esquecimento.
