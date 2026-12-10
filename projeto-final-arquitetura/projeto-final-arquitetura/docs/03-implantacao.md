# Parte 2.2 — Diagrama de Implantação (UML)

Esta visão mostra **onde** cada artefato executa: dispositivos dos três perfis de usuário, borda, aplicação, dados, observabilidade, entrega e a rede do parceiro fiscal. Descreve nós (device ou execution environment), artefatos implantados e protocolos entre eles. A abstração é de **especificação**, não de fornecedor: cada nó é definido por tipo e requisito (Multi-AZ, TLS, autoscaling), instanciável em AWS, Azure ou GCP. Números vêm do cenário; estimativas sem dado explícito são rotuladas.

### 1. Zonas e nós

| Zona | Nó (device ou execution environment) | Artefatos implantados | Réplicas/AZ | Observação |
|---|---|---|---|---|
| Cliente | Smartphone iOS/Android (device) | App PratoJá, cache de cardápio e carrinho | milhões de devices | 3G; vitrine em menos de 3 s |
| Entregador | Smartphone (device) | App Entregador, buffer de posições | ~900 no pico | Posição a cada 5 s, com reenvio |
| Restaurante | Navegador/tablet (device) | Portal do Restaurante (SPA) | 6.000 lojas | Aceite, recusa e "saiu para entrega" |
| Borda | DNS + WAF + CDN + balanceador (gerenciado) | Regras WAF, certificados, listeners TLS | 3 AZ | Entrada única; termina TLS |
| Aplicação | API Gateway + BFF (contêiner) | Rotas, autenticação, agregação por perfil | 2–6 tarefas, 3 AZ | Autoscaling por CPU e fila |
| Aplicação | Núcleo modular (1 deploy) | Pedido, catálogo, pagamento, cliente, cupom | 3–12 tarefas, 3 AZ | Monolito modular; deploy canário |
| Aplicação | Satélite Rastreio | Ingestão de posição, janela geoespacial, WebSocket | 2–8 tarefas, 3 AZ | Canal WSS persistente |
| Aplicação | Satélite Notificações | Fan-out push/e-mail/SMS, templates | 2–4 tarefas, 3 AZ | Consome eventos do bus |
| Aplicação | Satélite Integração Fiscal | Worker SOAP, limite de 5 req/s, retry | 1–2 tarefas, 3 AZ | Fila absorve pico e manutenção |
| Dados | PostgreSQL primário | Schemas por módulo, partição diária de posição | Multi-AZ (2 AZ) | Sem IP público; TLS |
| Dados | Réplica de leitura | Mesmos schemas, somente leitura | 1 réplica, AZ distinta | Catálogo e relatórios |
| Dados | Redis gerenciado | Cache, sessão, posição quente, locks | primário + réplica | TLS e autenticação |
| Dados | Fila/event bus | Tópicos de pedido, pagamento, rastreio, fiscal | serviço regional | DLQ por consumidor |
| Dados | Object storage | Imagens de cardápio, comprovantes, exportações | redundância regional | Origem do CDN |
| Observabilidade | Coletor OpenTelemetry + backend | Traces, métricas, logs, alertas de SLO | 3 AZ | Amostragem adaptativa no pico |
| CI/CD | Pipeline + registry | Imagens por SHA, migrações, manifests | serviço regional | Canário e rollback automático |
| Parceiro fiscal | VPN gateway + rede do ERP (fora da nuvem) | Túnel IPsec, fila de saída, ERP SOAP | 2 túneis | 5 req/s, sem sandbox |

### 2. Conexões e protocolos

