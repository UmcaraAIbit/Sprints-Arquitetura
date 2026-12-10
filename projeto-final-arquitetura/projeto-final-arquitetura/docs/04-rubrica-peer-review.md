# Rubrica de Peer Review — Projeto Final de Arquitetura

Esta rubrica serve para que cada grupo avalie o projeto de outro grupo, não as pessoas que o fizeram. O avaliador lê o repositório e assiste à apresentação antes de preencher; a nota sai do que está documentado e do que foi defendido, não do que o avaliador imagina que o grupo quis dizer. O grupo avaliado recebe o feedback escrito, e não apenas a nota.

Comentário é obrigatório em qualquer nota abaixo de 3 ou acima de 4. Como cada critério vai de 1 a 4, a regra vale para os níveis 1 e 2 e para o nível 4, o teto da escala; somente o nível 3 dispensa justificativa. O comentário precisa citar a evidência que sustenta a nota — arquivo, seção, diagrama ou momento da apresentação —, porque nota sem evidência é opinião.

### 1. Critérios e pesos

Os pesos refletem o que o trabalho considera central: primeiro o projeto precisa caber no cenário; depois precisa mostrar escolhas defensáveis e operáveis. A nota final é a soma ponderada dos seis critérios.

| Critério | Peso | O que se observa | Evidência esperada no repositório |
|---|---|---|---|
| Aderência ao cenário e às restrições | 20% | Se as decisões respondem aos números e limites dados: 8 cidades, 6.000 restaurantes, 150 mil pedidos por dia, pico de 3x entre 19h e 21h, cerca de 900 entregadores simultâneos, teto de R$ 180 mil por mês, 14 engenheiros em 2 squads sem SRE, 9 meses para 2 cidades, SOAP fiscal a 5 req/s, retenção de posição por 90 dias e clientes em 3G. | README com a lista de restrições e a decisão que cada uma força; tabela de custo que fecha no teto; diagramas que mostram 3 AZs, banco Multi-AZ, CDN e caminho até o ERP fiscal; seção sobre retenção e acesso a dados de localização. |
| Priorização de atributos de qualidade (ISO 25010) | 15% | Se há poucos atributos priorizados, com razão de negócio, cenário mensurável e renúncia declarada. Priorizar tudo é não priorizar nada. | README com tabela de atributos: por que importa, qual métrica verifica, qual decisão ele muda e o que o projeto aceitou perder. |
| Diagrama de componentes: responsabilidades e comunicação | 20% | Se cada componente tem responsabilidade delimitada e se as conexões dizem direção, protocolo e tipo (síncrono ou por evento). Verifica se o monolito modular, o gateway, o BFF, o barramento e os satélites de Rastreio, Notificações e Integração Fiscal têm fronteiras defensáveis. | Diagrama de componentes com legenda e descrição textual; lista de interfaces e contratos; explicação do que é síncrono, do que é assíncrono e do que é transação local. |
| Diagrama de implantação: nós, rede, dados e custo | 20% | Se o software está colocado em nós concretos, com região, AZs, sub-redes, artefatos, armazenamento e caminhos de rede. Verifica se o custo por nó existe e soma dentro de R$ 180 mil/mês no pico. | Diagrama UML de implantação; tabela de nós com função, classe estimada e custo estimado; desenho da VPN ou do link privado com o ERP fiscal; posição de PostgreSQL Multi-AZ com réplica, Redis, S3 com CDN e observabilidade. |
| Coerência entre decisão e requisito (trade-offs explícitos) | 15% | Se cada decisão relevante tem requisito de origem, alternativa descartada e consequência, inclusive a negativa. Verifica se o projeto explica o que ganhou e o que perdeu, em vez de apresentar a escolha como óbvia. | Tabela de decisões ou registro de decisão arquitetural com contexto, opção escolhida, opções rejeitadas, consequência e requisito associado; textos que conectam restrição a desenho. |
| Clareza da apresentação e do pitch | 10% | Se a apresentação de 10 a 15 minutos conta uma história compreensível: problema, restrições, decisões, evidências e limites. Verifica se os diagramas são explicados, se os números batem com o repositório e se as respostas usam evidência. | Slides em `slides/`; roteiro ou ordem de fala; diagramas legíveis projetados; consistência entre o que o slide afirma e o que o README e os diagramas mostram. |

### 2. Escala e descritores

Cada critério recebe um nível inteiro de 1 a 4. Use o descritor mais próximo do que existe no repositório, não do que o grupo prometeu; na dúvida entre dois níveis, escolha o menor e registre no comentário o que faltou para subir.

