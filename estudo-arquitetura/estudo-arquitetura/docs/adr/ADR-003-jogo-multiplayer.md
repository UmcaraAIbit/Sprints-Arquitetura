# ADR-003 — Jogo Multiplayer: Cliente-Servidor Autoritativo + Orientado a Eventos

**Status:** Aceito · **Data:** 2026-12-04 · **Autor:** Jonas Colin · **Sistemas:** Jogo Multiplayer

## Contexto de negócio

O Jogo Multiplayer é um jogo de ação em arena, 4 contra 4, com partidas de 8 a 15 minutos, matchmaking por habilidade, ranking competitivo por temporada, loja de cosméticos e progressão de perfil. A receita vem da venda de cosméticos e do engajamento recorrente das temporadas; nenhuma das duas existe sem partidas que as pessoas queiram jogar de novo.

A retenção depende de o jogo "sentir" certo. O jogador julga a qualidade pelo intervalo entre apertar um botão e ver a reação na tela e pelo quanto o mundo parece sólido e justo: se o tiro acerta onde a mira estava, se o adversário não teleporta, se a morte foi legítima. Um jogo de arena com 60 quadros por segundo no cliente e resposta pior que a de um concorrente perde o jogador na primeira sessão, antes de qualquer discussão sobre preço de cosmético.

Anti-cheat é requisito de produto, não item de infraestrutura. A economia do jogo é cosmética, e o ranking é a moeda social da comunidade. Um cliente que decide o resultado da partida transforma o ranking em ficção e destrói a confiança que sustenta a loja e as temporadas. A posição do grupo é que a autoridade sobre o estado do jogo não é negociável por desempenho.

O negócio tem um padrão de carga agudo e previsível: o lançamento de temporada concentra a audiência em poucas horas, e o pico passa. Fora dos picos, manter frota dedicada parada custa caro; no pico, fila de matchmaking e partidas ruins custam mais caro ainda. A audiência é geograficamente distribuída, com jogadores em várias regiões e latências de rede muito diferentes, e a experiência é sensível a essa distância.

Por fim, a maior parte do produto não é a partida. Perfil, loja, ranking, histórico, temporadas e progressão são sistemas de leitura e escrita administrativa, com requisitos de consistência e disponibilidade diferentes dos da simulação. A decisão de arquitetura precisa separar esses dois mundos em vez de tratá-los como um só.

## Requisitos não funcionais críticos priorizados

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

## Atributo decisivo

Eficiência de Desempenho, na forma de latência, vence a disputa. Em um jogo de ação, a sensação de resposta é o produto: não há funcionalidade que compense um tiro que sai tarde. Toda decisão estrutural seguinte é avaliada por quanto ela adiciona ao caminho entre o input e o quadro renderizado.

O atributo que cede é a consistência forte do estado da partida. Se o cliente precisa prever o movimento antes de o servidor confirmar, ele opera temporariamente com uma cópia divergente da verdade. Aceitamos essa divergência porque ela é de curta duração, mensurável e corrigível: o servidor continua sendo a fonte da verdade, e o cliente reconcilia a cada snapshot. O que não aceitamos é transformar essa divergência em regra, como faria um modelo em que o cliente informa sua posição final e o servidor apenas acredita. Consistência perceptual, não consistência transacional, é o alvo dentro da partida.

Segurança e autoridade não são negociáveis porque o custo do ataque recai sobre a economia inteira. Uma posição validada pelo cliente permite teleporte, aimbot e duplicação de itens; o ranking perde sentido, a temporada perde credibilidade e a loja perde a base que a justifica. Preferimos perder alguns milissegundos de fidelidade a admitir um cliente com voto sobre o resultado. Essa é a razão pela qual o modelo P2P puro sai da mesa principal, e não por preferência estética.

## Decisão

Adotamos servidor autoritativo com simulação em tick. O servidor de partida roda a simulação em 20–30 Hz (meta ilustrativa), aplica os inputs recebidos na ordem correta e publica o estado resultante. O cliente renderiza a 60 quadros por segundo ou mais, mas o faz interpolando snapshots passados e prevendo localmente o próprio movimento; quando a confirmação do servidor chega divergente, o cliente reconcilia. O tráfego é reduzido com snapshot completo na entrada da partida e deltas a partir daí, com confirmação de recebimento e reenvio seletivo do que se perdeu.

Cada partida é uma unidade de implantação isolada em servidor dedicado regional, criado sob demanda pelo orquestrador e descartado ao final. Um gateway de sessão autentica, mantém a conexão persistente e encaminha o jogador ao servidor da partida. O matchmaking consome fila por região e por faixa de habilidade, e devolve ao jogador um servidor já provisionado; a alocação é elástica, guiada pela demanda de partidas simultâneas, e não por servidores fixos por região. Um problema em uma partida não derruba outra: o raio de explosão é a própria partida.

P2P fica restrito a voz. Ele resolve bem o áudio entre oito jogadores e não carrega estado de jogo; qualquer uso além disso devolve ao cliente a autoridade que a decisão anterior recusou.

Os sistemas fora da partida — perfil, loja, ranking, temporadas, histórico — ficam desacoplados por eventos. A partida publica um evento de resultado; o serviço de ranking, o de progressão e o de histórico consomem esse evento de forma assíncrona, idempotente e eventualmente consistente. A loja é transacional e não participa da simulação. Isso permite que a partida escale e falhe sem arrastar a loja, e que a loja mude sem tocar no servidor de jogo.

