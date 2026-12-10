# Parte 1 — Análise do cenário, requisitos e atributos de qualidade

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

Nenhum dos dez é P3: todos vêm do enunciado como meta ou restrição.

### 4. Atributos de qualidade priorizados (ISO 25010)

1. **Confiabilidade.** O dinheiro entra pelo checkout e pela nota. 99,9% no pico, sem SRE e com dependências lentas, exige desenho para falha parcial: o pedido aceito sobrevive à AZ caída, ao timeout do ERP e ao estorno.
2. **Eficiência de desempenho.** Concentra as metas visíveis — 3 s, 3G, posição a cada 5 s — e o custo, que é eficiência de recursos; decide se o pico de 3x cabe no orçamento.
3. **Segurança.** PAN tokenizado, posição como dado pessoal e acesso registrado: o custo do erro é jurídico e irreversível.
4. **Usabilidade.** Em 3G, usabilidade é clareza de promessa: faixa honesta converte mais que mapa bonito.
5. **Manutenibilidade.** Quatorze pessoas mantêm tudo e ainda abrem 6 cidades; modularidade e contratos versionados seguram o custo de mudança.

**Fora do top 5.** Compatibilidade saiu: a interoperabilidade já está resolvida por contrato — a ACL absorve o SOAP, o barramento padroniza eventos — e virou requisito interno de confiabilidade. Portabilidade saiu: região única, sem multi-nuvem, lock-in aceito. Adequação funcional é pré-requisito de escopo, não qualidade a ranquear.

**Critério de desempate.** Em empate, vence o atributo que reduz risco de receita ou sanção com menor custo; persistindo, decide probabilidade do dano vezes custo de mitigar (custo × risco).

### 5. Cenários de qualidade

| Estímulo | Fonte | Artefato | Ambiente | Resposta | Medida de resposta |
|---|---|---|---|---|---|
| 3x a média entre 19h e 21h, com 900 entregadores e 5,2 pedidos/s (estimativa ilustrativa) | Clientes e restaurantes | BFF, Pedidos, Pagamentos | Pico, 3 AZs saudáveis | Admissão controlada, catálogo em cache, fila fiscal absorve o excedente | p95 abaixo de 3 s e checkout em 99,9% |
| Queda de uma AZ no jantar | Infraestrutura | PostgreSQL Multi-AZ e réplica, barramento | Pico | Failover, consumidores reprocessam, pedido pago permanece | Nenhum pedido pago sem registro; retomada em 5 min (estimativa ilustrativa) |
| ERP em manutenção noturna por 2 h | ERP legado | ACL fiscal e fila | Fora do pico, com notas pendentes | Chamadas enfileiradas com recuo, emissão retomada sem duplicar | 100% das notas em até 30 s após o retorno, zero duplicidade |
| Entregador 4 min sem sinal | App do entregador | Rastreio em tempo real | Operação normal | Última posição com carimbo, operação alertada, ETA em faixa | Carimbo dentro de 10 s com sinal; pedido não é cancelado |
| Emissor nega o cartão no pico | Provedor de pagamento | Pagamentos e checkout | Pico | Resposta rápida, pedido não criado, oferta de Pix, carrinho preservado | p95 abaixo de 3 s, zero cobrança duplicada, recuperação parcial por Pix |
| Vitrine em 3G, 400 kbps e 300 ms (estimativa ilustrativa) | Rede móvel | BFF e CDN | Rede lenta, cache aquecido | Primeira dobra antes do restante, imagens comprimidas | Vitrine interativa em até 3 s |

### 6. Conflitos entre atributos e como resolvemos

| Conflito | Tensão | Como resolvemos | Onde a solução cede |
|---|---|---|---|
| Rastreio em tempo real versus custo | 180 posições por segundo (estimativa ilustrativa) para gravar e reler | Lote no app, escrita agrupada, retenção por janela | O histórico fino de trajeto não fica consultável além da janela curta |
| Consistência do pedido versus disponibilidade | Pagamento, cardápio e aceite na mesma transação derrubam o checkout | Aceite durável antes da resposta, etapas seguintes por saga idempotente | A consistência deixa de ser imediata: o status fecha segundos depois |
| Notificação instantânea versus custo de push | Notificar toda transição de 150 mil pedidos por dia multiplica chamadas | Push só em transições percebidas, com eventos agrupados | Nem toda mudança de estado vira notificação |
| Auditoria fiscal versus prazo de 30 s | Trilha completa custa tempo no caminho crítico | Emissão assíncrona com fila, retentativa e auditoria fora do fluxo | A nota sai depois da confirmação; o pedido nunca espera o ERP |
| Segurança versus atrito no checkout | Verificação extra em todo pedido protege, mas derruba a conversão | Tokenização e verificação só quando o provedor sinaliza risco | Abre mão de segurança uniforme: risco residual precificado |

### 7. Rastreabilidade cenário → RNF → atributo → componente

| Cenário | RNF | Atributo ISO/IEC 25010:2011 | Componente ou decisão da Parte 2 |
|---|---|---|---|
| Pico de 3x no jantar | RNF-01, RNF-02, RNF-07 | Eficiência de desempenho, Confiabilidade | BFF móvel, Pedidos, cache de catálogo |
| Queda de uma AZ | RNF-02, RNF-06 | Confiabilidade | PostgreSQL Multi-AZ, réplica, barramento |
| ERP fiscal fora do ar | RNF-06 | Confiabilidade | ACL fiscal e fila de emissão |
| Entregador sem sinal | RNF-03, RNF-04 | Eficiência de desempenho, Adequação funcional | Rastreio em tempo real e contrato logístico |
| Pagamento negado | RNF-01, RNF-08 | Segurança, Eficiência de desempenho | Pagamentos, tokenização e fluxo de Pix |
| Cliente em 3G | RNF-10, RNF-01 | Eficiência de desempenho, Usabilidade | BFF móvel, CDN e orçamento de latência |

A Parte 2 herda esta tabela como lista de verificação de metas e decisões.