**Aderência ao cenário e às restrições**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | O texto e os diagramas descrevem um delivery genérico. Nenhuma decisão cita o teto de R$ 180 mil, os 14 engenheiros sem SRE, os 5 req/s do SOAP, a retenção de 90 dias ou o pico de 3x. A solução caberia em qualquer empresa. |
| 2 — Em desenvolvimento | As restrições aparecem numa lista, mas não voltam nas decisões. O orçamento é tratado como meta, sem composição por nó; o pico não altera o dimensionamento; a integração fiscal é citada sem tratar o limite de requisições. |
| 3 — Adequado | Cada restrição relevante aparece ligada a pelo menos uma decisão. Há tabela de custo que soma até o teto; 3 AZs, Multi-AZ e VPN fiscal têm justificativa; a retenção de 90 dias e o registro de acesso estão endereçados; o time de 14 é compatível com o número de serviços. |
| 4 — Exemplar | Além do nível 3, o projeto nomeia a restrição mais apertada e mostra o que quebra se ela for violada. Aponta o efeito do pico de 3x no custo, o comportamento quando uma AZ cai e o que acontece quando o SOAP satura em 5 req/s; nenhuma decisão exige capacidade que o time ou o orçamento não têm. |

**Priorização de atributos de qualidade (ISO 25010)**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | Lista atributos sem hierarquia e sem justificativa; todos parecem igualmente importantes. Não há métrica, cenário de qualidade nem renúncia declarada. |
| 2 — Em desenvolvimento | Escolhe atributos e dá pesos, mas a justificativa repete o enunciado. As metas não têm cenário mensurável; os trade-offs aparecem como frases soltas, sem dizer o que foi sacrificado. |
| 3 — Adequado | Prioriza um conjunto pequeno de atributos com razão ligada ao negócio, como checkout no pico, precisão de ETA e custo por pedido. Cada atributo tem cenário e métrica verificável; o projeto declara o que perdeu ao priorizar, por exemplo consistência forte em troca de disponibilidade. |
| 4 — Exemplar | Além do nível 3, a priorização muda decisões visíveis: o atributo no topo explica uma escolha de componente e uma linha do custo. O projeto mostra onde a meta é difícil de cumprir, como saberia que errou e por que não perseguiu atributos de segunda ordem. |

**Diagrama de componentes: responsabilidades e comunicação**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | Há caixas sem responsabilidade clara e setas sem direção ou protocolo. Não se distingue o que é monolito modular, o que é serviço satélite e o que é infraestrutura. |
| 2 — Em desenvolvimento | Separa os serviços previstos, mas as fronteiras são vagas: dois componentes fazem a mesma coisa, ou um satélite concentra responsabilidades demais. Comunicação síncrona e assíncrona não estão diferenciadas. |
| 3 — Adequado | Cada componente tem responsabilidade descrita em uma frase, e as setas indicam direção, protocolo e tipo. Monolito modular, gateway, BFF, barramento e os três satélites aparecem com fronteiras defensáveis; o diagrama cobre os fluxos de pedido, rastreio, notificação e nota fiscal. |
| 4 — Exemplar | Além do nível 3, o diagrama mostra o que acontece quando um componente falha ou atrasa: o fluxo alternativo está desenhado, a fila ou o retry tem lugar, e o acoplamento evitado é explícito. Um leitor consegue apontar o dono de cada componente e o contrato entre eles. |

**Diagrama de implantação: nós, rede, dados e custo**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | A imagem de nuvem é genérica, sem nós, zonas ou rede. Não se sabe onde ficam banco, cache, fila e CDN, nem como o tráfego chega; custo não aparece. |
| 2 — Em desenvolvimento | Tem nós e alguns links, mas sem especificar região, AZ, sub-rede ou protocolo. O banco aparece como uma caixa única; réplica, VPN fiscal e CDN não estão posicionadas. O custo aparece como número solto, sem relação com os nós. |
| 3 — Adequado | O diagrama UML de implantação tem nós e artefatos, uma região e três AZs, banco Multi-AZ com réplica, Redis, S3 com CDN, gateway e BFF, satélites, observabilidade e o caminho privado até o ERP fiscal. Há tabela de custo por nó que fecha dentro de R$ 180 mil/mês no pico. |
| 4 — Exemplar | Além do nível 3, o diagrama identifica pontos únicos de falha e o que acontece com cada um; separa o que escala do que guarda estado; mostra o caminho do dado de localização e a retenção de 90 dias; e a estimativa distingue parcela fixa de variável no pico de 3x. |

