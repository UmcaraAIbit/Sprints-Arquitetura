# Diagramas de arquitetura (C4 Model)

Diagramas de alto nível no padrão C4, em Mermaid — o GitHub renderiza estes blocos diretamente no arquivo. Nenhum diagrama descreve código: são visões de contexto, containers e sequência de comunicação, como o enunciado pede.

O sistema detalhado é o **E-commerce** (níveis 1 e 2). Os outros dois aparecem em nível de containers, para sustentar a comparação da apresentação.

---

## 1. E-commerce — Nível 1: contexto

Quem usa o sistema e de quais sistemas externos ele depende.

```mermaid
flowchart LR
    cliente(["Cliente<br/>[Pessoa]"])
    backoffice(["Atendimento / back-office<br/>[Pessoa]"])
    plat["Plataforma E-commerce<br/>[Sistema em foco]"]
    pag["Gateway de pagamento<br/>[Sistema externo]"]
    erp["ERP / emissão de NF-e<br/>[Sistema externo]"]
    log["Transportadoras<br/>[Sistema externo]"]

    cliente -->|"navega, compra, acompanha pedido"| plat
    backoffice -->|"atende, estorna, ajusta pedido"| plat
    plat -->|"autoriza, captura e estorna"| pag
    plat -->|"fatura e emite nota"| erp
    plat -->|"solicita coleta e rastreia"| log
```

**Leitura:** a plataforma é o sistema em foco; pagamento, fiscal e logística são dependências externas com as quais ela precisa negociar falha, porque nenhuma delas está sob seu controle.

---

## 2. E-commerce — Nível 2: containers

Os oito serviços de domínio, o gateway, o barramento de eventos e a regra de que cada serviço é dono do próprio dado.

```mermaid
flowchart TB
    subgraph canais["Canais"]
        web["Web SPA"]
        app["App mobile"]
    end

    gw["API Gateway<br/>autenticação, limite de taxa, roteamento"]

    subgraph servicos["Serviços de domínio — um banco por serviço"]
        cat["Catálogo<br/>produto, preço base, mídia"]
        busca["Busca<br/>índice derivado (CQRS leve)"]
        car["Carrinho<br/>estado temporário"]
        ped["Pedidos<br/>orquestra a saga de compra"]
        pag["Pagamentos<br/>tokenização, autorização, captura"]
        est["Estoque<br/>reserva com prazo"]
        ident["Identidade<br/>sessão e consentimentos"]
        notif["Notificações<br/>e-mail e push"]
    end

    bus[("Event bus<br/>tópicos versionados + outbox")]

    web --> gw
    app --> gw
    gw --> cat
    gw --> busca
    gw --> car
    gw --> ped
    gw --> pag
    gw --> est
    gw --> ident
    cat -.->|"evento de catálogo"| busca
    ped <--> bus
    pag <--> bus
    est <--> bus
    notif <--> bus
```

**Leitura:** o caminho de compra passa pelo gateway e chega ao serviço de Pedidos, que orquestra a saga com Estoque e Pagamentos. O que não precisa de resposta imediata (notificação, atualização de índice, ranking de busca) viaja pelo barramento. Nenhum serviço lê o banco do outro: a integração é por evento ou por contrato de API.

---

## 3. App Bancário — containers

Um único deploy, um único banco relacional, fronteiras de módulo verificadas e o ledger como fonte da verdade.

```mermaid
flowchart TB
    cliente(["Cliente<br/>[Pessoa]"])
    atend(["Atendimento<br/>[Pessoa]"])

    subgraph mono["Monólito modular — um deploy"]
        contas["Contas"]
        pix["Transferências / Pix"]
        cart["Cartões"]
        cred["Crédito"]
        fraude["Antifraude"]
        notif["Notificações"]
        back["Back-office"]
    end

    db[("PostgreSQL<br/>ACID + ledger append-only")]
    aud[("Trilha de auditoria<br/>append-only")]
    ro[("Réplica de leitura<br/>extrato e relatórios")]

    cliente --> mono
    atend --> mono
    mono -->|"débito e crédito no mesmo commit"| db
    mono -->|"registra autor, origem e horário"| aud
    db --> ro
```

**Leitura:** a transferência é uma transação local, não uma coreografia entre serviços. O "modular" está no contrato interno entre módulos e no teste de arquitetura que falha o build quando um módulo importa o interno de outro — sem isso, o monólito vira emaranhado.

---

## 4. Jogo Multiplayer — containers e fluxo

Tempo real dentro da partida, consistência eventual fora dela.

```mermaid
flowchart LR
    c1["Cliente A<br/>input + predição"]
    c2["Cliente B<br/>input + predição"]

    gw["Gateway de sessão<br/>autentica e mantém conexão"]
    mm["Matchmaking<br/>skill + região"]
    srv["Servidor autoritativo<br/>tick 20–30 Hz<br/>snapshot + delta"]
    meta["Metagame por eventos<br/>perfil, loja, ranking, temporada"]
    voz["Voz P2P<br/>áudio apenas"]

    c1 <-->|"input / estado"| srv
    c2 <-->|"input / estado"| srv
    c1 --> gw
    gw --> mm
    mm -->|"aloca partida"| srv
    srv -->|"evento de resultado"| meta
    c1 -.- voz
    c2 -.- voz
```

**Leitura:** o servidor é a única autoridade sobre dano, posição e resultado; o cliente só envia intenção de input e prevê o próprio movimento. A partida é a unidade de implantação — nasce, serve e morre com a sessão. Fora da partida, ranking, loja e progressão podem atrasar segundos.

---

## 5. Comparação dos três contextos

```mermaid
flowchart LR
    subgraph ecom["E-commerce"]
        e1["pico 10x em 1h<br/>squads independentes"] --> e2["Microsserviços + Eventos"]
    end
    subgraph banco["App Bancário"]
        b1["saldo, ACID, auditoria<br/>regulação"] --> b2["Monolito Modular"]
    end
    subgraph jogo["Jogo Multiplayer"]
        j1["latência < 100 ms<br/>anti-cheat"] --> j2["Cliente-Servidor autoritativo"]
    end
```

**Leitura:** o mesmo método de decisão aplicado a três contextos produz três respostas diferentes — e o valor do trabalho está em explicar por que cada resposta é a certa naquele contexto, não em eleger uma arquitetura universal.

---

## Como visualizar

- **No GitHub:** os blocos acima são renderizados automaticamente.
- **No editor:** instale a extensão Mermaid do VS Code (ou use o preview do Markdown com suporte a Mermaid).
- **Nos slides:** os mesmos diagramas foram desenhados como formas nativas em `slides/apresentacao.pptx` (slides 5, 8, 11 e 14), para poder editar e projetar sem depender de internet.