| Origem | Destino | Protocolo/porta | Por quê |
|---|---|---|---|
| Apps e portal | WAF/balanceador | HTTPS 443 (TLS 1.2+) | Entrada pública inspecionada na borda |
| Balanceador | API Gateway/BFF | HTTP 8080 na VPC | Tráfego interno de rede privada |
| BFF | Núcleo modular | HTTP/2 8443 com mTLS | Autenticação de serviço |
| App entregador | Rastreio | WSS 443 | Canal persistente para posição a cada 5 s |
| Núcleo e satélites | PostgreSQL primário | PostgreSQL 5432 com TLS | Escritas transacionais do pedido |
| Núcleo e satélites | Réplica de leitura | PostgreSQL 5432 com TLS | Leituras de catálogo fora do primário |
| Núcleo e satélites | Redis | TLS 6379 + AUTH | Cache e dados quentes |
| Núcleo e satélites | Fila/event bus | TLS 5671 (AMQP) ou 443 | Desacoplamento e absorção do pico 3x |
| Notificações | APNs/FCM | HTTPS 443 (HTTP/2) | Push para 95% em 10 s |
| Núcleo | Adquirente/pagamento | HTTPS 443 | Tokenização; PAN não é armazenado |
| Núcleo | Parceiro logístico e mapas | HTTPS 443 | Roteamento e geocodificação terceirizados |
| Integração Fiscal | VPN gateway | IPsec IKEv2, UDP 500/4500, ESP | Túnel dedicado até o parceiro |
| VPN gateway | ERP SOAP | HTTPS 443 sobre o túnel | NF em até 30 s, limitada a 5 req/s |
| Aplicação e CDN | Object storage | HTTPS 443 (endpoint privado e origem restrita) | Upload e cache de imagens |
| Todos os nós | Coletor OpenTelemetry | OTLP 4317 (gRPC/TLS) | Traces, métricas e logs correlacionados |

### 3. Dimensionamento e custo (estimativa)

O pico define a conta: 150 mil pedidos/dia dão ~1,7 pedido/s na média e ~5,2 no pico. O volume dominante não é o checkout, e sim a posição: 900 entregadores a cada 5 s geram ~180 escritas/s, mais fan-out por WebSocket e push e ~750 mil eventos de status/dia. Imagens de cardápio dominam o egress, porque o público está em 3G.

Os valores são **ordem de grandeza** para uma região com três AZ, em reais/mês, e provam que o desenho cabe no teto.

| Bloco | Faixa mensal (R$ mil) | O que puxa o custo |
|---|---|---|
| Aplicação (contêineres gerenciados, 5 serviços) | 32–36 | Tarefas em 3 AZ e autoscaling |
| Banco PostgreSQL Multi-AZ + réplica | 45–51 | Instância duplicada, storage e IOPS |
| Cache Redis com réplica | 6–8 | Memória e réplica em AZ distinta |
| Fila/event bus | 4–6 | Volume de eventos e retenção |
| CDN, egress e object storage | 29–35 | Imagens e saída para 3G |
| Observabilidade | 16–20 | Traces, logs e retenção de 30 dias |
| VPN/IPsec, WAF, balanceador e NAT | 10–12 | Túneis, borda e IPs |
| **Soma** | **~142–168** | Ponto médio ≈ R$ 155 mil |
| Folga até o teto de R$ 180 mil | 10–15% | Pico sazonal e câmbio |

O ponto médio deixa folga de ~14%. Se todos os blocos encostarem no topo, a alavanca é cortar retenção de logs e amostragem de traces, não banco ou borda.

### 4. Disponibilidade e continuidade

- **Perda de uma AZ:** o balanceador drena a AZ, o autoscaling repõe capacidade e o PostgreSQL Multi-AZ promove a réplica síncrona: RTO de segundos a 2 minutos, RPO zero.
- **Perda da região:** recuperação, não HA. Restore point-in-time em nova região, infraestrutura por código: RTO de 4 a 8 h e RPO de 15 min; no intervalo, vitrine em cache e checkout pausado.
- **Falha do banco primário:** failover para a standby, com pool e retry na aplicação: RTO de 2 a 5 min, RPO próximo de zero; a réplica pode ser promovida e recriada.
- **Falha do ERP fiscal:** a integração para, o pedido não: a fila retém, o worker aplica backoff e a NF sai na volta. O RTO do parceiro é externo; o nosso é não perder evento.
- **Queda do CDN:** o app cai para o cache local e imagens menores: RTO de minutos, degradação visual.

| Evento | RTO ilustrativo | RPO ilustrativo |
|---|---|---|
| Perda de 1 AZ | < 2 min | 0 |
| Falha do primário | 2–5 min | ~0 |
| Perda de região | 4–8 h | ≤ 15 min |
| ERP indisponível | sem perda; atraso na NF | 0 |
| CDN degradado | < 10 min | 0 |

**Por que não há multi-região ativa-ativa:** duplicar banco, cache e observabilidade em duas regiões consome a folga do orçamento e adiciona replicação cross-region e testes de consistência que 14 engenheiros sem SRE não sustentam. Os 99,9% no pico são atingíveis com três AZ, e o RTO/RPO acima é aceitável para delivery; ativa-passiva fica para depois do lançamento.

### 5. Segurança de rede e dados

