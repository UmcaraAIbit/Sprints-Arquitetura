# Parte 2.1 — Diagrama de Componentes

Esta visão mostra os componentes executáveis do PratoJá e as dependências permitidas entre eles, no nível logo abaixo dos contêineres: cada caixa roda, é implantada ou é consumida por contrato. O núcleo aparece como um único bloco de implantação com sete módulos internos; os satélites aparecem separados por perfil de carga próprio; plataforma e externos são vizinhos acessados por interface publicada. O diagrama serve para revisar fronteiras: quem chama quem, o que trafega por evento e o que é síncrono.

### 1. Componentes e responsabilidades

São 23 componentes: três de borda e 20 entre núcleo, satélites, plataforma e externos.

| Componente | Tipo | Responsabilidade | Interface exposta |
|---|---|---|---|
| API Gateway | borda | Termina TLS, autentica, limita requisições e roteia para BFF e portal; único ponto público. | REST/HTTP e WebSocket |
| BFF Mobile | borda | Agrega dados de cliente e entregador e adapta payloads ao 3G, com vitrine em até 3 s. | REST/JSON e WebSocket |
| Portal Web | borda | Serve restaurante e operações com cardápio, fila de pedidos e mapa. | REST/JSON |
| Pedidos | núcleo | Orquestra o ciclo do pedido com máquina de estados e idempotência no checkout. | REST interno e eventos |
| Catálogo & Restaurantes | núcleo | Mantém cardápio, preço, disponibilidade e horário por restaurante. | REST interno e eventos |
| Clientes & Endereços | núcleo | Guarda cadastro, endereços e preferências, com posição retida por 90 dias. | REST interno e eventos |
| Pagamentos | núcleo | Autoriza e captura cartão tokenizado e Pix, sem armazenar dado sensível. | REST interno e eventos |
| Promoções & Cupons | núcleo | Valida cupom, calcula desconto e limita uso por campanha. | REST interno e eventos |
| Fidelidade | núcleo | Acumula e resgata pontos de pedidos entregues. | REST interno e eventos |
| Avaliações | núcleo | Recebe nota após a entrega e publica a média por restaurante. | REST interno e eventos |
| Rastreio (Tracking) | satélite | Recebe posição a cada 5 s, calcula ETA e distribui o mapa. | gRPC, WebSocket e eventos |
| Notificações | satélite | Envia push, e-mail e SMS a partir de eventos, com repetição. | eventos e REST interno |
| Integração Fiscal (ACL) | satélite | Traduz o pedido para o SOAP do ERP e enfileira emissões a 5 req/s. | eventos e REST interno |
| Event Bus | plataforma | Transporta eventos com entrega ao menos uma vez, ordem por chave e mensagens mortas. | eventos (publicação e assinatura) |
| PostgreSQL | plataforma | Banco relacional gerenciado, um schema por módulo e réplica de leitura. | SQL |
| Redis | plataforma | Cache de catálogo, contador de limite, sessão e última posição conhecida. | chave-valor |
| S3 + CDN | plataforma | Guarda imagens de cardápio e estáticos e os entrega por CDN. | HTTP e API de objetos |
| Observabilidade | plataforma | Recebe métricas, logs e traces e alerta sobre os SLOs. | telemetria |
| Adquirente / Pix | externo | Autoriza e captura cartão tokenizado e confirma Pix. | REST |
| Parceiro Logístico | externo | Aloca entregador e devolve status de coleta e entrega. | REST |
| APNs / FCM | externo | Entrega a notificação push nos celulares. | push HTTP/2 |
| ERP Fiscal | externo | Emite nota fiscal por SOAP, a 5 req/s. | SOAP |
| Provedor de Mapas | externo | Geocodifica endereço, calcula rota e fornece ETA de referência. | REST |

### 2. Fronteiras do núcleo modular

Os sete módulos são implantados juntos e conversam por chamada em processo, sempre pelo contrato público do outro módulo — interface de negócio, não de dados. `Pedidos` chama `Catálogo & Restaurantes` para validar preço e disponibilidade, `Clientes & Endereços` para resolver o endereço e `Pagamentos` para autorizar; o retorno é resultado de contrato, nunca entidade de persistência. O que interessa a mais de um módulo viaja por evento; quem escuta mantém projeção própria.

Cada módulo escreve e lê apenas o próprio schema: não há junção, consulta a tabela alheia nem chave estrangeira atravessando módulos. A consistência entre eles é eventual e declarada no evento, o que mantém aberta a extração de um módulo sem reescrever o domínio.

