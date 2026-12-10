# Roteiro de Apresentação — Arquitetura sob medida: três sistemas, três apostas

**Trabalho:** Arquitetura de Software (graduação)
**Integrante:** Jonas Colin
**Data:** 04/12/2026
**Formato:** apresentação oral para a diretoria (professor + turma), 17 slides, 15 a 20 minutos
**Natureza:** trabalho teórico, sem código; três sistemas fictícios com decisões já tomadas pelo grupo

> Observação de uso: este arquivo é roteiro de fala, não desenho de slide. Cada bloco traz o objetivo, o texto falado, o argumento de impacto e a deixa para o próximo slide. Todos os números são **estimativas ou metas ilustrativas**, não medições.

---

### Slide 1 — Capa: "Arquitetura sob medida: três sistemas, três apostas"

**Objetivo em 1 linha:** situar o trabalho, o time e a pergunta central que será desmontada.

**Fala:** Boa noite. Somos o Jonas Colin e o grupo de Arquitetura de Software, e o título já entrega o incômodo que a gente quer dividir com vocês: arquitetura sob medida. A gente não vai defender que existe um estilo certo. Vamos mostrar três sistemas fictícios, com três decisões diferentes, e o raciocínio por trás de cada uma. A pergunta que guia tudo é simples e, como vocês vão ver, é a pergunta errada: qual é a melhor arquitetura?

**Números/argumento de impacto:** 3 sistemas, 3 estilos, 1 método — nenhuma decisão tomada por gosto pessoal (estimativa de escopo: 17 slides, 18 minutos).

**Transição:** E é justamente por isso que a gente começa atacando a pergunta.

---

### Slide 2 — A tentação da bala de prata

**Objetivo em 1 linha:** mostrar que "qual a melhor arquitetura?" é uma pergunta sem contexto e, portanto, sem resposta.

**Fala:** A gente já ouviu essa pergunta dezenas de vezes, e ela parece inocente. Só que ela esconde uma premissa: a de que arquitetura é receita, e não ajuste. Quando alguém pergunta qual é a melhor, a resposta honesta é depende: depende de quais requisitos você não pode falhar e de quanto custa errar. Microsserviço não é o futuro e monolito não morreu; o que existe são contextos diferentes pedindo respostas diferentes. A bala de prata é uma fantasia confortável, porque tira de nós a responsabilidade de justificar a escolha.

**Números/argumento de impacto:** uma decisão de estilo mal calibrada pode consumir meses de plataforma antes da primeira funcionalidade entregar valor (estimativa ilustrativa).

**Transição:** Se a pergunta certa não é qual é a melhor, precisamos de um método para responder a pergunta certa.

---

### Slide 3 — Método: do RNF à decisão

**Objetivo em 1 linha:** apresentar o funil requisito de qualidade, prioridade, estilo e registro da decisão.

**Fala:** Nosso método tem quatro passos e cabe numa frase: traduzir requisito em qualidade, priorizar, escolher o estilo e registrar a decisão. A ISO/IEC 25010, na versão de 2011, nos dá o vocabulário das características de qualidade: desempenho, confiabilidade, segurança, manutenibilidade e por aí. Ela não escolhe nada por nós, e é importante dizer isso. Do conjunto de características, a gente priorizou no máximo três por sistema, porque quando tudo é crítico, nada é. O quarto passo, o ADR, é o que impede essa conversa de virar opinião.

**Números/argumento de impacto:** 8 características de qualidade na ISO/IEC 25010:2011, no máximo 3 priorizadas por sistema (critério declarado, não número medido).

**Transição:** Com o funil na mão, vamos ao primeiro caso.

---

### Slide 4 — E-commerce: contexto e RNFs críticos

**Objetivo em 1 linha:** descrever o negócio de varejo e isolar os requisitos que decidem a arquitetura.

**Fala:** Primeiro caso: e-commerce. O negócio é vender, e o dia mais importante do ano é a Black Friday. A operação normal tem um volume; naquela janela, a meta ilustrativa é aguentar dez vezes mais tráfego em poucas horas, sem cair. Temos catálogo, carrinho, pedido, estoque, pagamento e entrega, cada um com um squad. Os requisitos que não podem falhar são elasticidade, disponibilidade e deploy independente. Consistência forte importa num lugar só: o pagamento. O resto pode ser eventual, desde que a gente saiba explicar o atraso para o cliente.

**Números/argumento de impacto:** meta ilustrativa de 10x o tráfego normal em uma janela de poucas horas, com disponibilidade preservada.

