Os README dos Sprints 03 e 04 estão nas pastas respectivas

Sprint-01
📌 1. Introdução
Este projeto tem como objetivo desenvolver um diagrama de componentes UML para representar a arquitetura de um sistema conhecido, utilizando como exemplo o iFood, uma plataforma de delivery de alimentos.

A proposta é identificar os principais componentes do sistema, suas responsabilidades e como eles se comunicam durante a realização de um pedido.

O projeto foi desenvolvido com foco na modelagem visual da arquitetura, sem implementação de código.

🎯 2. Definição do Escopo
O sistema escolhido foi o iFood, e o escopo definido para este projeto é o fluxo de realização de um pedido de comida.

O fluxo contempla desde a escolha dos produtos pelo cliente até a confirmação do pagamento e o acompanhamento da entrega.

Principais funcionalidades contempladas:
Visualização de restaurantes e cardápios.
Seleção de produtos.
Realização de pedidos.
Processamento de pagamentos.
Comunicação com o restaurante.
Acompanhamento da entrega.
🧩 3. Identificação dos Componentes
Os principais componentes identificados no sistema são:


Componente////Responsabilidade
App Cliente////Permitir que o usuário visualize restaurantes, escolha produtos e realize pedidos.
API Gateway////Receber as requisições do aplicativo e direcioná-las aos serviços responsáveis.
Serviço de Restaurantes////Disponibilizar informações dos restaurantes e seus cardápios.
Serviço de Pedidos////Registrar, organizar e acompanhar os pedidos realizados.
Serviço de Pagamentos////Processar e validar os pagamentos dos pedidos.
Serviço de Entregas////Gerenciar a entrega e disponibilizar informações de acompanhamento.
Banco de Dados////Armazenar informações de clientes, restaurantes, pedidos e pagamentos.
Load Balancer////Distribuir as requisições entre diferentes instâncias do API Gateway.
Cache (Redis)////Armazenar temporariamente informações frequentemente consultadas, reduzindo o tempo de resposta.

📐 4. Diagrama de Componentes UML
O diagrama de componentes UML representa visualmente a estrutura do sistema iFood e a comunicação entre seus principais componentes.
O diagrama apresenta os componentes, suas conexões e as interfaces utilizadas para a comunicação entre os serviços.
Comunicação entre os componentes
O App Cliente envia requisições ao Load Balancer.
O Load Balancer distribui as requisições entre as instâncias do API Gateway.
O API Gateway direciona as solicitações aos serviços correspondentes.
O Serviço de Restaurantes consulta as informações dos restaurantes e cardápios.
O Serviço de Pedidos registra e gerencia os pedidos.
O Serviço de Pagamentos realiza o processamento das transações.
O Serviço de Entregas gerencia o acompanhamento da entrega.
O Banco de Dados armazena as informações necessárias para o funcionamento do sistema.
O Cache (Redis) mantém informações frequentemente acessadas para melhorar o desempenho.

⚙️ 5. Infraestrutura e Escalabilidade
Para melhorar o desempenho e a disponibilidade do sistema, foram adicionados dois componentes de infraestrutura:
Load Balancer
O Load Balancer distribui as requisições recebidas entre diferentes instâncias do API Gateway, evitando que apenas uma instância fique sobrecarregada.
Essa estratégia contribui para melhorar a disponibilidade e a capacidade de atendimento do sistema.
Cache (Redis)
O Redis é utilizado como mecanismo de armazenamento temporário de dados frequentemente consultados, como informações de restaurantes e cardápios.
Isso reduz a necessidade de consultas constantes ao banco de dados, melhorando o tempo de resposta da aplicação.

🔄 6. Fluxo de Funcionamento
Imagine que um cliente deseja realizar um pedido pelo iFood.
O usuário abre o aplicativo e escolhe um restaurante.
O App Cliente envia uma requisição ao Load Balancer.
O Load Balancer encaminha a requisição para uma instância do API Gateway.
O API Gateway direciona a solicitação ao Serviço de Restaurantes, que disponibiliza o cardápio.
O cliente seleciona os produtos e confirma o pedido.
O Serviço de Pedidos recebe a solicitação e registra o pedido.
O Serviço de Pagamentos processa a transação e retorna o resultado.
Após a confirmação do pagamento, o pedido segue para o restaurante.
O Serviço de Entregas gerencia o acompanhamento da entrega.
As informações necessárias ficam armazenadas no Banco de Dados e podem ser consultadas pelo aplicativo.
Dessa forma, cada componente desempenha uma função específica, permitindo que o sistema funcione de maneira organizada e integrada.