O teste de arquitetura roda no pipeline e quebra o build ao ver referência a classe interna de outro módulo, acesso a schema alheio ou evento fora do catálogo. É uma suíte pequena, de um dos 14 engenheiros.

### 3. Comunicação e contratos

Todo evento traz o pedido como chave de ordenação, versão e data; o consumo é idempotente pela chave.

| Evento | Produtor | Consumidores | Efeito |
|---|---|---|---|
| pedido.criado | Pedidos | Pagamentos, Notificações | Dispara a autorização e avisa o restaurante; nasce aguardando pagamento. |
| pagamento.aprovado | Pagamentos | Pedidos, Fidelidade, Notificações | Pedidos confirma, Fidelidade reserva pontos e o cliente recebe push. |
| pedido.confirmado | Pedidos | Rastreio, Notificações, Integração Fiscal (ACL) | Rastreio abre a sessão; a emissão entra na fila fiscal. |
| pedido.saiu | Pedidos | Rastreio, Notificações, Portal Web | Cliente vê o pedido a caminho e a operação o localiza no mapa. |
| entrega.posicao | Rastreio | BFF Mobile, Portal Web | Fanout por WebSocket ao cliente e mapa de operações atualizado. |
| pedido.entregue | Pedidos | Avaliações, Fidelidade, Notificações | Abre a janela de avaliação, credita pontos e pede a nota. |
| pedido.cancelado | Pedidos | Pagamentos, Rastreio, Notificações | Estorna a cobrança, encerra a sessão e avisa as partes. |
| nota.emitida | Integração Fiscal (ACL) | Pedidos, Notificações | Pedido passa a faturado e o cliente recebe a nota. |
| nota.falhou | Integração Fiscal (ACL) | Pedidos, Observabilidade | Marca pendência fiscal sem bloquear a entrega; alerta a operação. |
| avaliacao.registrada | Avaliações | Catálogo & Restaurantes, Portal Web | Recalcula a média do restaurante e atualiza o painel. |

### 4. Fluxos principais

**a) Do toque à confirmação.** 1. App → `API Gateway` → `BFF Mobile`. 2. `BFF Mobile` → `Pedidos`, com chave de idempotência. 3. `Pedidos` → `Catálogo & Restaurantes` e `Clientes & Endereços`. 4. `Pedidos` → `Promoções & Cupons` e `Pagamentos`. 5. `Pagamentos` → `Adquirente / Pix`; aprovado, publica `pagamento.aprovado`. 6. `Pedidos` confirma e publica `pedido.confirmado`; `Notificações` avisa o restaurante; p95 abaixo de 3 s.

**b) Acompanhamento no mapa.** 1. App do entregador → `BFF Mobile`, posição a cada 5 s. 2. `BFF Mobile` → `Rastreio`, por gRPC. 3. `Rastreio` grava a última posição no `Redis` e recalcula o ETA com o `Provedor de Mapas`. 4. `Rastreio` publica `entrega.posicao`. 5. `BFF Mobile` faz fanout por WebSocket ao app do cliente. 6. Cliente vê o entregador com atraso abaixo de 10 s.

**c) Emissão fiscal.** 1. `Pedidos` publica `pedido.confirmado`. 2. `Integração Fiscal (ACL)` consome e enfileira a emissão. 3. A ACL traduz para SOAP e chama o `ERP Fiscal` dentro de 5 req/s. 4. A ACL publica `nota.emitida`. 5. `Pedidos` marca faturado; `Notificações` envia a nota, em até 30 s. 6. Em falha, a ACL repete com espera crescente, publica `nota.falhou` e o pedido segue.

**d) Entrega e avaliação.** 1. Entregador confirma coleta; `BFF Mobile` → `Pedidos`. 2. `Pedidos` publica `pedido.saiu`; `Notificações` avisa o cliente; `Rastreio` intensifica a coleta. 3. Entregador confirma entrega; `BFF Mobile` → `Pedidos`. 4. `Pedidos` publica `pedido.entregue`; `Avaliações` abre a janela; `Fidelidade` credita pontos. 5. Cliente envia a nota; `BFF Mobile` → `Avaliações`. 6. `Avaliações` publica `avaliacao.registrada`; `Catálogo & Restaurantes` recalcula a média.

### 5. Por que o rastreio é satélite e não módulo

O rastreio tem o perfil de carga oposto ao do checkout. O checkout é curto, transacional e concentrado no instante da compra; o rastreio mantém conexões longas e abertas com cerca de 900 entregadores simultâneos no pico, recebe uma posição a cada 5 s por entregador e serve o mapa a quem acompanha o pedido. São dezenas de milhares de mensagens pequenas por minuto, cada uma sem valor transacional: perder uma posição não corrompe nada, porque a próxima chega em 5 s. Dentro do núcleo, esse fluxo competiria por threads e conexões com a confirmação de pedido, e lentidão no mapa viraria lentidão no checkout.