**Transição:** Com esse conjunto de prioridades, a decisão praticamente se escreve sozinha.

---

### Slide 5 — E-commerce: Microsserviços + Event-Driven

**Objetivo em 1 linha:** explicar a decisão e como ela atende cada requisito crítico.

**Fala:** A decisão foi microsserviços combinados com eventos. Cada squad é dono do seu serviço, do seu banco e do seu deploy. A comunicação síncrona fica onde a resposta é necessária na hora, como consultar preço. O resto anda por eventos: pedido criado, estoque reservado, pagamento aprovado, nota emitida. No checkout, a gente coordena com uma saga, e o pagamento continua com transação local forte, porque é ali que o dinheiro aparece. O evento é o contrato entre times, e contrato a gente versiona.

**Números/argumento de impacto:** meta ilustrativa de reduzir o ciclo de release de semanas para dias, com deploy independente por squad.

**Transição:** Mas nada disso é de graça, e o preço merece um slide inteiro.

---

### Slide 6 — E-commerce: o preço da escolha

**Objetivo em 1 linha:** declarar os trade-offs assumidos e as mitigações correspondentes.

**Fala:** O preço é alto e a gente prefere dizer isso antes que perguntem. Microsserviço troca acoplamento de código por acoplamento operacional. Você ganha deploy independente e paga com observabilidade, tracing, broker, versionamento de evento e um monte de jeito de falhar parcialmente. A consistência eventual é uma escolha declarada, não um acidente. As mitigações são conhecidas: outbox para não perder evento, contrato versionado, tracing distribuído e SLO por serviço. Sem esse investimento, o e-commerce vira um quebra-cabeça de incidentes que ninguém consegue reproduzir.

**Números/argumento de impacto:** consistência eventual restrita a tudo que não é pagamento; pagamento mantém transação local forte (limite declarado, não estimativa).

**Transição:** Do varejo para o outro extremo: um sistema em que errar não é perder uma venda, é perder a confiança.

---

### Slide 7 — App Bancário: contexto e RNFs críticos

**Objetivo em 1 linha:** mostrar por que consistência e auditoria dominam o segundo caso.

**Fala:** Segundo caso: aplicativo bancário. Aqui o negócio não é vender rápido, é não errar. Tem ledger, transferência, Pix, auditoria e um histórico que a gente precisa conseguir reconstruir anos depois. O time é pequeno, o deploy é único e a operação precisa ser previsível. Os requisitos críticos são consistência, segurança e rastreabilidade. Escala horizontal existe, mas não é o gargalo; o gargalo é a confiança. Quando a conta não fecha, não existe escala que salve. E é por isso que esse sistema pede uma resposta diferente do e-commerce.

**Números/argumento de impacto:** um único deploy para todo o sistema; meta ilustrativa de manter o ledger reconstruível por anos, com auditoria completa.

**Transição:** Se o gargalo é confiança, a resposta fica mais conservadora, e isso é intencional.

---

### Slide 8 — App Bancário: Monolito Modular

**Objetivo em 1 linha:** justificar o monolito modular pelo custo de coordenação e pela garantia transacional.

**Fala:** A escolha foi monolito modular. Um processo, um deploy, transações ACID de verdade e um ledger com garantia forte. Modular significa que as fronteiras existem no código e são verificadas: o módulo de contas não lê a tabela do módulo de cartões, ele chama a interface. Isso dá o principal benefício do monolito, que é a simplicidade operacional, sem abrir mão da organização. Auditoria fica fácil porque a transação inteira está num lugar só. É a arquitetura que o time consegue operar hoje, com o orçamento e a maturidade que a gente tem.

**Números/argumento de impacto:** uma transação ACID cobre débito e crédito do ledger; zero salto de rede no caminho crítico (propriedade do estilo, não medição).

**Transição:** Simplicidade operacional também tem preço, e ele se chama disciplina.

---

### Slide 9 — App Bancário: o preço da escolha

**Objetivo em 1 linha:** explicar o risco de degradação do monolito e como contê-lo.

**Fala:** O preço do monolito modular é a disciplina. Sem fronteira verificada, ele apodrece e vira o famoso monolito de lama, onde todo mundo mexe em tudo. Também há um limite de escala vertical, e um deploy único significa que uma mudança ruim atinge o sistema todo. A mitigação é chata e funciona: testes de arquitetura que quebram o build quando alguém fura a fronteira, contratos internos explícitos, revisão de código e a decisão de extrair um módulo só quando a dor for real. Disciplina é o preço da simplicidade.

