# Operação Zero

**Sobrevivência cooperativa no Roblox, para celular e PC.**

O mundo apagou de uma vez. Você acorda num abrigo, aprende a se virar e descobre, papel por papel, que o apagão não foi acidente.

`Em desenvolvimento` · `versão 0.3.0` · `Roblox Studio + Luau` · `13+` · `PT-BR`

🔗 **Página de apresentação:** https://jjjret.github.io/operacao-zero-apresentacao/

---

## Sumário

1. [Sobre o jogo](#sobre-o-jogo)
2. [Como se joga](#como-se-joga)
3. [Estado do projeto](#estado-do-projeto)
4. [Equipe](#equipe)
5. [Este repositório](#este-repositório)
6. [Arquitetura em resumo](#arquitetura-em-resumo)
7. [Como trabalhamos](#como-trabalhamos)
8. [Primeiros passos para quem entra](#primeiros-passos-para-quem-entra)

---

## Sobre o jogo

Chamaram de **O Colapso**: a energia caiu, as cidades esvaziaram e cada um seguiu como pôde. O jogador acorda no **Refúgio Inicial** sem lembrar como chegou. Lá, Elias, um ex-bombeiro, ensina o básico: água, fogo, ferramentas e um lugar seguro para dormir.

A história não aparece em cutscenes longas. Ela vem em **falas curtas** dos sobreviventes e em **documentos espalhados pelo mapa**: diários, cartas e transmissões de rádio. O tom é de tensão e curiosidade, sem violência explícita.

> *"Você não precisa salvar o mundo. Precisa aprender a sobreviver nele. E talvez, junto com seus amigos, construir algo melhor."*

| | |
|---|---|
| **Gênero** | Sobrevivência, exploração, construção e cooperação |
| **Plataformas** | Celular e PC |
| **Público** | 13+ |
| **Idioma** | Português do Brasil (inglês depois, D-016) |
| **Monetização** | Cosméticos + VIP, sem venda de recursos e sem itens aleatórios pagos (D-017 a D-019) |

**Personagens do Refúgio:**

| Personagem | Papel |
|---|---|
| **Elias** | O mentor. Ex-bombeiro que entrega as missões da história. |
| **Marta** | A comerciante. Compra o que você junta e vende o que falta. |
| **Raul** | O explorador. Oferece contratos que se renovam a cada duas horas. |

---

## Como se joga

```text
Sobreviver  →  Fabricar  →  Construir  →  Explorar
```

| Etapa | O que o jogador faz |
|---|---|
| **Sobreviver** | Cuida da fome, da sede e da energia. Revista casas, carros e acampamentos atrás de saque. |
| **Fabricar** | Transforma madeira, pedra e tecido em corda, machadinha, picareta, tochas, curativos e lança. |
| **Construir** | Finca uma bandeira, ganha um lote e ergue paredes, baú, cama e porta que só o dono abre. A base fica salva. |
| **Explorar** | Enfrenta noites perigosas, lobos e infectados, e revela o mapa aos poucos. *(Fase 5)* |

**Regiões:**

| Região | Descrição |
|---|---|
| **Refúgio Inicial** | Zona segura, onde tudo começa. |
| **Floresta** | Madeira, caça e lobos. |
| **Cidade Abandonada** | Mercado, farmácia e oficina. |
| **Zona Industrial** | Onde as perguntas levam. |

Os jogadores exploram juntos, mas cada um tem o seu progresso, as suas missões e a sua base.

---

## Estado do projeto

| Fase | O que entra | Situação |
|---|---|---|
| **1. Fundação** | Estrutura do projeto, mapa inicial, interface básica e sistema de dados | ✅ Concluída |
| **2. Sobrevivência** | Fome, sede, energia, saúde e inventário | ✅ Concluída |
| **3. Gameplay** | Coleta, fabricação, saque e as missões M01 a M10 | ✅ Concluída |
| **4. Construção** | Bandeira e lote, 11 peças, baús, cama, porta, base salva, níveis 1–2 e a missão M11 | 🔶 Programação aprovada, falta o visual |
| **5. Mundo** | NPCs e diálogos, dia e noite, combate, morte com sacola, três regiões, mapa e o capítulo 1 da história | 🔶 Regiões construídas, sistemas a fazer |
| **6. Multiplayer** | Grupos, permissões, bases compartilhadas, expedições e trocas | ⬜ Planejada |
| **7. Finalização** | Testes, correções, otimização, celular e publicação | ⬜ Planejada |

**Fase 4 em detalhe:**
- **Programação:** os sistemas de construção, baús, salvamento da base, M11, cama e porta foram aprovados (T-011 a T-013, T-018 e T-019, D-038).
- **Falta:**
  - pular os passos da bandeira na M11 para quem já tem base (T-040);
  - os modelos das peças (T-010);
  - o visual do menu de construção e do baú (T-014);
  - a troca dos blocos provisórios pelos modelos (T-016);
  - o playtest de aprovação da fase (T-017).

**Fase 5 até agora:** o layout das regiões foi aprovado (D-040), a direção de arte foi definida (D-041) e a Floresta, a Cidade e a Zona Industrial já estão no mapa (T-025).

**Conteúdo no jogo hoje:** 26 itens, 11 receitas, 11 missões, 10 tabelas de saque, 46 pontos de saque e 11 peças de construção.

O acompanhamento do dia a dia fica no **[quadro do projeto](https://github.com/users/JJJret/projects/1)**.

---

## Equipe

| Integrante | Papel | Responsável por |
|---|---|---|
| **Integrante 1** | Coordenação, game design e mundo | Regras do jogo, missões, falas e documentos da história. Mapa, regiões, personagens e criaturas. Aprova cada entrega e registra as decisões. |
| **Integrante 3** | Programação, sistemas e visual das telas | Sistemas do jogo: inventário, missões, construção, salvamento e combate. Visual das telas e modelos das peças de construção. |

Desde a D-039 a equipe tem 2 integrantes: o trabalho do antigo Integrante 2 foi dividido entre o I1 (mundo) e o I3 (telas e peças).

Cada integrante trabalha com a própria IA (Claude), seguindo o protocolo da Seção 7 do Guia Mestre.

---

## Este repositório

Este repositório guarda **os documentos oficiais** do projeto (D-003).

> ⚠️ **O código do jogo não fica aqui.** Ele vive dentro do place do Roblox, editado em conjunto pelo **Team Create** (D-002). O histórico de versões é o do próprio Roblox.

| Arquivo | Para que serve | Dono |
|---|---|---|
| [`GUIA_MESTRE_PROJETO_ROBLOX.md`](GUIA_MESTRE_PROJETO_ROBLOX.md) | **Comece por aqui.** Contexto, papéis, regras, roadmap e o protocolo de trabalho das IAs. | I1 |
| [`GDD.md`](GDD.md) | Design do jogo: as especificações detalhadas de cada fase, o layout das regiões (5.1a), a direção de arte (5.1b) e o GDD v1.0 original. | I1 |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Como o código funciona: serviços, APIs, Remotes, contrato de tags e o formato do salvamento. | I3 |
| [`DECISIONS.md`](DECISIONS.md) | Decisões numeradas (D-001, D-002…), com o contexto e as consequências. | I1 |
| [`TASKS.md`](TASKS.md) | Resumo e histórico das tarefas. O dia a dia fica no quadro. | I1 |

**Quando o Guia e o place discordam:** o place é a verdade sobre **o que existe**, e o Guia é a verdade sobre **o que foi decidido**.

---

## Arquitetura em resumo

O servidor decide tudo; o cliente só pede e mostra.

```text
Servidor (ServerScriptService/Server)
└── ServerBootstrap → carrega os serviços em ordem (Init, depois Start)
    PlayerData · Survival · Inventory · Resource · Crafting · Loot · Mission · Building · Storage

Cliente (StarterPlayerScripts/Client)
└── ClientController → carrega os controladores em ordem
    HUD · Survival · Inventory · Crafting · Loot · Mission · Building · Storage

ReplicatedStorage
├── Configuration/   números e conteúdo de design (itens, missões, construção…)
├── Remotes/         13 RemoteEvents, todos validados e com limite de frequência
└── Modules/         regras compartilhadas entre servidor e cliente
```

- **Dados de design separados da lógica:** itens, receitas, saque, missões e números ficam em módulos de `Configuration`. Quem ajusta o jogo não precisa mexer no código.
- **Contrato de tags e atributos:** os sistemas acham os objetos do mapa por tag. Assim, o visual pode mudar à vontade sem quebrar nada.
- **Salvamento:** o perfil do jogador e a base ficam em stores separadas, com trava de sessão e autosave.

Os detalhes, as APIs públicas e as regras para código novo estão no [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

## Como trabalhamos

Cada tarefa é uma **issue** `T-0XX` no GitHub (D-034), com responsável e etiquetas. As etiquetas são `I1-design`, `I2-mundo`, `I3-codigo`, `fase-N`, `bloqueada` e `adiantavel`. Hoje `I2-mundo` marca só o tipo de trabalho (mundo e visual), não uma pessoa.

```mermaid
flowchart LR
    A[I1 cria a issue<br/>e põe no quadro] --> B[Integrante move para<br/>'Em andamento']
    B --> C[Trabalha na sua área<br/>e testa no Studio]
    C --> D[Posta o relatório<br/>na issue]
    D --> E[Move para<br/>'Em revisão']
    E --> F{Revisão do I1}
    F -- ok --> G[I1 move para<br/>'Concluída']
    F -- ajustes --> C
```

**Regras principais:**
- **Cada um mexe só na sua área.** Para mudar algo que outro usa (tag, Remote, campo de config), avise antes e espere o OK.
- **Cada um move os próprios cartões.** Só o I1 cria tarefas, troca o responsável e move para *Concluída*.
- **Toda entrega tem relatório** no modelo da Seção 8.4 do Guia, postado como comentário na issue.
- **Decisões de direção** são do I1 e ficam registradas no `DECISIONS.md`.

---

## Primeiros passos para quem entra

1. Leia o [`GUIA_MESTRE_PROJETO_ROBLOX.md`](GUIA_MESTRE_PROJETO_ROBLOX.md), principalmente a **Seção 3** (o seu papel) e a **Seção 7** (como a sua IA deve trabalhar).
2. Peça ao I1 acesso de edição ao place no **Team Create**.
3. No Roblox Studio, ligue **Game Settings → Security → Enable Studio Access to API Services**. Sem isso, o jogo roda sem salvar.
4. Antes de usar um sistema, confira no place se ele existe de verdade.
5. Pegue uma tarefa sua no [quadro](https://github.com/users/JJJret/projects/1) e mova o cartão para *Em andamento*.

**Ferramentas:** Roblox Studio + Luau, Team Create, DataStoreService, GitHub (documentos, issues e quadro) e Claude com o Roblox Studio MCP.