⚠️ 7. Ponto Único de Falha (Single Point of Failure)
Um possível ponto único de falha identificado na arquitetura é o Banco de Dados principal.

Caso ele fique indisponível, os serviços que dependem de suas informações podem apresentar falhas, comprometendo a realização e o acompanhamento dos pedidos.

Solução proposta
Uma possível solução seria implementar a replicação do banco de dados, mantendo uma cópia secundária sincronizada com o banco principal.

Assim, em caso de falha no banco principal, uma réplica poderá assumir as operações, aumentando a disponibilidade e a confiabilidade do sistema.

💡 8. Reflexão: A importância da arquitetura de sistemas
Desenhar a arquitetura de um sistema antes de começar a programar é importante porque permite visualizar como as partes do sistema funcionarão em conjunto. A arquitetura funciona como a planta de uma casa: antes de construir, é necessário planejar os espaços, as estruturas e as conexões para evitar problemas durante a execução. Da mesma forma, o diagrama de componentes ajuda a identificar responsabilidades, organizar os serviços, prever possíveis falhas e evitar retrabalho.

Além disso, o diagrama facilita a comunicação entre a equipe técnica e os stakeholders, como gerentes e investidores, pois apresenta de forma visual e simplificada como o sistema está organizado e como suas partes se relacionam. Dessa maneira, todos conseguem compreender melhor a proposta do projeto, alinhar expectativas e tomar decisões com mais segurança.

🛠️ 9. Ferramentas Utilizadas
AsthaUML



Sprint-02

📌 1. Introdução
Este projeto tem como objetivo analisar três sistemas fictícios e identificar quais estilos arquiteturais são mais adequados para cada um deles, considerando suas necessidades, características e requisitos não funcionais.

Os sistemas analisados são:

E-commerce (loja virtual).
Aplicativo bancário.
Jogo multiplayer.
A proposta é compreender que cada sistema possui necessidades diferentes e, por isso, exige decisões arquiteturais específicas.

O projeto é totalmente teórico, baseado em análise, modelagem e documentação, sem implementação de código.

🎯 2. Análise dos Sistemas
🛒 2.1 E-commerce
Contexto:

O sistema de e-commerce permite que usuários realizem compras pela internet, pesquisem produtos, adicionem itens ao carrinho, efetuem pagamentos e acompanhem seus pedidos.

É um sistema que precisa suportar muitos acessos simultâneos, principalmente em períodos promocionais, como a Black Friday.

Requisitos não funcionais críticos:

Escalabilidade: suportar grandes quantidades de usuários acessando a plataforma simultaneamente.
Disponibilidade: permanecer funcionando mesmo diante de falhas em determinados serviços.
Tolerância a falhas: evitar que problemas em uma funcionalidade comprometam todo o sistema.
Desempenho: oferecer respostas rápidas durante a navegação e as compras.
Consistência eventual: permitir que determinadas informações, como estoque e catálogo, sejam atualizadas entre os serviços sem exigir sincronização imediata em todos os casos.
🏦 2.2 Aplicativo Bancário
Contexto:

O aplicativo bancário permite que clientes consultem saldos, realizem transferências, paguem contas, visualizem extratos e gerenciem suas contas financeiras.

Por trabalhar com informações financeiras e operações sensíveis, precisa garantir segurança, confiabilidade e integridade dos dados.

Requisitos não funcionais críticos:

Segurança: proteger os dados pessoais e financeiros dos clientes.
Consistência forte: garantir que operações financeiras sejam realizadas corretamente, evitando inconsistências.
Integridade dos dados: impedir alterações indevidas nas informações financeiras.
Auditoria: registrar operações realizadas para permitir rastreamento e fiscalização.
Disponibilidade: manter os serviços essenciais acessíveis aos usuários.
Confiabilidade: evitar perdas, duplicidades ou erros em transações financeiras.
🎮 2.3 Jogo Multiplayer
Contexto:

O jogo multiplayer permite que vários jogadores participem de uma mesma partida simultaneamente, interagindo em tempo real dentro de um ambiente virtual.

O sistema precisa sincronizar as ações dos jogadores, atualizar o estado da partida e transmitir informações rapidamente para todos os participantes.

Requisitos não funcionais críticos:

Baixa latência: reduzir o tempo entre a ação do jogador e sua visualização pelos demais participantes.
Tempo real: processar e transmitir atualizações constantemente.
Sincronização: manter os jogadores com uma visão coerente do estado da partida.
Escalabilidade: permitir que várias partidas e jogadores sejam atendidos simultaneamente.
Disponibilidade: evitar interrupções durante as partidas.
Desempenho: processar movimentações e interações sem comprometer a experiência dos jogadores.
🧠 3. Escolha dos Estilos Arquiteturais
Após analisar as características de cada sistema, foram escolhidos estilos arquiteturais diferentes, considerando os requisitos técnicos e os objetivos de negócio.

🛒 3.1 E-commerce – Arquitetura de Microsserviços
Estilo escolhido: Microsserviços.

Justificativa técnica:

A arquitetura de microsserviços permite dividir o sistema em serviços independentes, cada um responsável por uma funcionalidade específica, como catálogo de produtos, carrinho, pedidos, pagamentos e estoque.

Essa separação permite que cada serviço seja desenvolvido, atualizado e escalado independentemente dos demais.

Em períodos de grande acesso, como a Black Friday, é possível aumentar a capacidade apenas dos serviços que apresentam maior demanda, sem precisar ampliar toda a aplicação.

Além disso, falhas em um serviço podem ser isoladas, reduzindo o impacto sobre outras funcionalidades.

Justificativa de negócio:

Do ponto de vista empresarial, essa arquitetura permite que diferentes equipes trabalhem simultaneamente em funcionalidades específicas, acelerando o desenvolvimento e a entrega de melhorias.

Também facilita a expansão da plataforma, permitindo adicionar novos serviços conforme o crescimento do negócio.

Vantagens:

Escalabilidade independente.
Facilidade de manutenção por serviço.
Desenvolvimento independente entre equipes.
Maior flexibilidade para atualizações.
Isolamento de falhas.
Desvantagens:

Maior complexidade de gerenciamento.
Necessidade de comunicação entre serviços.
Maior custo de infraestrutura.
Exige monitoramento e planejamento de segurança mais elaborados.
🏦 3.2 Aplicativo Bancário – Monolito Modular
Estilo escolhido: Monolito Modular.

Justificativa técnica:

O Monolito Modular organiza o sistema em módulos bem definidos dentro de uma única aplicação, mantendo responsabilidades separadas, mas com uma estrutura centralizada.

Para um aplicativo bancário, essa abordagem facilita o controle das operações financeiras e das transações que precisam manter consistência forte.

Os módulos podem ser separados por responsabilidades, como autenticação, contas, transferências, pagamentos e auditoria.

Essa organização permite manter a integridade dos dados e facilita o controle das operações que exigem transações confiáveis.

Justificativa de negócio:

Do ponto de vista empresarial, o Monolito Modular pode reduzir a complexidade operacional e os custos iniciais quando comparado a uma arquitetura distribuída de microsserviços.

Também facilita o controle do sistema, especialmente quando a equipe precisa manter regras financeiras rigorosas e processos de auditoria.

Vantagens:

Estrutura centralizada.
Menor complexidade operacional.
Facilidade de gerenciamento de transações.
Melhor organização por módulos.
Menor custo inicial de infraestrutura.
Desvantagens:

Escalabilidade menos independente entre módulos.
Alterações podem exigir a publicação de uma nova versão da aplicação.
Uma falha grave na aplicação pode afetar diferentes funcionalidades.
Exige boa organização para evitar o acoplamento entre módulos.
🎮 3.3 Jogo Multiplayer – Arquitetura Cliente-Servidor
Estilo escolhido: Cliente-Servidor.

Justificativa técnica:

A arquitetura Cliente-Servidor permite que os jogadores utilizem seus dispositivos como clientes, enquanto um servidor central controla as informações e o estado da partida.

O servidor recebe as ações dos jogadores, processa os eventos e distribui as atualizações para os demais participantes.

Essa abordagem facilita a sincronização das partidas e permite que o servidor mantenha a autoridade sobre informações importantes do jogo, reduzindo possibilidades de manipulação indevida do estado da partida pelos clientes.

Para melhorar o desempenho, podem ser utilizados servidores dedicados para diferentes partidas ou regiões geográficas.

Justificativa de negócio:

Do ponto de vista empresarial, essa arquitetura facilita o gerenciamento das partidas, a aplicação de regras do jogo e a implementação de mecanismos de segurança.

Também permite organizar os jogadores em diferentes servidores, conforme a demanda, contribuindo para uma experiência mais estável.

Vantagens:

Controle centralizado das partidas.
Melhor sincronização entre jogadores.
Maior controle sobre as regras do jogo.
Facilidade para gerenciar partidas simultâneas.
Possibilidade de distribuir servidores por região.
Desvantagens:

Dependência dos servidores.
Custos de infraestrutura e manutenção.
Necessidade de otimização da comunicação em tempo real.
Problemas de conexão podem prejudicar a experiência dos jogadores.
📊 4. Comparação das Arquiteturas Escolhidas

Sistema	Estilo arquitetural////Principal objetivo
E-commerce////Microsserviços////Escalabilidade e flexibilidade
Aplicativo Bancário////Monolito Modular////Segurança e consistência
Jogo Multiplayer////Cliente-Servidor////Sincronização e baixa latência
Cada estilo foi escolhido considerando as necessidades específicas do sistema, demonstrando que não existe uma única arquitetura ideal para todos os projetos.

🏗️ 5. Bônus – Diagrama de Alto Nível do Jogo Multiplayer
Para complementar o estudo, propomos um diagrama de blocos representando a comunicação entre os componentes do jogo multiplayer.

Componentes sugeridos:

Cliente do Jogador: interface utilizada para participar das partidas.
Servidor de Autenticação: responsável por verificar a identidade dos jogadores.
Servidor de Partidas: responsável por gerenciar as partidas e processar as ações dos jogadores.
Sistema de Comunicação em Tempo Real: responsável pela troca de informações entre clientes e servidor.
Banco de Dados: responsável por armazenar informações dos jogadores, partidas e progresso.
Fluxo de comunicação:

O jogador abre o jogo e realiza o login.
O Cliente envia as informações para o Servidor de Autenticação.
Após a autenticação, o jogador solicita entrada em uma partida.
O Servidor de Partidas recebe a solicitação.
Os jogadores enviam suas ações ao servidor.
O servidor processa as ações e atualiza o estado da partida.
As atualizações são transmitidas aos clientes conectados.
As informações relevantes da partida são armazenadas no Banco de Dados.
Arquivo do diagrama:

diagrama-jogo-multiplayer.png

💭 6. Reflexão – Por que não existe uma bala de prata?
Não existe uma arquitetura perfeita para todos os sistemas porque cada projeto possui necessidades, objetivos e limitações diferentes. Cada estilo arquitetural apresenta vantagens e desvantagens, conhecidas como trade-offs, que precisam ser avaliadas antes da escolha.

Por exemplo, os microsserviços oferecem grande escalabilidade e permitem que diferentes partes do sistema funcionem de maneira independente, mas aumentam a complexidade de desenvolvimento, comunicação, monitoramento e manutenção. Já o Monolito é mais simples de desenvolver e administrar inicialmente, porém pode apresentar dificuldades de escalabilidade e manutenção quando cresce sem uma boa organização.

A escolha da arquitetura também depende diretamente do contexto de negócio. O orçamento disponível influencia a infraestrutura que pode ser utilizada, o tamanho e a experiência da equipe determinam a capacidade de manter arquiteturas mais complexas, e o tempo de mercado pode exigir soluções mais simples e rápidas de implementar.

Portanto, a melhor arquitetura não é necessariamente a mais moderna ou popular, mas aquela que atende às necessidades reais do projeto, considerando seus requisitos técnicos, recursos disponíveis e objetivos futuros.