**Números/argumento de impacto:** escala vertical tem teto físico e financeiro; a extração de um módulo deve ser exceção planejada, não rotina (estimativa de esforço alto).

**Transição:** Do dinheiro que não pode errar para o tempo que não pode atrasar.

---

### Slide 10 — Jogo Multiplayer: contexto e RNFs críticos

**Objetivo em 1 linha:** apresentar o problema de estado compartilhado em tempo real e o risco de trapaça.

**Fala:** Terceiro caso: jogo multiplayer. Aqui o requisito é cruel: o estado tem que ser o mesmo para todo mundo, e rápido. O servidor roda um tick, digamos sessenta vezes por segundo como meta ilustrativa, e os clientes só mostram o que o servidor autoriza. Se o cliente manda a posição, o cliente trapaceia. Temos sessão, matchmaking, replicação de estado e voz. Os requisitos críticos são latência previsível, integridade do estado e resistência a trapaça. Escalar aqui não é servir mais páginas, é caber mais partidas com a mesma responsividade.

**Números/argumento de impacto:** meta ilustrativa de tick a 60 Hz e de latência percebida abaixo do limiar de desconforto, sem valor absoluto fixado.

**Transição:** Quando o estado é o produto, quem manda no estado é o servidor.

---

### Slide 11 — Jogo Multiplayer: Cliente-Servidor autoritativo + Eventos

**Objetivo em 1 linha:** separar autoridade de estado, replicação e eventos assíncronos.

**Fala:** Por isso cliente-servidor autoritativo, com eventos em volta. O servidor é o dono da verdade: ele simula, decide e replica. O cliente prevê para a sensação ficar boa, mas a correção vem do servidor. A replicação usa snapshot mais delta, e o interesse limita o que cada jogador precisa receber. Os eventos ficam para o que é assíncrono: partida criada, jogador entrou, resultado, telemetria. E o P2P aparece num lugar só, que é a voz, onde a latência importa e a autoridade não. Misturar essas duas coisas é o erro clássico.

**Números/argumento de impacto:** voz em P2P reduz custo de servidor de áudio; estado do jogo nunca sai do servidor autoritativo (decisão de escopo).

**Transição:** E o preço, aqui, aparece na fatura de infraestrutura e na complexidade do tempo real.

---

### Slide 12 — Jogo Multiplayer: o preço da escolha

**Objetivo em 1 linha:** quantificar qualitativamente o custo por sessão e as mitigações de banda e latência.

**Fala:** O preço é infraestrutura e complexidade de tempo real. Servidor autoritativo custa por partida, e partida com gente é caro. A latência depende de estar perto do jogador, o que empurra para múltiplas regiões. A replicação precisa ser econômica, senão a banda come o orçamento. E anti-cheat não é funcionalidade, é processo contínuo. Mitigamos com interesse, tick adaptativo, servidores por região e voz fora do servidor. Ainda assim, é o caso mais caro dos três por jogador ativo, e a gente assume isso.

**Números/argumento de impacto:** custo por sessão ativa cresce com o número de partidas simultâneas, não com o número de usuários cadastrados (estimativa ilustrativa).

**Transição:** Três casos, três preços. Hora de colocar os três lado a lado.

---

### Slide 13 — Quadro comparativo

**Objetivo em 1 linha:** comparar as três respostas sem eleger vencedor.

**Fala:** Juntando os três, o quadro fica assim. Mesmo problema de fundo, resposta diferente. No e-commerce, o requisito que manda é elasticidade, e o preço é operação. No banco, é consistência e auditoria, e o preço é escala vertical. No jogo, é latência e integridade, e o preço é infraestrutura por sessão. Reparem que nenhuma linha diz qual é melhor. O que a tabela mostra é o que cada um aceitou pagar. Arquitetura é isso: escolher qual dor você prefere administrar.

| Sistema | Requisito dominante | Estilo | Consistência | Deploy | Custo principal |
|---|---|---|---|---|---|
| E-commerce | Elasticidade e disponibilidade | Microsserviços + eventos | Eventual, exceto pagamento | Independente por squad | Operação e observabilidade |
| App bancário | Consistência e auditoria | Monolito modular | Forte (ACID) | Único | Escala vertical e disciplina |
| Jogo multiplayer | Latência e integridade | Cliente-servidor autoritativo + eventos | Autoritativa no servidor | Por serviço de plataforma e região | Infraestrutura por sessão |