A VPC se divide em sub-redes **públicas** (balanceador, WAF, NAT) e **privadas** (aplicação, dados). Banco e cache não têm IP público nem rota para a internet e só aceitam conexão dos security groups da aplicação; o acesso administrativo passa por bastion/SSM auditado. Objetos vão ao storage por endpoint privado, e o CDN acessa a origem restrita.

Segredos ficam em cofre gerenciado, com rotação e leitura em tempo de execução. Todo tráfego é TLS: borda, banco, cache, bus, OTLP e túnel IPsec. Em repouso, banco, storage, backups e logs usam chave gerenciada. A posição do entregador é dado pessoal: partição diária, expurgo automático em 90 dias, acesso registrado e finalidade declarada; análise usa dado agregado ou pseudonimizado, com menor privilégio por função.

### 6. Operação com 14 pessoas e sem SRE

A operação se apoia em runbook, alerta por sintoma e automação de deploy. Runbooks curtos cobrem os cinco incidentes prováveis — failover de banco, fila represada, ERP fora, CDN degradado e pico acima do previsto —, com diagnóstico e escalonamento. Alertas são por **sintoma de negócio**, não por CPU: checkout p95 acima de 3 s, erro acima de 0,1%, idade da fila fiscal, atraso de push, erro de ETA.

O deploy é canário: 5%, 15 minutos de observação, 25%, 100%, com rollback automático por queima de orçamento de erro. O error budget é de 0,1% ao mês (~43 minutos); esgotado, o time prioriza confiabilidade. O plantão rotaciona entre os dois squads, uma semana por vez, com handoff escrito.

Serviços gerenciados são decisão de **time**, não de tecnologia: sem SRE, cada hora em patch de banco ou cluster é hora que não vai para o produto, e Kubernetes gerenciado exigiria especialização que 14 pessoas não têm.

### 7. Visão em Mermaid

```mermaid
flowchart TB
  subgraph DEV["Dispositivos"]
    CLI["App Cliente"]
    ENT["App Entregador"]
    RES["Portal Restaurante"]
  end
  subgraph EDGE["Borda (3 AZ)"]
    DNS["DNS gerenciado"]
    WAF["WAF + CDN"]
    LB["Balanceador"]
  end
  subgraph APP["Aplicação (3 AZ)"]
    GW["API Gateway + BFF"]
    CORE["Núcleo modular"]
    TRK["Satélite Rastreio"]
    NOT["Satélite Notificações"]
    FIS["Satélite Integração Fiscal"]
  end
  subgraph DATA["Dados"]
    PG[("PostgreSQL primário Multi-AZ")]
    PGR[("Réplica de leitura")]
    RED[("Redis com réplica")]
    BUS[["Fila / event bus"]]
    S3[("Object storage")]
  end
  subgraph OBS["Observabilidade"]
    OTC["Coletor OpenTelemetry"]
    OTB["Backend traces/métricas/logs"]
  end
  subgraph CICD["CI/CD"]
    PIPE["Pipeline + registry"]
  end
  subgraph PARCEIRO["Parceiro fiscal (fora da nuvem)"]
    VPN["VPN gateway IPsec"]
    ERP["ERP SOAP 5 req/s"]
  end
  CLI --> DNS --> WAF --> LB --> GW
  ENT --> WAF
  RES --> WAF
  ENT -.->|WSS| TRK
  GW --> CORE
  CORE --> PG
  CORE --> PGR
  CORE --> RED
  CORE --> BUS
  CORE --> S3
  TRK --> BUS
  BUS --> NOT
  BUS --> FIS
  FIS -->|túnel| VPN --> ERP
  WAF --> S3
  CORE --> OTC --> OTB
  PIPE --> CORE
```

### 8. Riscos de infraestrutura

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Estouro do teto de custo no pico | Média | Alto | Orçamento por bloco, alerta em 80% do teto e corte de retenção |
| ERP fiscal indisponível na manutenção noturna | Alta | Médio | Fila de saída com retry e DLQ; emissão fora da janela, sem bloquear pedido |
| Perda de AZ durante o pico | Baixa | Alto | Multi-AZ, autoscaling e teste trimestral de failover |
| Retenção indevida de posição | Baixa | Alto | Expurgo em 90 dias, acesso auditado e revisão de logs |
| Equipe sem SRE sobrecarregada em incidente | Média | Alto | Runbooks, plantão rotativo e canário com rollback |
