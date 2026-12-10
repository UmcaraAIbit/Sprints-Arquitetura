# Reflexão

**Trabalho:** Arquitetura de Software (graduação) — Parte 4 do enunciado
**Integrante:** Jonas Colin
**Data:** 04/12/2026

Este texto reúne a reflexão crítica sobre as decisões tomadas nos três sistemas estudados. Ele não repete o roteiro da apresentação: procura explicar por que o registro da decisão é tão importante quanto o desenho, por que não existe estilo universalmente superior e como traduzir uma escolha técnica para quem decide com orçamento e prazo.

---

## 4.1 Por que o ADR vale tanto quanto o diagrama

Um diagrama de arquitetura responde a uma pergunta específica: o que existe e como as partes se conectam. Ele é útil, comunicável e exigido em qualquer avaliação minimamente séria. Mas o diagrama é mudo a respeito do que mais importa quando o contexto muda. Ele mostra que existe um broker de eventos entre o serviço de pedido e o de estoque; não mostra que o broker foi adotado porque o pagamento precisava ficar fora da consistência eventual, nem que a alternativa síncrona foi descartada por causa do acoplamento temporal entre squads. Essa informação não está no desenho. Está na decisão, e a decisão só sobrevive se for registrada.

O Architecture Decision Record existe para guardar exatamente o que o diagrama não guarda: o porquê e o contra o quê. O porquê é a cadeia de raciocínio que liga um requisito não funcional a uma escolha técnica. O contra o quê é a alternativa que foi considerada e recusada, com o motivo da recusa. Sem esses dois elementos, uma decisão fica indistinguível de um capricho, e um capricho não sobrevive à primeira troca de gestão.

O custo de perder essa memória é concreto e costuma aparecer de três formas. A primeira é a reversão sem contexto: alguém decide trocar o monolito modular por serviços porque leu que monolito não escala, sem saber que a escala não era o gargalo daquele sistema e que a troca destrói a garantia transacional do ledger. A segunda é a decisão refeita: o time passa semanas reavaliando um problema que já havia sido resolvido, porque ninguém encontra o registro do que foi descartado nem das condições em que a escolha valia. A terceira é o onboarding: o novo integrante aprende a arquitetura por observação, absorvendo os costumes do grupo em vez das razões, e passa a reproduzir o desenho sem entender os limites que o justificavam.

Por isso o ADR deve ser tratado como ativo de equipe, e não como burocracia. Um bom registro é curto, tem contexto, decisão, alternativas consideradas e consequências aceitas, e é datado. Ele também declara o que faria a decisão ser revista, o que transforma o documento em instrumento de manutenção e não em peça de arquivo. O que ele não deve ser é ata de reunião, porque ata registra quem falou o quê e não o que ficou decidido; nem documentação de interface, porque contrato de API descreve uso e não justificativa. O ADR é o lugar onde a equipe deixa escrito o que aceitou pagar, e é essa informação que permite a alguém, meses depois, discordar com argumento em vez de discordar com impressão.

---

## 4.2 Não existe bala de prata: o contexto de negócio manda

Todo estilo arquitetural é um pacote de trade-offs, e nenhum deles entrega ganho sem cobrar em outro lugar. Microsserviços resolvem problemas reais de escala organizacional e de deploy independente, mas transferem a complexidade do código para a operação: broker, observabilidade, tracing, versionamento de contrato e consistência eventual passam a ser responsabilidade cotidiana. Um monolito acelera o começo, mantém transações simples e reduz o custo de infraestrutura, mas apodrece sem disciplina, porque nada no modelo impede que as fronteiras internas se dissolvam. O monolito modular tenta o meio do caminho, e cobra rigor de verificação para não virar apenas um monolito com nome novo. Já o cliente-servidor autoritativo protege a integridade do estado ao preço de infraestrutura por sessão e de latência dependente de proximidade física.

A escolha entre esses pacotes não se resolve por qualidade intrínseca, porque não existe qualidade intrínseca. Ela depende de orçamento disponível, do tamanho e da maturidade do time, do tempo de mercado que o negócio tolera e do estágio da empresa. Um time pequeno com prazo curto que adota microsserviços não está sendo moderno; está transferindo para a operação um custo que ele ainda não tem estrutura para pagar. Uma empresa madura que mantém tudo em um monolito sem fronteiras não está sendo conservadora; está acumulando dívida que vai cobrar juros na primeira mudança estrutural. O contexto não é pano de fundo, é a variável que decide.

Isso não significa que qualquer escolha se justifica. Significa que a justificativa precisa ser explícita e verificável, e que ela tem prazo de validade. A decisão tomada para o e-commerce faz sentido enquanto existirem picos sazonais e squads independentes; se o negócio estabilizar e o time encolher, a mesma decisão passa a ser custo sem contrapartida. O mesmo raciocínio vale para o banco: a simplicidade do monolito modular é vantagem enquanto o volume couber em escala vertical e a coordenação do time couber em um deploy único. Arquitetura é, portanto, uma aposta situada, e a competência principal não é escolher o estilo da moda, e sim reconhecer quando a premissa que sustentava a escolha deixou de valer.

A síntese que o grupo adota é deliberadamente simples: o melhor estilo é o que o seu time consegue operar no próximo ano. Não o que rende mais elogio em conferência e não o que seria ideal com um time que a empresa não tem. Operar significa conseguir implantar, monitorar, corrigir e evoluir sem que a arquitetura consuma a capacidade que deveria estar produzindo valor. É um critério modesto, e é justamente por ser modesto que ele sobrevive ao contato com orçamento, prazo e rotatividade.

---

## 4.3 Traduzindo arquitetura em dinheiro e prazo

Quem decide orçamento e prazo raramente quer discutir estilo arquitetural, e isso não é um defeito. Cabe a quem propõe a decisão fazer a tradução, porque o bloqueio quase sempre nasce dela, não da falta de argumento técnico. Dizer que eventos desacoplam serviços não significa nada para quem assina o contrato; dizer que o sistema deixa de manter servidor dimensionado para o pior dia do ano e passa a crescer com a demanda é uma frase que se entende numa reunião de orçamento. A regra prática é converter cada escolha em consequência de custo, receita ou data.

No e-commerce, a tradução é de custo ocioso: eventos e fila absorvem o pico da Black Friday, em vez de manter infraestrutura para o pior dia o ano todo. A frase de bolso é: a gente paga por pico, não por média. No app bancário, a tradução é de prazo e risco: o monolito modular evita gastar meses construindo plataforma de serviços antes da primeira funcionalidade relevante e preserva a garantia transacional que a auditoria exige; erro contábil não se mede em ordem de grandeza de infraestrutura. A frase de bolso é: a gente prefere gastar em correção a gastar em plataforma. No jogo multiplayer, a tradução é de receita: servidor autoritativo impede que o cliente determine o estado, e trapaça em jogo competitivo custa jogador, a métrica do negócio. A frase de bolso é: quem manda no estado é o servidor, porque trapaça custa jogador.

Três cuidados evitam que a tradução vire promessa vazia. O primeiro é nunca apresentar número sem rótulo de estimativa, porque número sem ressalva vira compromisso. O segundo é mostrar o custo total, com operação e pessoas, não só a conta de nuvem, já que a diferença mora no time. O terceiro é declarar o que se ganha e o que se perde na mesma frase, porque trade-off pela metade é desmontado por quem pergunta pelo outro lado. Feito isso, a conversa deixa de ser técnica contra negócio e passa a ser decisão conjunta sobre o risco que a empresa aceita.