**Números/argumento de impacto:** 3 sistemas, 3 requisitos dominantes distintos, 0 vencedores — o quadro mede custo aceito, não qualidade absoluta.

**Transição:** E para sair do abstrato, a gente mostra como o e-commerce fica desenhado no C4.

---

### Slide 14 — C4 nível 1 e 2 do E-commerce

**Objetivo em 1 linha:** ancorar a decisão em um desenho de contexto e containers.

**Fala:** Este é o C4 do e-commerce, níveis um e dois. No nível um, o cliente compra, o sistema conversa com pagamento e logística, e nada mais importa para quem está de fora. No nível dois, aparecem os containers: gateway, serviços de catálogo, carrinho, pedido, estoque e pagamento, um broker de eventos, um banco por serviço e a camada de observabilidade. O diagrama não decide nada sozinho, ele só mostra a decisão. E o que ele mostra é justamente o preço: muitas setas, muitos pontos de falha, e a necessidade de rastrear uma compra atravessando tudo.

**Números/argumento de impacto:** cerca de 6 serviços de domínio e 1 broker no nível 2; cada seta a mais é um ponto de falha e uma linha de observabilidade a manter (estimativa de desenho).

**Transição:** E se esse desenho tivesse que encarar dez vezes o tamanho, da noite para o dia?

---

### Slide 15 — Bônus: "e se este sistema crescer 10x em 1 mês?"

**Objetivo em 1 linha:** testar a robustez das decisões sob crescimento abrupto.

**Fala:** Pergunta bônus, e é a que a gente mais gosta: e se o sistema crescer dez vezes em um mês? No e-commerce, a resposta é quase operacional: escala horizontal, autoscaling e mais partições. No banco, crescer dez vezes em volume não vira dez vezes em deploys; vira réplica de leitura, particionamento do ledger e talvez extrair um módulo. No jogo, vira região e shard. O ponto é: crescimento testa capacidade, não estilo. Mas chega um ponto em que testa o estilo também, e aí a decisão volta para a mesa.

**Números/argumento de impacto:** cenário hipotético de 10x em 30 dias: e-commerce absorve por elastividade; banco exige réplica e partição; jogo exige nova região (estimativa de capacidade, não projeção).

**Transição:** E é exatamente por isso que a decisão precisa ficar registrada, com data e contexto.

---

### Slide 16 — Reflexão: por que o ADR importa

**Objetivo em 1 linha:** defender o registro da decisão como ativo de equipe e ferramenta de negociação.

**Fala:** Fechando a parte conceitual: por que o ADR importa. O diagrama mostra o que a gente construiu; o ADR guarda por que, e contra o quê. Sem ele, daqui a um ano alguém olha o broker e pergunta por que isso existe, e a resposta se perdeu. Aí a decisão é refeita do zero, ou revertida sem contexto. O ADR é memória da equipe, não burocracia. E ele também é a nossa ferramenta para conversar com quem só vê custo e prazo, porque obriga a gente a escrever o trade-off em português.

**Números/argumento de impacto:** sem registro, a reversão de uma decisão custa o mesmo que a decisão original, mais o retrabalho de redescobri-la (estimativa de ordem de grandeza).

**Transição:** Com isso, a gente fecha a resposta que abriu a apresentação.

---

### Slide 17 — Fechamento + perguntas

**Objetivo em 1 linha:** consolidar a tese e abrir para a banca.

**Fala:** Então a nossa resposta para a pergunta do começo é: não existe melhor arquitetura, existe arquitetura que o seu time consegue operar no próximo ano, com o orçamento que existe e o risco que o negócio aceita. Três sistemas, três apostas, e em todas elas a gente sabe o que está pagando. Obrigado pela atenção. A gente deixa a tabela e os ADRs para consulta e fica à disposição para as perguntas, inclusive as que discordarem da gente.

**Números/argumento de impacto:** 18 minutos de fala para sustentar uma única tese: contexto antes de estilo (meta de tempo, não resultado medido).

**Transição:** Encerramento — abrir para perguntas.

---

## Gestão de tempo e riscos da apresentação

**Distribuição de tempo (meta ilustrativa, total 18min30s):**

| Bloco | Slides | Tempo |
|---|---|---|
| Abertura e tese | 1 a 3 | 3min00s |
| Caso E-commerce | 4 a 6 | 3min30s |
| Caso App Bancário | 7 a 9 | 2min45s |
| Caso Jogo Multiplayer | 10 a 12 | 3min00s |
| Síntese e C4 | 13 e 14 | 3min00s |
| Bônus e reflexão | 15 e 16 | 2min45s |
| Fechamento | 17 | 0min30s |
| **Total** | **17 slides** | **18min30s** |