**Coerência entre decisão e requisito (trade-offs explícitos)**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | As decisões aparecem sem requisito de origem e sem alternativa descartada. O texto afirma que a escolha é boa, mas não diz para qual problema. |
| 2 — Em desenvolvimento | Algumas decisões citam o requisito, outras não. As alternativas são mencionadas de passagem, sem critério de comparação; as consequências negativas são omitidas. |
| 3 — Adequado | Cada decisão relevante tem requisito, alternativa considerada e consequência, inclusive a ruim. O vínculo é rastreável por identificador ou tabela; o leitor entende por que a opção descartada custaria mais ou violaria uma restrição. |
| 4 — Exemplar | Além do nível 3, o projeto registra decisões que dependem de contexto, como prazo, time e contrato fiscal, e mostra o que faria diferente com outro orçamento ou outra equipe. As consequências negativas têm dono e sinal de alerta; não há decisão órfã nem requisito sem resposta arquitetural. |

**Clareza da apresentação e do pitch**

| Nível | Descritor |
|---|---|
| 1 — Insuficiente | A apresentação passa dos 15 minutos ou fica bem abaixo de 10, lê os slides e não explica os diagramas. As perguntas ficam sem resposta ou são respondidas com "está no documento". |
| 2 — Em desenvolvimento | Cobre o conteúdo, mas sem narrativa: começa por tecnologia, gasta tempo em detalhe e deixa custo e trade-offs para o fim. Os diagramas são mostrados de longe, sem leitura guiada. |
| 3 — Adequado | Dentro de 10 a 15 minutos, conta a história problema, restrições, decisões, evidências e limites. Cada diagrama é explicado uma vez, com vocabulário comum; os números batem com o repositório e as perguntas são respondidas com evidência. |
| 4 — Exemplar | Além do nível 3, a apresentação escolhe o que não mostrar e justifica a escolha; antecipa a objeção mais provável, como custo, time ou integração fiscal, e responde com o diagrama. Fecha com o que o grupo faria depois e com o que ainda não sabe. |

### 3. Pontuação e faixas

Cada critério recebe um nível inteiro de 1 a 4. A soma ponderada é:

`S = 0,20·a + 0,15·b + 0,20·c + 0,20·d + 0,15·e + 0,10·f`

A nota final vai de 0 a 10 e usa a conversão `nota = (S − 1) × 10 ÷ 3`, arredondada para uma casa decimal. Um projeto com nível 3 em todos os critérios tem S = 3,0 e nota 6,7; um projeto com nível 4 em todos tem S = 4,0 e nota 10,0.

| Nota final | Leitura | O que o grupo avaliado deve fazer com o resultado |
|---|---|---|
| 9,0 a 10,0 | Exemplar | Usar o feedback como referência para a banca; revisar apenas o que o próprio grupo apontou como limite. |
| 7,5 a 8,9 | Adequado com distinção | Corrigir as lacunas de evidência antes da entrega final; não refazer a arquitetura. |
| 6,0 a 7,4 | Adequado com lacunas | Revisar os critérios com nota 2 ou 3, começando pelo de maior peso; uma lacuna de custo ou de implantação custa mais que uma de slide. |
| 4,0 a 5,9 | Em desenvolvimento | Reabrir as decisões, não só o texto: falta rastreabilidade entre requisito, decisão e diagrama. |
| 0 a 3,9 | Insuficiente | Procurar o professor antes da banca; o problema é de aderência ao cenário, não de acabamento. |

**Empate e divergência.** Se a rubrica for usada para ordenar grupos, o desempate segue a ordem dos critérios mais ligados à operação: maior nota em coerência entre decisão e requisito, depois em diagrama de implantação, depois em aderência ao cenário. Persistindo o empate, os grupos ficam na mesma faixa e o professor registra o empate; não se inventa uma casa decimal para separar. Se dois avaliadores derem notas que diferem em 1,0 ponto ou mais na nota final, eles se reúnem, releem a evidência citada e reescrevem a nota antes de publicar; se a divergência continuar, o professor decide com base no comentário, não na média silenciosa.

### 4. Roteiro de feedback

Responda às seis perguntas por escrito, no máximo três linhas cada, citando arquivo, seção ou slide. O roteiro é o mesmo para todos os grupos, o que permite comparar respostas e evitar que o feedback vire um resumo da apresentação.

**O que funcionou**

1. Qual decisão deste projeto você copiaria para o seu e por quê? Cite a evidência que a sustenta.
2. Qual número ou diagrama fez você confiar no projeto, e o que ele provou que os outros não provavam?

**O que eu faria diferente**

3. Qual restrição do cenário o projeto trata como detalhe e deveria tratar como requisito de primeira ordem?
4. Que parte do diagrama de implantação você refaria primeiro, e o que mudaria em nós, rede ou custo?

**Uma pergunta que eu faria na banca**