A escala também difere: o núcleo cresce com os pedidos, o rastreio cresce com os entregadores e os espectadores por entrega. Separado, escala por réplicas próprias e pode cair sem impedir venda — o pedido continua sendo criado, pago e entregue, e o cliente perde apenas a atualização visual.

### 6. Anticorrupção na integração fiscal

O `ERP Fiscal` é legado, fala SOAP e aceita 5 req/s, enquanto o pico do PratoJá é 3x a média. Uma chamada síncrona amarraria o checkout a um sistema que não escala e contaminaria o modelo interno com o formato fiscal. Por isso a integração é um satélite com anticorrupção: a ACL traduz pedido, itens, impostos e destinatário para o contrato SOAP, isola o vocabulário do ERP e é a única peça que conhece o schema legado. À frente dela há uma fila, e um consumidor limitado a 5 req/s retira dela: a capacidade do ERP vira ritmo de saída, não bloqueio de entrada.

Se o ERP cair, a fila absorve o atraso: as emissões ficam pendentes, a ACL repete com espera crescente e, esgotadas as tentativas, publica `nota.falhou` e move a mensagem para a fila de mensagens mortas. O pedido não bloqueia porque a emissão não está no caminho da confirmação: `Pedidos` publica `pedido.confirmado`, segue para a entrega e fica como faturamento pendente. A operação vê a pendência no `Portal Web` e em `Observabilidade`; a reconciliação reemite o que faltou. O custo aceito é nota atrasada; o evitado é checkout parado por um sistema de 5 req/s.

### 7. Visão em Mermaid

```mermaid
flowchart TB
  subgraph Borda
    GW[API Gateway]
    BFF[BFF Mobile]
    PORTAL[Portal Web]
  end
  subgraph Nucleo["Núcleo modular (um deploy)"]
    PED[Pedidos]
    CAT["Catálogo & Restaurantes"]
    CLI["Clientes & Endereços"]
    PAG[Pagamentos]
    PROMO["Promoções & Cupons"]
    FID[Fidelidade]
    AVA[Avaliações]
  end
  subgraph Satelites
    TRK["Rastreio (Tracking)"]
    NOT[Notificações]
    ACL["Integração Fiscal (ACL)"]
  end
  subgraph Plataforma
    BUS[Event Bus]
    PG[PostgreSQL]
    REDIS[Redis]
    S3["S3 + CDN"]
    OBS[Observabilidade]
  end
  subgraph Externos
    ADQ["Adquirente / Pix"]
    LOG[Parceiro Logístico]
    PUSH["APNs / FCM"]
    ERP[ERP Fiscal]
    MAP[Provedor de Mapas]
  end

  GW --> BFF
  GW --> PORTAL
  BFF --> PED
  BFF --> CAT
  BFF --> TRK
  BFF --> S3
  PORTAL --> PED
  PORTAL --> CAT

  PED --> CAT
  PED --> CLI
  PED --> PAG
  PED --> PROMO
  PED --> LOG
  PAG --> ADQ
  TRK --> REDIS
  TRK --> MAP
  LOG -.-> TRK
  NOT --> PUSH
  ACL --> ERP

  PED --> BUS
  PAG --> BUS
  TRK --> BUS
  ACL --> BUS
  AVA --> BUS
  BUS --> NOT
  BUS --> TRK
  BUS --> ACL
  BUS --> AVA
  BUS --> FID
  BUS --> OBS

  PED --> PG
  CAT --> PG
  CLI --> PG
  PAG --> PG
  PROMO --> PG
  FID --> PG
  AVA --> PG
```

### 8. O que decidimos NÃO fazer

- **Sem barramento por serviço.** Um único `Event Bus` gerenciado, com catálogo versionado; um broker por serviço multiplicaria custo e operação sem ganho.
- **Sem service mesh.** Sem SRE dedicado, a malha seria mais um componente para operar; retry, limite e telemetria ficam no `API Gateway` e nas bibliotecas.
- **Sem CQRS completo.** Só há projeção de leitura onde ela dói — mapa e média de restaurante —, não em todos os módulos.
- **Sem cache distribuído de carrinho.** O carrinho vive no app e é validado no checkout contra `Catálogo & Restaurantes`; cache compartilhado criaria estado concorrente sem receita.
- **Sem banco por módulo do núcleo.** Um `PostgreSQL` com schema por módulo entrega o isolamento que o teste de arquitetura cobra; sete bancos em 9 meses seria custo sem retorno.