**Plano de corte se atrasar (em ordem de acionamento):**

1. **Corte principal:** fundir os slides 4, 7 e 10 em um único slide de contexto comparado, falando os três cenários em aproximadamente 1min30s no total. Economia estimada: 2min00s. O conteúdo não desaparece; ele passa a caber em uma frase por sistema.
2. **Corte secundário:** reduzir o slide 14 (C4) à leitura do nível 1 e citar o nível 2 em uma frase, remetendo ao material de apoio. Economia estimada: 45s.
3. **Corte terciário:** transformar o slide 15 em pergunta retórica respondida em 30s. Economia estimada: 45s.
4. **Nunca cortar:** slides 2, 3, 13, 16 e 17. São a tese, o método, a comparação, a reflexão e o fechamento; sem eles a apresentação perde o argumento, não apenas o detalhe.

**Riscos e respostas prontas:**

| Risco | Sinal | Resposta |
|---|---|---|
| Estourar o tempo na parte conceitual | slide 3 passando de 1min30s | pular direto ao caso 1 e compensar nos cortes 1 e 2 |
| Pergunta sobre custo antes do slide 13 | mão levantada no meio | responder em uma frase e prometer o número no quadro comparativo |
| Banca discordar de uma decisão | "eu faria diferente" | concordar com a premissa, mostrar o requisito que sustentou a escolha e o ADR correspondente |
| Falha de projeção | tela apagada | a fala não depende do slide; seguir o roteiro e usar a tabela comparativa de memória |
| Pergunta sobre código ou implementação | "como vocês implementariam" | reforçar que o trabalho é teórico e responder no nível de decisão e consequência |

**Regra de ouro do apresentador:** se estiver atrasado, corte contexto, nunca corte trade-off. O que a banca avalia é o raciocínio da escolha, e o raciocínio mora no preço aceito, não na descrição do cenário.

---

## Perguntas prováveis da banca

**1. Por que não microsserviços no banco?**
Porque o requisito dominante do banco não é escala, é consistência. Um ledger precisa que débito e crédito aconteçam na mesma transação, e microsserviços empurrariam essa garantia para sagas e compensações, que são mais difíceis de auditar. O time é pequeno e o deploy é único, então o principal benefício de microsserviços, que é autonomia de deploy por squad, não teria quem usar. O custo operacional apareceria inteiro e o ganho seria hipotético. Além disso, a escala horizontal do banco não é o gargalo no contexto descrito; o gargalo é a confiança na conta. Por isso o monolito modular entrega ACID e rastreabilidade com menos peças móveis.

**2. Por que não monolito no e-commerce?**
Porque o e-commerce tem squads distintos operando catálogo, pedido, estoque e pagamento ao mesmo tempo, e um monolito faria todo mundo depender do mesmo deploy. Em picos de Black Friday, a elasticidade é requisito e não conveniência, e escalar um monólito inteiro para absorver pico de catálogo é caro e lento. A consistência forte só é necessária no pagamento, então o resto pode ser eventual sem prejuízo para o negócio. O monolito modular seria viável no começo, mas a decisão foi tomada com o cenário de pico e de múltiplos squads já declarado. O que a gente aceita pagar é complexidade operacional em troca de autonomia e elasticidade.

**3. P2P não seria mais barato no jogo?**
Seria mais barato em infraestrutura e mais caro em integridade. Em P2P, cada cliente é dono de parte do estado, e quem controla o estado pode alterar posição, vida ou inventário; não existe árbitro para dizer o que é verdade. Isso encarece o anti-cheat a ponto de não haver solução barata, e trapaça em jogo competitivo derruba retenção. O custo por sessão do servidor autoritativo é real, mas é previsível e escalável por região. Por isso a gente usou P2P só na voz, onde a autoridade não importa e a latência importa muito. É a mesma tecnologia aplicada ao problema certo, não uma escolha ideológica.

**4. Consistência eventual no e-commerce não gera pedido pago sem estoque?**
Gera risco, e por isso o fluxo foi desenhado para não deixar isso acontecer silenciosamente. A reserva de estoque acontece antes da captura do pagamento, e o pagamento só é capturado quando a reserva é confirmada; se a reserva falhar, o pedido é cancelado e o cliente é avisado. O que é eventual é a propagação de informações secundárias, como atualização de catálogo, nota fiscal e comunicação, não a ordem entre reservar e cobrar. O outbox garante que o evento de reserva não se perca entre a transação local e o broker. E existe compensação explícita para o caso de a captura falhar depois da reserva, com liberação do estoque. Ou seja, a consistência eventual foi restringida ao que não é dinheiro.

