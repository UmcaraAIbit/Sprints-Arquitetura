# Projeto final — arquitetura do PratoJá (app de delivery)

**Entrega:** 09/12/2026 · **Integrante:** Jonas Colin · **Status:** Aceito
**Disciplina:** Arquitetura de Software — projeto final, 100% conceitual (sem código).

Documentação arquitetural completa do **PratoJá**, um aplicativo de delivery descrito em um cenário com números e restrições dadas. O repositório reúne a análise do cenário com os atributos de qualidade priorizados (ISO/IEC 25010), o **diagrama de componentes**, o **diagrama de implantação (UML)**, o roteiro do pitch e a **rubrica de peer review**.

A tese do trabalho é simples: com **14 engenheiros**, **sem SRE dedicado** e teto de **R$ 180 mil/mês**, a arquitetura correta não é a mais distribuída — é a que entrega disponibilidade e tempo real gastando o mínimo de operação. Por isso o desenho é **núcleo modular + três satélites**, e não uma malha de microsserviços.

## Sumário

1. [O cenário](#1-o-cenário)
2. [Parte 1 — Análise e atributos de qualidade](#2-parte-1--análise-e-atributos-de-qualidade)
3. [Parte 2.1 — Diagrama de Componentes](#3-parte-21--diagrama-de-componentes)
4. [Parte 2.2 — Diagrama de Implantação](#4-parte-22--diagrama-de-implantação)
5. [Parte 3 — Pitch e peer review](#5-parte-3--pitch-e-peer-review)
6. [Parte 4 — Reflexão](#6-parte-4--reflexão)
7. [Referências](#7-referências)
8. [Publicação](#8-publicação)

## 1. O cenário

> **Natureza do documento:** esta é a descrição textual do sistema entregue pelo professor na abertura do projeto final. Ela é a fonte primária da análise: tudo o que vem depois (requisitos, atributos, componentes e implantação) precisa ser rastreável a uma restrição ou necessidade escrita aqui. Escopo: projeto final da disciplina, entrega 100% conceitual.

### 1. O produto

O **PratoJá** é um aplicativo de delivery de refeições. O cliente escolhe um restaurante, monta o pedido, paga dentro do app e acompanha a entrega no mapa em tempo real. O restaurante recebe o pedido em um portal próprio, aceita ou recusa, e informa quando o pedido sai. O entregador (próprio ou de frota parceira) recebe a corrida em um app separado e atualiza o status até a entrega.

Depois da entrega, o cliente avalia o pedido e acumula pontos em um programa de fidelidade. Promoções e cupons são o principal instrumento comercial da empresa.

### 2. Números do negócio (dados do enunciado)

| Indicador | Valor |
|---|---|
| Cidades em operação | 8 |
| Restaurantes parceiros | 6.000 |
| Pedidos por dia | 150 mil |
| Entregadores ativos | 1.200 próprios + frota terceirizada |
| Janela de pico | 19h às 21h, quando o volume chega a **3x a média diária** |
| Ticket médio | R$ 62 |
| Clientes ativos por mês | 2,4 milhões |
| Entregadores simultâneos no pico | cerca de 900 |

### 3. Restrições do projeto (dadas, não negociáveis)

1. **Orçamento de nuvem limitado.** O teto de infraestrutura é da ordem de **R$ 180 mil por mês**, incluindo banco, filas, CDN, observabilidade e tráfego de saída. Toda escolha de arquitetura precisa caber nesse teto no pico.
2. **Equipe pequena.** **14 engenheiros**, organizados em 2 squads (Produto/Pedido e Plataforma/Logística). Não existe time de SRE dedicado: quem opera é quem desenvolve.
3. **Prazo de mercado.** Lançamento em **2 cidades em 9 meses**; as outras 6 entram depois, sem redesenho.
4. **Integração com ERP fiscal legado.** O único fornecedor de emissão de nota fiscal expõe uma API SOAP antiga, com limite de 5 requisições por segundo, sem sandbox e com janela de manutenção noturna. Não há alternativa de fornecedor no contrato.
5. **LGPD.** Dados de localização do entregador são dado pessoal: finalidade declarada, retenção de **90 dias** e acesso registrado.
6. **Rede do usuário.** Boa parte dos clientes usa **3G** em região periférica; o app precisa abrir a vitrine em até 3 s nesse cenário.
7. **Pagamento.** Cartão tokenizado no provedor (a empresa não armazena PAN) e Pix. Estorno e reembolso são obrigatórios.
8. **Sem frota própria de otimização.** O roteamento usa um parceiro logístico; o PratoJá não constrói otimizador de rotas.

### 4. O que o negócio considera sucesso

- **Pedido confirmado é receita.** Um pedido que falha no checkout no pico custa a venda, o cupom e a reputação no app.
- **ETA errado é a maior fonte de reclamação.** O cliente tolera esperar; não tolera ser enganado sobre o tempo.
- **Reembolso e cancelamento são caros.** Pedido pago e não entregue gera estorno, cupom de desculpa e atendimento humano.
- **Custo por pedido precisa cair com escala**, não subir: margem unitária apertada.
- **Dado de localização é passivo jurídico**, não ativo: guardar o mínimo, pelo tempo mínimo.

### 5. Escopo explicitamente fora

- Marketplace de lojas e produtos não alimentícios.
- Frota própria de veículos e otimização de rotas.
- Antifraude sofisticado de cartão (usa o do provedor).
- Recomendação personalizada por machine learning (fase 2).

### 6. Métricas de referência citadas pelo enunciado

| Métrica | Meta indicada |
|---|---|
| Toque em "finalizar" até confirmação do pedido | p95 abaixo de 3 s |
| Atualização da posição do entregador | a cada 5 s, com atraso de exibição abaixo de 10 s |
| Erro de ETA | média abaixo de 3 min |
| Disponibilidade do checkout no pico | 99,9% ao mês |
| Entrega da notificação de status | 95% em até 10 s |
| Emissão de nota fiscal após confirmação | até 30 s |
| Retenção de posição do entregador | 90 dias, com registro de acesso |

---

**Como usar este documento:** a Parte 1 (análise) cita cada restrição e cada métrica acima; a Parte 2 (componentes e implantação) precisa mostrar onde cada uma é atendida; a reflexão e o peer review avaliam se a solução proposta respeita o teto de custo e o tamanho do time. Onde o texto não define um número, a análise adota uma **estimativa ilustrativa** e a rotula como tal.


## 2. Parte 1 — Análise e atributos de qualidade

Esta análise parte do cenário fixado em 00-cenario.md e opera em quatro passos. Separa o que o enunciado afirma do que cala, rotulando lacunas como estimativa ilustrativa. Converte restrição em consequência arquitetural, para que a Parte 2 não decida sem origem. Prioriza RNFs por impacto no negócio, ordena os atributos da ISO/IEC 25010:2011, escreve cenários verificáveis e fecha conflitos e rastreabilidade.

### 1. Leitura do cenário

**O que o enunciado diz.** O PratoJá opera em 8 cidades, com 6.000 restaurantes, 150 mil pedidos por dia, ticket médio de R$ 62 e 2,4 milhões de clientes ativos por mês. São 1.200 entregadores próprios mais frota terceirizada, cerca de 900 simultâneos no pico das 19h às 21h, quando o volume chega a 3x a média diária. O teto de nuvem é de R$ 180 mil por mês, com banco, filas, CDN, observabilidade e egress. A equipe tem 14 engenheiros em 2 squads, sem SRE, e 9 meses para lançar em 2 cidades, com as outras 6 depois, sem redesenho. O ERP fiscal é legado: SOAP a 5 req/s, sem sandbox, manutenção noturna, sem fornecedor alternativo. A LGPD trata a posição do entregador como dado pessoal, com retenção de 90 dias e acesso registrado. Clientes em 3G precisam da vitrine em até 3 s, e o pagamento usa cartão tokenizado no provedor e Pix, sem PAN na empresa. O roteamento é terceirizado.

**Natureza do negócio.** Três traços explicam as decisões seguintes. Margem apertada: com ticket de R$ 62 e teto de R$ 180 mil para 4,5 milhões de pedidos mensais, o custo admissível fica perto de R$ 0,04 por pedido (estimativa ilustrativa), então custo é requisito, não consequência. Pico previsível: 150 mil pedidos por dia dão cerca de 1,7 por segundo na média e 5,2 no pico (estimativa ilustrativa); o volume é modesto, e a dificuldade está na coincidência de dependências — pagamento, ERP, roteamento e push na mesma janela de 3 s do pior minuto. ETA como promessa: o cliente tolera esperar e não tolera ser enganado sobre o tempo, o que torna a qualidade da posição uma variável de receita.

**O que o enunciado não diz.** Cada lacuna abaixo foi fechada com estimativa rotulada:

- Repartição do volume entre as 2 cidades do lançamento e as 8: adoto 150 mil por dia como alvo de projeto, com as 2 cidades em cerca de 40% (estimativa ilustrativa).
- Nível de serviço de pagamento e roteamento: p95 de 800 ms e 1,5 s (estimativa ilustrativa); cancelamento e estorno em 3% dos pedidos (estimativa ilustrativa).
- Se a nota fiscal bloqueia a confirmação: assumo que não; depende de pagamento e aceite do restaurante.
- Recuperação: RPO de 15 min e RTO de 2 h na mesma região (estimativa ilustrativa); guarda fiscal e 90 dias de posição são políticas distintas.

### 2. Restrições que viram decisão

| Restrição | Consequência arquitetural | Onde ela aparece depois |
|---|---|---|
| Teto de R$ 180 mil por mês, com banco, filas, CDN, observabilidade e egress | Custo vira requisito: uma região com 3 AZs, escala contida, cache antes de banco | Região única e RNF-07 |
| 14 engenheiros em 2 squads, sem SRE | Poucos serviços operáveis; on-call de quem escreve o código | Decomposição e operação |
| 9 meses, 2 cidades, outras 6 sem redesenho | Fatiamento por cidade e eventos versionados desde o início | Partição por cidade |
| ERP SOAP a 5 req/s, sem sandbox, manutenção noturna | Fronteira assíncrona, taxa controlada, idempotência e dublê de teste | ACL fiscal e fila de emissão |
| LGPD: posição pessoal, 90 dias, acesso registrado | Minimização na ingestão, retenção por janela, leitura registrada | Rastreio e retenção |
| 3G com vitrine em até 3 s | Orçamento de latência na borda, payload mínimo, tela em uma chamada | BFF móvel e CDN |
| Cartão tokenizado e Pix, sem PAN | Nenhum PAN trafega, repousa ou aparece em log | Pagamentos e segurança |
| Roteamento terceirizado, sem otimizador | ETA como dependência externa: cache, faixa e fallback simples | Rastreio e contrato logístico |

### 3. Requisitos não-funcionais priorizados

| RNF | Métrica (valor do enunciado) | Prioridade | Atributo ISO/IEC 25010:2011 | Por que essa prioridade |
|---|---|---|---|---|
| RNF-01 Latência de confirmação | p95 abaixo de 3 s, do toque à confirmação | P1 | Eficiência de desempenho | Acima disso o cliente abandona com o cupom já gasto |
| RNF-02 Disponibilidade do checkout | 99,9% no pico; cerca de 43 min por mês (estimativa ilustrativa) | P1 | Confiabilidade | Minuto fora é receita perdida e cliente que não volta |
| RNF-03 Rastreio e posição | 5 s por posição, exibição com atraso abaixo de 10 s | P2 | Eficiência de desempenho | Atraso de 10 s sustenta o mapa; perder a posição, não |
| RNF-04 Erro de ETA | erro médio abaixo de 3 min | P2 | Adequação funcional | Depende de terceiro e degrada antes de derrubar |
| RNF-05 Notificação de status | 95% entregues em até 10 s | P2 | Confiabilidade | Aumenta ligações, mas não impede o pedido |
| RNF-06 Emissão fiscal | nota em até 30 s após a confirmação | P1 | Confiabilidade | Sem nota o restaurante não fatura e a operação para |
| RNF-07 Custo por pedido | R$ 180 mil por mês; cerca de R$ 0,04 por pedido (estimativa ilustrativa) | P1 | Eficiência de desempenho | Teto duro: estourar inviabiliza o modelo |
| RNF-08 Segurança de pagamento | 100% tokenizado, zero PAN armazenado ou logado | P1 | Segurança | Vazamento de cartão encerra o negócio |
| RNF-09 Privacidade e LGPD | 90 dias de retenção, 100% dos acessos registrados | P1 | Segurança | Obrigação legal sobre dado pessoal, dano irreversível |
| RNF-10 Desempenho em 3G | vitrine em até 3 s | P2 | Eficiência de desempenho | Em rede lenta a conversão cai antes do checkout |

Nenhum dos dez é P3: todos vêm do enunciado como meta ou restrição; P3 fica para derivados adiáveis.

### 4. Atributos de qualidade priorizados (ISO 25010)

1. **Confiabilidade.** O dinheiro entra pelo checkout e pela nota. 99,9% no pico, sem SRE e com dependências lentas, exige desenho para falha parcial: o pedido aceito sobrevive à AZ caída, ao timeout do ERP e ao estorno.
2. **Eficiência de desempenho.** Concentra as metas visíveis — 3 s, 3G, posição a cada 5 s — e o custo, que é eficiência de recursos; decide se o pico de 3x cabe no orçamento.
3. **Segurança.** PAN tokenizado, posição como dado pessoal e acesso registrado: o custo do erro é jurídico e irreversível.
4. **Usabilidade.** Em 3G, usabilidade é clareza de promessa: faixa de tempo honesta converte mais que mapa bonito.
5. **Manutenibilidade.** Quatorze pessoas mantêm tudo e ainda abrem 6 cidades; modularidade e contratos versionados seguram o custo de mudança.

**Fora do top 5.** Compatibilidade saiu: a interoperabilidade já está resolvida por contrato — a ACL absorve o SOAP, o barramento padroniza eventos — e virou requisito interno de confiabilidade. Portabilidade saiu: região única, sem multi-nuvem, lock-in aceito. Adequação funcional é pré-requisito de escopo, não qualidade a ranquear.

**Critério de desempate.** Em empate, vence o atributo que reduz risco de receita ou sanção com menor custo operacional; persistindo, decide a probabilidade do dano vezes o custo de mitigar.

### 5. Cenários de qualidade

| Estímulo | Fonte | Artefato | Ambiente | Resposta | Medida de resposta |
|---|---|---|---|---|---|
| 3x a média entre 19h e 21h, com 900 entregadores e 5,2 pedidos/s (estimativa ilustrativa) | Clientes e restaurantes | BFF, Pedidos, Pagamentos | Pico, 3 AZs saudáveis | Admissão controlada, catálogo em cache, fila fiscal absorve o excedente | p95 abaixo de 3 s e checkout em 99,9% |
| Queda de uma AZ no jantar | Infraestrutura | PostgreSQL Multi-AZ e réplica, barramento | Pico | Failover, consumidores reprocessam, pedido pago permanece | Nenhum pedido pago sem registro; retomada em 5 min (estimativa ilustrativa) |
| ERP em manutenção noturna por 2 h | ERP legado | ACL fiscal e fila | Fora do pico, com notas pendentes | Chamadas enfileiradas com recuo, emissão retomada sem duplicar | 100% das notas em até 30 s após o retorno, zero duplicidade |
| Entregador 4 min sem sinal | App do entregador | Rastreio em tempo real | Operação normal | Última posição com carimbo, operação alertada, ETA em faixa | Carimbo dentro de 10 s com sinal; pedido não é cancelado |
| Emissor nega o cartão no pico | Provedor de pagamento | Pagamentos e checkout | Pico | Resposta rápida, pedido não criado, oferta de Pix, carrinho preservado | p95 abaixo de 3 s, zero cobrança duplicada, recuperação parcial por Pix |
| Vitrine em 3G, 400 kbps e 300 ms (estimativa ilustrativa) | Rede móvel | BFF e CDN | Rede lenta, cache aquecido | Primeira dobra antes do restante, imagens comprimidas, ETA em faixa | Vitrine interativa em até 3 s |

### 6. Conflitos entre atributos e como resolvemos

| Conflito | Tensão | Como resolvemos | Onde a solução cede |
|---|---|---|---|
| Rastreio em tempo real versus custo | Cerca de 180 posições por segundo (estimativa ilustrativa) para gravar e reler | Lote no app, escrita agrupada, retenção por janela | O histórico fino de trajeto não fica consultável além da janela curta |
| Consistência do pedido versus disponibilidade | Esperar pagamento, cardápio e aceite na mesma transação derruba o checkout | Aceite durável antes da resposta, etapas seguintes por saga idempotente | A consistência deixa de ser imediata: o status fecha segundos depois |
| Notificação instantânea versus custo de push | Notificar toda transição de 150 mil pedidos por dia multiplica chamadas | Push só em transições percebidas, com eventos agrupados | Nem toda mudança de estado vira notificação |
| Auditoria fiscal versus prazo de 30 s | Trilha completa custa tempo no caminho crítico | Emissão assíncrona com fila, retentativa e auditoria fora do fluxo | A nota sai depois da confirmação; o pedido nunca espera o ERP |
| Segurança versus atrito no checkout | Verificação extra em todo pedido protege, mas derruba a conversão | Tokenização e verificação só quando o provedor sinaliza risco | Abre mão de segurança uniforme: o risco residual é precificado |

### 7. Rastreabilidade cenário → RNF → atributo → componente

| Cenário | RNF | Atributo ISO/IEC 25010:2011 | Componente ou decisão da Parte 2 |
|---|---|---|---|
| Pico de 3x no jantar | RNF-01, RNF-02, RNF-07 | Eficiência de desempenho, Confiabilidade | BFF móvel, Pedidos, cache de catálogo |
| Queda de uma AZ | RNF-02, RNF-06 | Confiabilidade | PostgreSQL Multi-AZ, réplica, barramento |
| ERP fiscal fora do ar | RNF-06 | Confiabilidade | ACL fiscal e fila de emissão |
| Entregador sem sinal | RNF-03, RNF-04 | Eficiência de desempenho, Adequação funcional | Rastreio em tempo real e contrato logístico |
| Pagamento negado | RNF-01, RNF-08 | Segurança, Eficiência de desempenho | Pagamentos, tokenização e fluxo de Pix |
| Cliente em 3G | RNF-10, RNF-01 | Eficiência de desempenho, Usabilidade | BFF móvel, CDN e orçamento de latência |

A Parte 2 herda esta tabela como lista de verificação: cada linha precisa indicar onde a meta é medida e qual decisão a sustenta.


## 3. Parte 2.1 — Diagrama de Componentes

![Diagrama de componentes do PratoJá: canais, borda, núcleo modular, satélites, plataforma e sistemas externos](docs/img/componentes.png)

*Imagem versionada em [`docs/img/componentes.png`](docs/img/componentes.png). A descrição completa, com responsabilidades, contratos e fluxos, vem a seguir.*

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


## 4. Parte 2.2 — Diagrama de Implantação

![Diagrama de implantação UML: dispositivos, borda global, região com três AZs, dados gerenciados, observabilidade, CI/CD e parceiro fiscal via VPN](docs/img/implantacao.png)

*Imagem versionada em [`docs/img/implantacao.png`](docs/img/implantacao.png). Nós, protocolos, custo por bloco e continuidade vêm a seguir.*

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


## 5. Parte 3 — Pitch e peer review

**Pitch (10 a 15 min).** O roteiro completo, com a fala de cada slide, gestão de tempo e as 10 perguntas prováveis da banca, está em [docs/06-roteiro-pitch.md](docs/06-roteiro-pitch.md). A apresentação tem **14 slides**: cenário e restrições → método → atributos priorizados → arquitetura em uma frase → componentes → por que não microsserviços puros → rastreio como satélite → implantação → custo → integração fiscal → riscos → crise (3x no jantar e queda de AZ) → reflexão e fechamento.

**Slides:** [slides/pratoja.pptx](slides/pratoja.pptx) (editável) e [slides/pratoja.pdf](slides/pratoja.pdf).

**Peer review.** A rubrica está em [docs/04-rubrica-peer-review.md](docs/04-rubrica-peer-review.md), com seis critérios ponderados — (1) aderência ao cenário e às restrições, (2) priorização de atributos ISO 25010 justificada, (3) diagrama de componentes com responsabilidades e comunicação, (4) diagrama de implantação com nós, rede, dados e custo, (5) coerência entre decisão e requisito (trade-offs explícitos), (6) clareza do pitch — descritores de 1 a 4 por critério, roteiro de feedback escrito e uma versão pronta para colar no Google Forms.

## 6. Parte 4 — Reflexão

### 4.1 O diagrama de implantação para quem opera

O diagrama de componentes responde a uma pergunta de software: quem conversa com quem e por qual contrato. O diagrama de implantação responde a uma pergunta de operação: onde isso roda, em que rede, com que armazenamento, com que dependência externa e a que custo. A primeira pergunta produz um desenho elegante; a segunda produz um sistema operável. Para quem fica de plantão, o diagrama de implantação é o mapa que diz onde olhar quando algo cai às 19h.

Traduzir software para o mundo físico e para a nuvem significa transformar componentes em nós, artefatos em pacotes instalados, chamadas em conexões de rede com porta e protocolo, e estados em armazenamento com política de retenção. Cada nó é, ao mesmo tempo, uma promessa de capacidade e uma linha de fatura. Um diagrama que não mostra isso deixa a operação com parte da informação: ela sabe o que o sistema faz, mas não sabe o que quebra, o que escala e o que custa.

Sem esse documento, a equipe de infraestrutura perde capacidade, custo, rede, ponto único de falha e recuperação. Perde capacidade quando não distingue o nó sem estado, que pode ser replicado, do banco, que guarda estado e exige promoção de réplica. Perde custo quando não consegue somar instância, armazenamento, tráfego de saída e CDN, e passa a discutir orçamento com uma planilha que não corresponde ao desenho. Perde rede quando não separa tráfego público de privado, não sabe qual caminho atravessa a VPN e não consegue dizer o que precisa de IP público. Perde a visão dos pontos únicos de falha quando o desenho esconde que o gateway, o link fiscal ou um worker é uma caixa só. Perde o plano de recuperação quando não sabe qual banco promove, qual réplica assume leitura e o que volta do backup. Perde, ainda, a resposta jurídica: onde a posição do entregador é gravada, por quanto tempo e quem a acessa.

No PratoJá, o diagrama de implantação sustenta a promessa de uma região com três AZs. Ele precisa mostrar o monolito modular distribuído entre as zonas, o PostgreSQL Multi-AZ com réplica de leitura, o Redis, o barramento de eventos e os satélites de Rastreio, Notificações e Integração Fiscal. Precisa mostrar o S3 com CDN na borda, que é o que permite abrir a vitrine em até 3 s em 3G, e a VPN ou o link privado até o ERP fiscal, único caminho para emitir nota e ponto que exige fila e contenção para não estourar as 5 req/s do SOAP.

A posição do entregador mostra por que o diagrama precisa de fluxo, e não só de caixas. A atualização a cada 5 s e a exibição com atraso abaixo de 10 s dizem onde a escrita cai: no banco, no cache ou no barramento. Cerca de 900 entregadores simultâneos no pico passam por esse caminho, e o dado fica retido por 90 dias. Sem esses números no desenho, a equipe dimensiona o banco pelo total de pedidos e descobre no pico que o gargalo era a escrita de posição.

O teto de R$ 180 mil por mês só é verificável se o diagrama tiver custo por nó. Sem isso, o orçamento vira uma planilha paralela que ninguém atualiza quando alguém aumenta uma instância ou liga uma réplica. Com o custo no diagrama, a pergunta "cabe no pico?" tem resposta visual: o que é fixo, o que cresce com 150 mil pedidos por dia e o que triplica entre 19h e 21h.

Quando o diagrama envelhece, a infraestrutura real segue outro desenho. Alguém abre uma porta no console para resolver um incidente, uma réplica é promovida e não volta, uma sub-rede muda de faixa, um bucket ganha política de retenção diferente da documentada. A deriva de configuração não aparece no diagrama; aparece na fatura, no teste de recuperação e no plantão. O custo surpresa chega como tráfego de saída ou instância esquecida. O incidente sem mapa chega como busca por qual AZ, qual fila e qual versão. O teste de recuperação revela que o standby não estava onde o desenho dizia. A auditoria de LGPD pergunta onde ficam as posições dos últimos 90 dias e quem acessou, e o diagrama não responde.

Manter o diagrama vivo custa menos do que reconstruí-lo durante um incidente. Na prática, isso significa tratá-lo como artefato versionado, revisado a cada mudança de infraestrutura, ligado ao código de provisionamento e à tabela de custo, com data da última verificação e um dono. O diagrama de implantação deixa de ser figura de relatório e passa a ser ferramenta de operação quando o plantonista consegue navegar por ele até o nó que está falhando.

### 4.2 Peer review como ferramenta de aprendizado

Comparar projetos diferentes com o mesmo método é o que transforma o peer review em aprendizado, e não em concurso de simpatia. Quando todos os grupos recebem o mesmo cenário e a mesma rubrica, o avaliador vê soluções distintas para o mesmo problema: um grupo corta serviços, outro os multiplica; um coloca custo no diagrama, outro só no texto; um prioriza disponibilidade, outro prioriza custo. A repetição do método sobre projetos diferentes cria repertório. O avaliador começa a reconhecer padrões que funcionam e anti-padrões que se repetem, como o satélite sem dono, o diagrama sem custo e a lista de atributos sem métrica.

Quem avalia aprende ao explicar por que algo é frágil. Dizer "não gostei" é fácil; dizer "este componente único concentra checkout e rastreio, então uma falha nele derruba a venda e o mapa ao mesmo tempo" exige reconstruir o caminho da requisição e testar a própria compreensão. Ensinar, mesmo na forma de um comentário escrito, obriga o avaliador a procurar evidência e a separar o que é preferência do que é consequência. Muitas vezes o comentário que o avaliador escreve para o outro grupo vale mais para o projeto dele.

O risco do peer review é conhecido: nota por simpatia, viés de proximidade e feedback vago. Grupos que se conhecem evitam nota baixa; quem apresenta depois tende a ser comparado com o primeiro; elogios genéricos substituem análise. A rubrica mitiga esses riscos ao deslocar a conversa para descritores concretos e evidência citável. Não elimina o viés, mas torna a nota auditável: se o avaliador deu nível 2 em implantação, precisa dizer qual nó, qual AZ ou qual linha de custo faltou. O comentário obrigatório nos extremos e a separação por critério também impedem que uma apresentação bonita compense um diagrama fraco ou que uma antipatia derrube um projeto tecnicamente sólido. O desenho da atividade ajuda: pares cruzados, comentário escrito antes de ver a nota dos outros e uma amostra revisada pelo professor reduzem o espaço para o acordo tácito.

O que o grupo aprendeu ao avaliar os colegas foi, antes de tudo, calibrar o próprio trabalho. Ver um projeto com muitos serviços satélites e nenhum SRE tornou defensável a decisão de manter poucos satélites. Ver um diagrama de implantação sem custo mostrou que a nossa tabela de nós ainda era otimista. Ver uma priorização de ISO 25010 com atributos bem escolhidos, mas sem cenário mensurável, ensinou que citar a norma não substitui dizer como se verifica o atributo. A pergunta que passamos a fazer nas bancas — qual nó cai primeiro no pico e o que o sistema faz — nasceu de avaliar os outros.

Peer review não produz um vencedor; produz uma lista de perguntas que cada grupo leva para o próprio projeto. O avaliador que consegue apontar a fragilidade do outro com evidência está mais perto de enxergar a sua. O avaliado que recebe um comentário específico tem algo para corrigir antes da banca. O ganho está nesse ciclo, não na nota.


## 7. Referências

- ISO/IEC 25010:2011 — *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models*.
- BASS, Len; CLEMENTS, Paul; KAZMAN, Rick. *Software Architecture in Practice* (4. ed.) — cenários de qualidade e táticas arquiteturais.
- BROWN, Simon. *The C4 model for visualising software architecture* — níveis de contexto, container, componente e código.
- OMG. *Unified Modeling Language (UML) 2.5* — diagrama de implantação (deployment diagram).
- RICHARDS, Mark; FORD, Neal. *Fundamentals of Software Architecture* (2020) — catálogo de estilos e critérios de trade-off.

## 8. Publicação

Os arquivos foram gerados localmente, sem commit. Para publicar:

```bash
git init
git add .
git commit -m "Projeto final: arquitetura do app de delivery (componentes e implantação)"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```
