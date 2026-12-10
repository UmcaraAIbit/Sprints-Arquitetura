# Cenário fornecido — PratoJá (app de delivery)

> **Natureza do documento:** esta é a descrição textual do sistema entregue pelo professor na abertura do projeto final. Ela é a fonte primária da análise: tudo o que vem depois (requisitos, atributos, componentes e implantação) precisa ser rastreável a uma restrição ou necessidade escrita aqui. Escopo: projeto final da disciplina, entrega 100% conceitual.

## 1. O produto

O **PratoJá** é um aplicativo de delivery de refeições. O cliente escolhe um restaurante, monta o pedido, paga dentro do app e acompanha a entrega no mapa em tempo real. O restaurante recebe o pedido em um portal próprio, aceita ou recusa, e informa quando o pedido sai. O entregador (próprio ou de frota parceira) recebe a corrida em um app separado e atualiza o status até a entrega.

Depois da entrega, o cliente avalia o pedido e acumula pontos em um programa de fidelidade. Promoções e cupons são o principal instrumento comercial da empresa.

## 2. Números do negócio (dados do enunciado)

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

## 3. Restrições do projeto (dadas, não negociáveis)

1. **Orçamento de nuvem limitado.** O teto de infraestrutura é da ordem de **R$ 180 mil por mês**, incluindo banco, filas, CDN, observabilidade e tráfego de saída. Toda escolha de arquitetura precisa caber nesse teto no pico.
2. **Equipe pequena.** **14 engenheiros**, organizados em 2 squads (Produto/Pedido e Plataforma/Logística). Não existe time de SRE dedicado: quem opera é quem desenvolve.
3. **Prazo de mercado.** Lançamento em **2 cidades em 9 meses**; as outras 6 entram depois, sem redesenho.
4. **Integração com ERP fiscal legado.** O único fornecedor de emissão de nota fiscal expõe uma API SOAP antiga, com limite de 5 requisições por segundo, sem sandbox e com janela de manutenção noturna. Não há alternativa de fornecedor no contrato.
5. **LGPD.** Dados de localização do entregador são dado pessoal: finalidade declarada, retenção de **90 dias** e acesso registrado.
6. **Rede do usuário.** Boa parte dos clientes usa **3G** em região periférica; o app precisa abrir a vitrine em até 3 s nesse cenário.
7. **Pagamento.** Cartão tokenizado no provedor (a empresa não armazena PAN) e Pix. Estorno e reembolso são obrigatórios.
8. **Sem frota própria de otimização.** O roteamento usa um parceiro logístico; o PratoJá não constrói otimizador de rotas.

## 4. O que o negócio considera sucesso

- **Pedido confirmado é receita.** Um pedido que falha no checkout no pico custa a venda, o cupom e a reputação no app.
- **ETA errado é a maior fonte de reclamação.** O cliente tolera esperar; não tolera ser enganado sobre o tempo.
- **Reembolso e cancelamento são caros.** Pedido pago e não entregue gera estorno, cupom de desculpa e atendimento humano.
- **Custo por pedido precisa cair com escala**, não subir: margem unitária apertada.
- **Dado de localização é passivo jurídico**, não ativo: guardar o mínimo, pelo tempo mínimo.

## 5. Escopo explicitamente fora

- Marketplace de lojas e produtos não alimentícios.
- Frota própria de veículos e otimização de rotas.
- Antifraude sofisticado de cartão (usa o do provedor).
- Recomendação personalizada por machine learning (fase 2).

## 6. Métricas de referência citadas pelo enunciado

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