**5. Vocês não estão só repetindo o que o professor falou?**
A gente usa o vocabulário da disciplina porque ele é o denominador comum da turma, mas a contribuição está nas decisões e nos trade-offs, que não vêm prontos. O enunciado não diz qual estilo usar em cada sistema; ele pede justificativa, e é aí que a gente trabalhou. Cada caso tem um requisito dominante diferente, e a gente mostra o que foi recusado e por quê. Também assumimos os custos de cada escolha, inclusive os que enfraquecem a nossa posição. Repetir o conceito é o começo; o que a gente tenta fazer é aplicá-lo a contextos que puxam para lados opostos.

**6. Quanto custa essa arquitetura?**
Não temos orçamento real, então trabalhamos com estimativas ilustrativas de ordem de grandeza, e não com valores fechados. O e-commerce tem custo operacional recorrente: broker, observabilidade, tracing e tempo de time dedicado a plataforma. O banco tem custo baixo de infraestrutura e alto de disciplina, porque o monolito modular exige testes de arquitetura e revisão constante. O jogo tem o custo mais previsível por sessão, mas cresce com partidas simultâneas e com a necessidade de servidores por região. A comparação honesta é custo total, incluindo operação e pessoas, não só a conta de nuvem. E o custo de errar a escolha costuma ser maior que a diferença entre as alternativas.

**7. Monolito modular não é só um monolito com nome novo?**
A diferença está na fronteira ser verificada, e não apenas combinada. Em um monolito comum, qualquer módulo pode importar qualquer coisa e ler qualquer tabela, e em poucos meses o desenho original desapareceu. No monolito modular, as fronteiras são explícitas no código e há testes que quebram o build quando alguém as viola, então a organização é sustentada por mecanismo, não por boa vontade. O deploy continua único e as transações continuam ACID, que é justamente o que o banco precisa. O nome novo só seria marketing se não houvesse consequência técnica; aqui há, e ela é verificável. A prova é que a extração futura de um módulo fica possível sem reescrever o sistema.

**8. Eventos não são acoplamento disfarçado?**
São acoplamento, mas de outro tipo, e a diferença é importante. Com chamada síncrona, o serviço A depende de B estar no ar e responder rápido; com evento, A publica e segue, e B consome quando puder. Isso reduz o acoplamento temporal e aumenta a resiliência a picos, que é o que o e-commerce precisa. O risco real é o acoplamento de contrato: se o produtor muda o formato do evento sem versionar, todos os consumidores quebram. Por isso o contrato é versionado e tratado como interface pública, e o consumo precisa ser idempotente, porque entrega repetida é normal. Ou seja, troca-se acoplamento temporal por disciplina de contrato.

**9. O que muda se o time do banco dobrar de tamanho e o volume crescer muito?**
Se o time dobrar, o monolito modular começa a cobrar coordenação, porque o deploy continua único e as pessoas passam a disputar o mesmo pipeline. Nesse cenário, a gente reavaliaria extrair um módulo com fronteira já definida, como cartões ou investimentos, e não o ledger, que precisa da garantia transacional. Se o volume crescer muito, a resposta inicial é réplica de leitura e particionamento do ledger, que preservam o modelo. A decisão de virar serviços só se justificaria se a dor de coordenação superasse o custo operacional, e isso precisa ser medido, não intuído. É exatamente por isso que o ADR fica registrado com data: para saber quando a premissa deixou de valer.

**10. Qual decisão vocês consideram mais frágil e o que faria vocês mudarem de ideia?**
A mais frágil é o e-commerce, porque ela depende de o time sustentar a disciplina operacional de microsserviços, e isso custa caro em pessoas e ferramentas. Se o volume real fosse menor que o esperado e o time não tivesse maturidade de observabilidade, o monolito modular entregaria o mesmo valor com menos risco. No banco, a mudança de cenário seria um crescimento de volume muito acima do previsto somado a múltiplos squads com deploys independentes. No jogo, seria um modelo de partidas pequenas e casuais em que o custo por sessão inviabilizasse servidor autoritativo. Em todos os casos, o gatilho de revisão é a premissa do ADR deixar de valer, não a moda tecnológica.