### A fronteira: tempo real dentro da partida, eventual fora dela

Dentro da partida, coerência forte e ordem total: um servidor, um tick, uma verdade. Fora dela, o tempo real não importa: um ranking que atualiza alguns segundos depois da partida é aceitável, e um pedido de compra repetido deve ser idempotente, não rápido. A fronteira é explícita para evitar duas armadilhas: simular a partida em serviços distribuídos, o que introduz latência e ordenação parcial onde não há espaço para elas, e tratar ranking e loja como parte do servidor de jogo, o que acopla o pico da temporada à disponibilidade da economia.

## Alternativas consideradas e descartadas

| Alternativa | O que ganharia | Por que perdeu | Em que cenário voltaria |
| --- | --- | --- | --- |
| P2P puro com lockstep/determinístico | custo de servidor quase nulo e latência direta entre jogadores | cada cliente é autoridade sobre sua parte; cheat é indetectável e a divergência de simulação é cara de reconciliar em 4v4 | jogo cooperativo de dois jogadores, ou partidas em turnos, sem ranking competitivo |
| Cliente-servidor com estado no cliente (não autoritativo) | netcode simples e barato, com pouca banda de subida | entrega o resultado ao cliente; qualquer modificação vira vantagem competitiva e corrompe o ranking | protótipo fechado, demonstração interna ou modo solo |
| Microsserviços para a simulação da partida | escala independente por função e times separados | a simulação é uma unidade coerente de estado com laço de tempo curto; distribuir adiciona saltos de rede e ordenação parcial no caminho crítico | nunca para a partida; faz sentido para os sistemas fora dela |
| Monolito único para tudo | operação simples no início e uma única transação | acopla o pico da temporada à loja e ao ranking, e força escalar tudo para atender a partida | versão inicial com uma região e audiência pequena, antes do primeiro pico |

## Consequências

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

## Rastreabilidade RNF → mecanismo

| RNF P1 | Como a arquitetura atende |
| --- | --- |
| Latência de input→render < 100 ms | servidor regional próximo, tick de 20–30 Hz, predição local e interpolação no cliente; gateway evita saltos extras |
| Tick rate de 20–30 Hz | laço de simulação fixo no servidor dedicado, desacoplado do quadro do cliente |
| Sincronização de estado | snapshot completo na entrada e deltas depois, com confirmação e reconciliação de predição |
| Tolerância a perda e jitter | confirmação de pacotes, reenvio seletivo e buffer de interpolação dimensionado pela variação medida |
| Autoridade contra cheat | servidor aplica dano, colisão, itens e resultado; cliente só envia intenção de input |
| Escalabilidade por partida | uma partida por processo isolado, provisionada sob demanda pelo orquestrador |

## Simulação de crise: crescer 10x em um mês

Um aumento de 10x em jogadores simultâneos em trinta dias é o cenário de lançamento de temporada somado a um evento externo. O que aguenta: o modelo elástico por partida, porque capacidade nova é criada por partida e não por servidor fixo; o matchmaking particionado por região e faixa de habilidade, que escala em paralelo; e o isolamento dos sistemas fora da partida, que absorvem volume de loja e ranking sem tocar na simulação.

O que quebra primeiro é a capacidade regional: uma região com poucas máquinas passa a ter fila, e jogadores aceitam latência pior para jogar. Depois, o custo, que cresce quase linearmente com partidas simultâneas e não com receita. Em seguida, a fila de matchmaking perde qualidade, porque parear rápido demais amplia a diferença de habilidade. Por fim, o cold start de servidores vira gargalo: provisionar e inicializar uma partida leva tempo, e o pico chega antes da frota.

Plano de 30 dias: dias 1–5, medir latência e fila por região e fixar metas de admissão; dias 6–12, provisionamento antecipado por calendário de temporada e imagem de servidor menor para reduzir cold start; dias 13–20, matchmaking com fila elástica e faixas de habilidade ajustáveis por região; dias 21–30, teste de carga em região única e plano de degradação aceita, com fila e prioridade para partidas em andamento.

Conta de custo, como estimativa grosseira e não como orçamento: se uma partida consome cerca de 2 vCPU e o preço é da ordem de US$ 0,05 por vCPU-hora, 2.000 partidas simultâneas custam por volta de US$ 200 por hora; 10x isso, 20.000 partidas, fica na casa de US$ 2.000 por hora, ou algo como US$ 1,4 milhão em um mês contínuo. O número serve para mostrar a ordem de grandeza e a necessidade de desligar capacidade ociosa, não para prever a fatura.

## Gatilhos de revisão

- Latência de input→render no p95 acima de 120 ms em uma região por duas semanas seguidas: reavaliar presença regional e caminho até o servidor.
- Custo por sessão acima da faixa aceita por dois ciclos de temporada: revisar tamanho de partida, tick rate e política de desligamento.
- Taxa de reconciliação de predição acima do limite definido por build: revisar modelo de predição e orçamento de banda.
- Demanda por modo cooperativo de dois jogadores ou por partidas em turnos: reabrir a alternativa P2P, que hoje está descartada apenas para o competitivo 4v4.