5. Onde está, no diagrama, o ponto que cai primeiro no pico das 19h às 21h, e como o sistema responde?
6. Como o projeto prova que a soma dos nós cabe nos R$ 180 mil por mês quando o volume triplica?

### 5. Versão para Google Forms

As perguntas abaixo estão prontas para colar, na ordem. Cada critério tem uma nota e um comentário; os três campos finais reproduzem o roteiro da seção 4.

| Nº | Título da pergunta | Tipo de campo | Opções ou instrução |
|---|---|---|---|
| 1 | Seu nome | Resposta curta | Obrigatória. |
| 2 | Grupo avaliado | Resposta curta | Obrigatória. |
| 3 | Confirmação de leitura | Caixas de seleção | "Li o README, os dois diagramas e assisti à apresentação." Obrigatória, uma opção. |
| 4 | Critério 1 — Aderência ao cenário e às restrições | Escala linear de 1 a 4 | Rótulo inicial "1 — Insuficiente"; rótulo final "4 — Exemplar". Descrição com os descritores 2 e 3 da seção 2. |
| 5 | Comentário do critério 1 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar arquivo, seção ou slide. |
| 6 | Critério 2 — Priorização de atributos ISO 25010 | Escala linear de 1 a 4 | Mesmos rótulos; descrição com os descritores do critério 2. |
| 7 | Comentário do critério 2 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar a tabela de atributos. |
| 8 | Critério 3 — Diagrama de componentes | Escala linear de 1 a 4 | Mesmos rótulos; descrição com os descritores do critério 3. |
| 9 | Comentário do critério 3 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar componente e conexão. |
| 10 | Critério 4 — Diagrama de implantação | Escala linear de 1 a 4 | Mesmos rótulos; descrição com os descritores do critério 4. |
| 11 | Comentário do critério 4 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar nó, AZ ou linha de custo. |
| 12 | Critério 5 — Coerência entre decisão e requisito | Escala linear de 1 a 4 | Mesmos rótulos; descrição com os descritores do critério 5. |
| 13 | Comentário do critério 5 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar requisito, alternativa e consequência. |
| 14 | Critério 6 — Clareza da apresentação | Escala linear de 1 a 4 | Mesmos rótulos; descrição com os descritores do critério 6. |
| 15 | Comentário do critério 6 | Parágrafo | Obrigatório se a nota for 1, 2 ou 4; citar slide ou momento da fala. |
| 16 | O que funcionou | Parágrafo | Máximo de três linhas; citar evidência. Obrigatório. |
| 17 | O que eu faria diferente | Parágrafo | Máximo de três linhas; apontar restrição ou parte do diagrama. Obrigatório. |
| 18 | Uma pergunta que eu faria na banca | Parágrafo | Máximo de três linhas; pergunta que o grupo conseguiria responder com o repositório. Obrigatório. |

**Configuração do formulário.** O Google Forms não aplica obrigatoriedade condicional por nota: deixe os comentários por critério como opcionais e escreva a regra na descrição de cada um. Ative "coletar endereço de e-mail" apenas se o professor precisar identificar o avaliador; caso contrário, peça o nome no campo 1. Não use grade única para os seis critérios: a escala linear por critério preserva o descritor e evita que o avaliador compare colunas antes de ler o projeto.

### 6. Anti-padrões de avaliação

| Armadilha | Como aparece | Correção prática |
|---|---|---|
| Elogio vazio | "Muito bom", "gostei da organização", "arquitetura limpa" sem apontar arquivo, decisão ou consequência. | Reescrever o comentário com a evidência que sustenta a nota e com o que faltou para subir de nível. |
| Comparação com o próprio grupo | "O nosso ficou melhor", "nós teríamos feito diferente" como critério de nota, e não como hipótese. | Avaliar o projeto pelos descritores da rubrica; se a comparação ajudar, transformá-la em pergunta para a banca. |
| Nota sem evidência | Nível 2 ou 4 lançado sem comentário, ou comentário que repete o descritor sem citar onde o problema está. | Aplicar a regra do comentário obrigatório e exigir referência a arquivo, seção, diagrama ou minuto da apresentação. |
| Gosto pessoal como critério | Penalizar uma escolha porque o avaliador prefere outro banco, outra linguagem ou outro estilo de diagrama. | Julgar a escolha contra o cenário: custo, time, prazo e requisito. Preferência técnica sem consequência no cenário não muda a nota. |
| Ignorar a restrição de orçamento | Dar nota alta a uma arquitetura que não fecha os R$ 180 mil por mês, ou não olhar a tabela de custo. | Tratar o critério de implantação como eliminatório: sem custo por nó, a nota máxima do critério é 2. |
