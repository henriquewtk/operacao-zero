# GUIA MESTRE DO PROJETO — OPERAÇÃO ZERO (Roblox)

> **Versão do guia:** 1.0 — 03/12/2026
> **Mantido por:** Integrante 1 (Coordenação Geral)
> **Equipe:** 3 integrantes, cada um com sua própria IA (Claude)
> **Documento-fonte:** GDD "OPERAÇÃO ZERO" v1.0 (Seções 1–29), escrito pelo coordenador

---

## ⚠️ LEIA ANTES DE TUDO (para humanos e IAs)

1. Este arquivo é a **referência principal** de contexto, decisões e regras do projeto.
2. Ele separa três coisas, sempre marcadas com estes selos:
   - ✅ **IMPLEMENTADO**: existe no place do Roblox e foi testado.
   - 📘 **DECIDIDO (GDD)**: está no GDD, mas **ainda não foi construído**.
   - 💡 **SUGESTÃO**: ideia ou proposta que **ainda precisa da aprovação** do coordenador.
   - ❓ **A DEFINIR**: assunto que ainda não foi discutido.
3. **Não assuma que algo existe só porque está descrito aqui.** Antes de usar um sistema, abra o place e confira.
4. Quando este guia e o place discordarem, **o place é a verdade sobre o que existe** e **este guia é a verdade sobre o que foi decidido**. Avise o coordenador da diferença.

---

## Sumário

1. [Contexto do projeto](#1-contexto-do-projeto)
2. [Estado atual do desenvolvimento](#2-estado-atual-do-desenvolvimento)
3. [Divisão de responsabilidades](#3-divisão-de-responsabilidades)
4. [Arquitetura e padronização](#4-arquitetura-e-padronização)
5. [Planejamento de desenvolvimento (roadmap)](#5-planejamento-de-desenvolvimento-roadmap)
6. [Monetização e retenção](#6-monetização-e-retenção)
7. [PROTOCOLO DE TRABALHO DAS IAs](#7-protocolo-de-trabalho-das-ias)
8. [Comunicação e integração da equipe](#8-comunicação-e-integração-da-equipe)
9. [Organização dos documentos](#9-organização-dos-documentos)
10. [Decisões pendentes do coordenador](#10-decisões-pendentes-do-coordenador)
11. [Instrução final para os integrantes](#11-instrução-final-para-os-integrantes)

---

## 1. Contexto do projeto

### 1.1 Proposta 📘

**OPERAÇÃO ZERO** é um jogo de **sobrevivência, exploração, construção e cooperação** no Roblox. Ele se passa num mundo que sofreu **O Colapso**: uma série de falhas de energia, comunicação e infraestrutura que esvaziou cidades e deixou instalações abandonadas. Ninguém sabe ao certo o que aconteceu.

O jogador começa com quase nada num abrigo improvisado. A partir dele, explora regiões, junta recursos, fabrica equipamentos, constrói uma base e forma alianças. Ao longo do caminho, descobre aos poucos a verdade sobre o Colapso.

> Filosofia central (GDD): *"Você não precisa salvar o mundo. Precisa aprender a sobreviver nele. E talvez, junto com seus amigos, construir algo melhor."*

### 1.2 Que problema de entretenimento ele resolve 📘

O jogo quer oferecer **sensação constante de evolução** sem ser linear. O GDD pede explicitamente que ele **não seja** uma lista de missões com fim. Ele quer um mundo que continue oferecendo atividades depois de muitas horas. A lacuna que ele preenche no Roblox é uma sobrevivência:

- **acessível**: tensa, mas não assustadora demais;
- **com progressão de longo prazo**;
- **boa de jogar com amigos**.

### 1.3 Público-alvo 📘

Jogadores que gostam de **progressão, exploração, desafios e jogar com amigos**. **13+**, lançamento em **PT-BR** e inglês depois (D-016). O GDD exige que tudo funcione em **PC e celular**.

### 1.4 Experiência desejada 📘

O jogador deve sentir que:

- sempre há algo novo para descobrir;
- cada expedição pode trazer recursos importantes;
- a base está evoluindo;
- equipamentos melhores abrem possibilidades;
- jogar com amigos deixa tudo mais interessante;
- as decisões têm consequências.

**Tom:** solidão, mistério, perigo, descoberta e esperança de reconstrução.

**Estilo visual:** realista estilizado. A interface usa tons escuros, cinza, verde militar discreto e laranja para alertas.

### 1.5 Pilares 📘

| # | Pilar | Resumo |
|---|---|---|
| 1 | Sobrevivência | Fome, sede, energia e saúde. Elas caem **devagar**, para gerar decisões e não tarefas repetitivas. |
| 2 | Exploração | Regiões, construções abandonadas e locais secretos revelados aos poucos. |
| 3 | Construção | Base própria, com prévia, rotação, validação e 4 níveis de evolução. |
| 4 | Progressão | Equipamentos, receitas e 5 árvores de habilidade (Sobrevivência, Exploração, Construção, Fabricação, Combate). |
| 5 | Cooperação | Grupos, bases compartilhadas, expedições e troca segura entre jogadores. |
| 6 | Mistério | A história é contada em capítulos, por documentos, gravações e computadores. Não há cinemáticas longas. |

### 1.6 Diferenciais

| Diferencial | Status |
|---|---|
| A narrativa do Colapso é descoberta explorando, em capítulos que podem crescer em atualizações. | 📘 |
| Os sistemas são interligados: coletar → fabricar → construir → explorar mais longe. | ✅ parcial (coleta, crafting e loot) |
| A base evolui em 4 níveis, com permissões para amigos (Proprietário, Admin, Membro, Visitante). | 📘 |
| Eventos dinâmicos: tempestade, nevoeiro, queda de energia, comboio abandonado e expedição especial. | 📘 |
| Ciclo de dia e noite (15 min de dia, 8 min de noite), com noite mais tensa. | 📘 |
| Veículos: bicicleta, moto, carro antigo, caminhonete e utilitário, com combustível e carga. | 📘 |
| A morte é justa: o jogador perde parte do que carrega, a mochila fica no local e a base não é apagada. | 📘 |

### 1.7 Monetização 📘 (detalhes na Seção 6)

A monetização é de **cosméticos + VIP** (D-017), sem venda de créditos ou recursos e sem itens aleatórios pagos (D-018, D-019). O GDD proíbe mecânicas abusivas e exige que a sobrevivência seja possível sem gastar Robux. **Os preços serão definidos na Etapa 7.**

### 1.8 Retenção e progressão

| Mecanismo | Status |
|---|---|
| Níveis por XP (o nível N exige N × 100 XP), com XP vindo de missões e buscas. | ✅ |
| Créditos (moeda principal), ganhos em missões. | ✅ |
| Receitas desbloqueadas por missão (Lança na M05, Kit Médico na M07). | ✅ |
| Habilidades em 5 categorias. | 📘 (o campo existe no save, sem lógica) |
| Evolução da base (níveis 1–4). | 📘 |
| Capítulos da história, novas regiões e eventos. | 📘 |
| Badges/conquistas e colecionáveis da história. | ✅ aprovados (D-013), ainda não implementados. Diárias e rankings ficam fora, por enquanto. |

### 1.9 Visão de longo prazo 📘 (GDD §28)

Depois da v1, o jogo pode ganhar novas cidades, complexos subterrâneos, o Complexo de Pesquisa (Região 5), novas criaturas, veículos avançados, agricultura de subsistência, pesca, comércio avançado, regiões congeladas e eventos globais. A arquitetura deve permitir expansão sem quebrar o que já existe.

### 1.10 Escopo da primeira versão (v1) 📘 (GDD §24)

- **Mapa:** floresta, cidade pequena, abrigo inicial e instalação industrial.
- **Sistemas:** personagem, sobrevivência, inventário, coleta, crafting, construção, loot, missões, NPCs, economia, salvamento e co-op básico.
- **Conteúdo:**
  - 25–35 itens, 10 receitas, 5 tipos de recurso;
  - 3 categorias de construção;
  - 3 NPCs, 10 missões, 3 tipos de ameaça;
  - 3 veículos planejados, com pelo menos 1 implementado.

> ⚠️ **Contradição a resolver:** o §12 do GDD lista **5 NPCs** (Elias, Marta, Dante, Dra. Helena, Raul), mas o §24 pede **3 NPCs** na v1. O coordenador precisa escolher quais 3 entram na v1 (Seção 10).

---

## 2. Estado atual do desenvolvimento

### 2.1 Resumo

> O projeto **não está mais só no planejamento**. Até hoje, as **Fases 1, 2 e 3 do GDD foram implementadas e testadas** pelo coordenador com a IA dele, conectada ao Roblox Studio via MCP.
> O mapa atual é um **protótipo funcional** feito por script, com peças simples. Ele **não é a arte final**.

- **Place:** "Local de NINEFILIX: 12032026_1"
- **Edição:** Team Create está ativo. O último save foi a versão 15 no Roblox.
- **Fases do GDD:**
  1. Fundação ✅
  2. Sobrevivência + Inventário ✅
  3. Gameplay ✅
  4. Construção ⏳ **é a próxima**
  5. Mundo ⬜
  6. Multiplayer ⬜
  7. Finalização ⬜

### 2.2 O que já foi desenvolvido ✅

| Sistema | O que faz | Onde está |
|---|---|---|
| **Inicialização** | O servidor carrega os serviços em ordem (`Init` e depois `Start`). O cliente carrega os controladores em ordem. | `ServerScriptService/Server/ServerBootstrap`, `StarterPlayerScripts/Client/ClientController` |
| **Dados (DataStore)** | Usa `UpdateAsync` e trava de sessão (300 s). Tem versão de formato e migrações, completa campos novos pelo modelo padrão, salva a cada 120 s e ao fechar o servidor. Sem DataStore disponível, roda em modo não persistente. | `Services/PlayerDataService` |
| **Sobrevivência** | Fome (dura 45 min), sede (35 min) e energia. Correr gasta energia. Tem regeneração natural, dano por fome e sede e dano de queda. A regeneração padrão do Roblox foi desligada. | `Services/SurvivalService`, `Controllers/SurvivalController` |
| **Inventário** | 24 slots, barra rápida de 6, peso máximo 40 (o excesso deixa o jogador um pouco mais lento). Permite mover, dividir, usar, descartar e organizar. Itens soltos no mundo podem ser pegos. Há kit inicial. | `Services/InventoryService`, `Controllers/InventoryController` |
| **Água** | Bomba de água limpa (beber com E, encher com F) e lago com água suja. | `InventoryService`, tags `WaterSource` e `DirtyWaterSource` |
| **Coleta** | Árvores, rochas, sucata e arbustos. Cada nó tem cargas e volta a aparecer depois de um tempo. Machadinha e picareta dão bônus. | `Services/ResourceService` |
| **Crafting** | 10 receitas em 3 estações (Mão, Bancada, Fogueira). Tem tempo de fabricação e cancelamento. O servidor valida no início e no fim. Há receitas bloqueadas por missão. | `Services/CraftingService`, `Controllers/CraftingController` |
| **Loot** | Tabelas Casa, Carro, Abrigo e Acampamento, com 5 raridades. O tempo de espera é por jogador e fica salvo. Cada busca dá +5 XP. | `Services/LootService`, `Controllers/LootController` |
| **Missões** | 10 missões sequenciais com rastreador, faixa de aviso, marcador 🔶 e janela (tecla J). Recompensas: créditos, XP, itens e receitas. | `Services/MissionService`, `Controllers/MissionController` |
| **HUD/UI** | Créditos, relógio, aviso de região, notificações, barras de status, barra rápida, botões Mochila, Craft e Missões. Mobile: botão "Correr" e escala adaptável. | `StarterGui/HUD`, `InventoryUI`, `CraftingUI`, `MissionUI` |
| **Segurança** | Todas as RemoteEvents validam tipos, limites e distância. Há limite de frequência (token bucket). | `Modules/RateLimiter` e cada serviço |
| **Mapa (protótipo)** | Refúgio Inicial com abrigo, fogueira, bomba d'água, bancada simples, 2 casas abandonadas, estrada, carro, ~120 árvores, 13 rochas, 4 pilhas de sucata, 6 arbustos, lago, trilhas e o acampamento abandonado. Usa StreamingEnabled. | `Workspace/Map/Refugio` |

**Conteúdo implementado:**

- **25 itens** (contados no place pelo I3). Comida e água: Feijão enlatado, Barra de cereal, Frutas silvestres, Garrafa d'água, Água suja, Garrafa vazia, Refrigerante. Médicos: Curativo, Analgésico, Kit médico. Materiais: Madeira, Pedra, Sucata, Tecido, Corda, Peças eletrônicas, Tábua, Chapa de metal, Fita adesiva, Bateria. Ferramentas: Machadinha, Picareta, Tocha, Lança. Missão: Caixa de suprimentos.
- **10 receitas:** Curativo, Corda, Tábua, Machadinha, Picareta, Tocha, Chapa de metal, Lança, Kit médico, Água fervida.
- **10 missões:**

| ID | Título | Objetivos (resumo) | Recompensa |
|---|---|---|---|
| M01 | Água limpa | encher garrafa na bomba → beber | 20 cr / 25 XP |
| M02 | Algo para comer | revistar casas → comer | 25 / 30 |
| M03 | Mãos à obra | cortar árvore → desmontar sucata → fabricar tábuas | 40 / 40 |
| M04 | Primeira expedição | ir ao acampamento → pegar caixa lacrada → entregar no abrigo | 60 / 60 |
| M05 | Preparação | quebrar rocha → fabricar machadinha → organizar mochila (libera Lança) | 50 / 50 |
| M06 | Pedra sobre pedra | tecido → corda → picareta → rochas | 60 / 60 |
| M07 | Primeiros socorros | tecido → curativos (libera Kit Médico) | 50 / 50 |
| M08 | Água fervida | encher no lago → ferver na fogueira | 50 / 50 |
| M09 | Sucateiro | sucata → chapas de metal | 70 / 70 |
| M10 | Luz na escuridão | revistar locais → fabricar tochas | 100 / 100 |

**Testes feitos:**

- Salvar e carregar entre sessões.
- Liberação da trava de sessão.
- Sobrevivência, inventário e rejeição de pedidos inválidos.
- Coleta, crafting e loot.
- Missões **M01–M04 de ponta a ponta**.

**Ainda não testado:**

- Missões M05–M10 jogadas até o fim.
- Visual da janela de missões.
- Arrastar itens com mouse ou toque reais.
- Layout em celular.
- Lentidão por peso.
- Mais de um jogador ao mesmo tempo.

### 2.3 Diferenças entre o GDD e o que foi implementado

| GDD | Implementado | Ação |
|---|---|---|
| A Missão 3 era "fabricar bancada e construir estrutura". | M03 virou "cortar, desmontar, fabricar tábuas", porque a construção é da Fase 4. A bancada já vem colocada no abrigo. | Revisar a M03 quando a Fase 4 existir. Decisão do coordenador. |
| Introdução com logo, Elias e mochila (§3.1). | Não existe. O jogador já nasce no abrigo com o kit inicial. | Fase 5 (NPCs) ou 7 (UI). |
| Barra de saúde própria (§5.5). | O HUD **já tem** uma barra de saúde própria (`HUD/Survival/Health`), mas a barra padrão do Roblox continua aparecendo junto. | D-014: esconder a barra padrão. É 1 linha no cliente, prevista na T-030. |
| Item de "Água fervida" separado. | A receita de ferver resulta em Garrafa d'água. | Tudo bem, só registrar. |
| Mapa, missões e menus "Habilidades/Grupo/Configurações" (§19.3). | Não existem. | Fases 5–7. |

### 2.4 O que ainda não começou ⬜

- **Fase 4, Construção:** colocação com prévia, rotação e validação; bancadas construíveis; baús e armazenamento; propriedade e permissões; níveis de base.
- **Fase 5, Mundo:** NPCs, ameaças com IA, combate, morte com mochila, dia e noite, eventos, mapa e navegação, novas regiões (Cidade, Floresta, Zona Industrial).
- **Fase 6, Multiplayer:** grupos, permissões, bases compartilhadas, expedições, troca entre jogadores.
- **Outros sistemas:** economia com loja (Marta), veículos, habilidades, menu principal, configurações, monetização.
- **Fase 7, Finalização:** testes completos, celular, otimização, publicação.

### 2.5 Ferramentas e tecnologias

| Ferramenta | Uso | Status |
|---|---|---|
| Roblox Studio + Luau | Todo o jogo | ✅ |
| Team Create | Edição simultânea do place pelos 3 | ✅ ativo. **Os outros 2 integrantes precisam ser adicionados como colaboradores.** |
| Claude + Roblox Studio MCP | A IA lê, edita e testa o place direto no Studio | ✅ usado pelo coordenador |
| DataStoreService | Salvamento | ✅ (exige "Enable Studio Access to API Services" ligado) |
| Git / Rojo | Versionar os scripts fora do Studio | ❓ **não adotado** (ver 4.9) |
| Repositório de documentos (Drive, GitHub ou Notion) | Guardar os `.md` do projeto | ❓ a definir |

### 2.6 Próximas etapas recomendadas

1. **Coordenador:** decidir os itens da Seção 10 e adicionar os 2 integrantes ao Team Create.
2. **Integrante 3:** testar M05–M10, o layout no celular e o multiplayer com 2 jogadores, depois começar a **Fase 4 (Construção)**.
3. **Integrante 2:** refazer visualmente o **Refúgio Inicial** respeitando o contrato de tags (4.6) e começar o bloco da **Cidade Abandonada pequena**.
4. ~~**Coordenador:** escrever o `GDD.md` detalhado da Fase 4~~ ✅ Feito (D-005 a D-012). A spec da **Fase 5** também está pronta (D-022 a D-029), dividida nos blocos 5A, 5B e 5C.

---

## 3. Divisão de responsabilidades

### 3.1 Princípio da divisão

O jogo foi programado de forma **orientada a dados**. Itens, receitas, loot, missões e balanceamento ficam em **ModuleScripts de configuração**, separados da lógica. Isso permite uma divisão limpa:

- **Integrante 1** é dono dos **dados de design**: tabelas de configuração.
- **Integrante 2** é dono do **mundo e do visual**: `Workspace`, modelos e o visual das telas.
- **Integrante 3** é dono do **código**: serviços, controladores e remotes.

> **Quem é quem (GitHub / Roblox):** I1 = `JJJret` / `NINEFILIX` (dono do place) · I3 = `henriquewtk` / `gdlevelzin`, que edita o place pelo Team Create.
>
> ⚠️ **Equipe com 2 integrantes desde 04/12/2026 (D-039).** Não há mais Integrante 2. Onde este Guia diz "I2":
> - **mundo** (mapa, regiões, Refúgio, iluminação, modelos de NPCs e criaturas) agora é do **I1**, com a IA operando o Studio;
> - **visual das telas e modelos de construção** agora é do **I3**.

```mermaid
flowchart LR
    I1["Integrante 1<br/>Design e Dados<br/>(Configuration, ItemDefinitions,<br/>CraftingRecipes, GDD)"]
    I2["Integrante 2<br/>Mundo e Visual<br/>(Workspace/Map, ServerStorage/Models,<br/>estilo das UIs, ícones)"]
    I3["Integrante 3<br/>Código e Sistemas<br/>(Server/Services, Client/Controllers,<br/>Remotes, lógica das UIs)"]
    I1 -- "define números, itens,<br/>missões" --> I3
    I1 -- "define regiões, POIs,<br/>clima visual" --> I2
    I2 -- "entrega modelos com<br/>tags e nomes do contrato" --> I3
    I3 -- "entrega sistemas que leem<br/>tags e configurações" --> I2
    I3 -- "expõe campos de config<br/>para balancear" --> I1
```

### 3.2 Tabela geral

| Área | Dono | Apoio | Pasta(s) |
|---|---|---|---|
| Visão, GDD, prioridades | I1 | — | documentos |
| Balanceamento (fome, sede, peso, tempos) | I1 | I3 | `ReplicatedStorage/Configuration/SurvivalConfig`, `InventoryConfig`, `ResourceConfig` |
| Itens, receitas, loot, missões (conteúdo) | I1 | I3 | `ItemDefinitions/Items`, `CraftingRecipes/Recipes`, `Configuration/LootConfig`, `Configuration/Missions` |
| Economia (preços, recompensas) | I1 | I3 | `Configuration/GameConfig` (e futuro `EconomyConfig`) |
| Mapas, regiões, cenários | I2 | I1 | `Workspace/Map`, `Configuration/Regions` (coordenadas) |
| Modelos de construção, inimigos, veículos | I2 | I3 | `ServerStorage/BuildingModels`, `EnemyModels`, `VehicleModels`, `ItemModels` |
| Ícones, cores, layout visual das telas | I2 💡 | I3 | `StarterGui/*` (só aparência) |
| Iluminação, atmosfera, clima visual | I2 | I3 (eventos) | `Lighting` |
| Serviços do servidor | I3 | — | `ServerScriptService/Server` |
| Controladores do cliente e lógica de UI | I3 | I2 | `StarterPlayerScripts/Client` |
| Remotes, DataStore, segurança | I3 | — | `ReplicatedStorage/Remotes`, `PlayerDataService` |
| Monetização (código) | I3 | I1 (o que vender e preço) | futuro `MonetizationService` |
| Testes de jogabilidade | I1 | todos | — |
| Testes técnicos | I3 | — | — |

> ✅ **Decidido (D-001):** o **visual das telas** (cores, ícones, posição e tamanho de frames) é do Integrante 2. A **lógica** das telas (o que cada botão faz) é do Integrante 3. O I2 não renomeia elementos que os scripts usam sem combinar com o I3.

### 3.3 Integrante 1 — Coordenação geral e game design (coordenador)

1. **Função principal:** dono da visão do produto, do conteúdo e do balanceamento.
2. **Responsabilidades:**
   - manter o `GDD.md`, o `TASKS.md` e o `DECISIONS.md`;
   - priorizar e distribuir tarefas;
   - **editar as tabelas de configuração** (itens, receitas, loot, missões, números de sobrevivência e economia);
   - definir a economia, as recompensas e a progressão (habilidades, níveis de base);
   - escrever as falas dos NPCs e os textos da história;
   - aprovar mudanças de direção;
   - fazer playtests e anotar o que ficou chato, difícil ou fácil.
3. **Entregas:**
   - especificação de cada fase antes de ela começar (lista de peças, custos, missões novas);
   - tabelas de configuração preenchidas;
   - relatório de playtest a cada etapa.
4. **Não deve fazer, para evitar conflitos:**
   - editar scripts de `Server/Services` ou `Client/Controllers`;
   - mover ou renomear objetos do mapa;
   - criar Remotes.
   Se precisar de um campo novo numa config (por exemplo, `Rewards.Badge`), pede ao Integrante 3.
5. **Trabalha com:**
   - I3, para saber quais campos de configuração existem e o que eles fazem;
   - I2, para definir onde ficam regiões, POIs e missões.
6. **Conhecimentos a desenvolver:**
   - ler e editar tabelas Luau (sintaxe de tabela, vírgulas, strings);
   - noções de balanceamento e economia de jogos;
   - regras de monetização do Roblox.
7. **Como se conecta:** os números e o conteúdo que ele define são lidos pelos sistemas do I3 e posicionados no mundo pelo I2.

**Exemplo de tarefa típica do I1** (só dados, sem tocar em lógica):

```lua
-- ReplicatedStorage/CraftingRecipes/Recipes  (trecho ilustrativo do formato)
-- Mudar o custo da Machadinha é só editar a tabela; o CraftingService lê isso.
-- Confira os nomes reais dos campos no arquivo antes de editar.
```

### 3.4 Integrante 2 — Construção do mundo e design visual

1. **Função principal:** dono de tudo que o jogador **vê** no mundo: mapas, modelos, iluminação e aparência das telas.
2. **Responsabilidades:**
   - substituir o mapa protótipo do Refúgio por cenário final;
   - construir a Cidade Abandonada, a Floresta e a Zona Industrial (v1);
   - modelar peças de construção (fundação, parede, porta, janela, telhado, escada, cerca, baú, cama, bancadas);
   - modelar inimigos, NPCs e veículos (aparência);
   - cuidar da iluminação, do clima visual e da otimização (contagem de peças, `CollisionFidelity`, `StreamingEnabled`);
   - criar ícones e o estilo visual das telas 💡;
   - montar o visual de eventos (tempestade, nevoeiro, comboio).
3. **Entregas:**
   - modelos organizados nas pastas certas, **com tags e atributos do contrato (4.6)**;
   - lista de POIs (pontos de interesse) com coordenadas, para o I1 usar em missões e o I3 nos marcadores.
4. **Não deve fazer:**
   - escrever scripts de lógica (coleta, loot, dano etc.);
   - colocar `Script` ou `LocalScript` dentro de modelos;
   - usar modelos da Toolbox sem verificar (podem trazer scripts maliciosos; GDD §26.18);
   - renomear pastas raiz do `Workspace` ou remover tags existentes.
5. **Trabalha com:**
   - I3, para saber quais tags e atributos um objeto interativo precisa;
   - I1, para saber onde cada região fica e o que ela tem.
6. **Conhecimentos a desenvolver:**
   - modelagem no Studio (Parts, Unions, MeshParts), Terrain e Materials;
   - CollectionService Tag Editor (aba "Tags" nas propriedades);
   - Attributes;
   - otimização para celular;
   - UI design no Roblox (UICorner, UIStroke, UIListLayout, Scale vs Offset).
7. **Como se conecta:** os sistemas do I3 **encontram objetos pelas tags**, não pelo nome ou pela posição. Por isso o I2 pode mudar a aparência à vontade, **desde que mantenha as tags e os atributos**.

### 3.5 Integrante 3 — Programação, sistemas e interface

1. **Função principal:** dono do código: servidor, cliente, dados, remotes, segurança e integração.
2. **Responsabilidades:**
   - continuar as fases técnicas (4 → 7);
   - manter a arquitetura (bootstrap, serviços, controladores);
   - cuidar do DataStore, das migrações de dados e da validação no servidor;
   - fazer a lógica das telas;
   - fazer a loja interna, os Game Passes e os Developer Products;
   - fazer os testes técnicos e a correção de erros;
   - **documentar o contrato de tags e campos** para os outros.
3. **Entregas:**
   - sistemas testados;
   - atualização do `ARCHITECTURE.md` e do contrato de tags;
   - relatório de entrega (8.4).
4. **Não deve fazer:**
   - decidir sozinho valores de balanceamento ou conteúdo (custos, recompensas, textos);
   - construir cenários finais (pode criar peças **temporárias** de teste, marcadas `_TEMP`).
5. **Trabalha com:**
   - I1, para saber quais campos a config precisa ter;
   - I2, para definir o contrato de tags e integrar os modelos.
6. **Conhecimentos a desenvolver:** Luau tipado, cliente e servidor, RemoteEvents, DataStore (UpdateAsync, limites), CollectionService, MarketplaceService, segurança contra exploits e desempenho.
7. **Como se conecta:** transforma os dados do I1 e os modelos do I2 em jogo funcionando.

### 3.6 Tarefas compartilhadas (sempre com um responsável final)

| Tarefa | Responsável final | Participa |
|---|---|---|
| Nova missão | I1 (texto, objetivos, recompensa na config) | I2 (objeto no mapa com tag `MissionInteract`), I3 (só se precisar de novo tipo de objetivo) |
| Novo ponto de loot | I2 (objeto e tag) | I1 (tabela de loot) |
| Nova peça de construção | I3 (sistema) | I2 (modelo), I1 (custo) |
| Novo NPC | I3 (diálogo e loja) | I2 (modelo e posição), I1 (falas e preços) |
| Nova tela | I3 (lógica) | I2 (visual) |
| Evento dinâmico | I3 | I2 (efeitos visuais), I1 (frequência e recompensa) |
| Monetização | I3 (implementação) | I1 (o que vende e preço) |

### 3.7 Trabalho em paralelo (exemplo da próxima rodada)

Sem datas fixas, só a ordem. As três colunas andam **ao mesmo tempo**.

| Ordem | I1 — Design | I2 — Mundo | I3 — Código |
|---|---|---|---|
| 1º | Decisões pendentes (Seção 10) | Refazer o visual do Refúgio, mantendo as tags | Testes pendentes (M05–M10, celular, 2 jogadores) |
| 2º | Spec da Fase 4 (peças, custos, níveis de base) | Modelos das peças de construção | Fase 4: BuildingService com peças `_TEMP` (espera a spec do I1) |
| 3º | Playtest de M05–M10 e da construção | Começar a Cidade Abandonada pequena | Trocar as peças `_TEMP` pelos modelos do I2 |

---

## 4. Arquitetura e padronização

### 4.1 Visão geral ✅

```mermaid
flowchart TB
    subgraph Cliente["Cliente (cada jogador)"]
        CC[ClientController] --> HUD[HUDController]
        CC --> SC[SurvivalController]
        CC --> IC[InventoryController]
        CC --> CRC[CraftingController]
        CC --> LC[LootController]
        CC --> MC[MissionController]
        IC --- WM[WindowManager]
    end
    subgraph Shared["ReplicatedStorage (compartilhado)"]
        CFG[Configuration/*]
        ITM[ItemDefinitions/Items]
        RCP[CraftingRecipes/Recipes]
        REM[Remotes/*]
    end
    subgraph Servidor["ServerScriptService/Server"]
        BOOT[ServerBootstrap] --> PDS[PlayerDataService]
        BOOT --> SS[SurvivalService]
        BOOT --> INV[InventoryService]
        BOOT --> RES[ResourceService]
        BOOT --> CRS[CraftingService]
        BOOT --> LS[LootService]
        BOOT --> MS[MissionService]
        EV[[ServerEvents]]
        RL[[RateLimiter]]
    end
    DS[(DataStore<br/>OperacaoZero_PlayerData)]
    Cliente <-- "RemoteEvents (validados)" --> REM
    REM <--> Servidor
    Servidor -- lê --> CFG
    Cliente -- lê --> CFG
    PDS <--> DS
    RES & CRS & LS & INV -- "Fire(...)" --> EV
    EV -- "On(...)" --> MS
```

**Regras de ouro:**

1. **O servidor manda e o cliente só pede.** O cliente nunca diz "ganhei 50 créditos". Ele diz "quero fabricar X" e o servidor decide.
2. **Os serviços conversam pelo hub `ServerEvents`** (por exemplo, a coleta avisa as missões), não chamando um ao outro em cascata.
3. **Configuração separada da lógica.** Um número de balanceamento nunca fica escrito dentro de um serviço.
4. **Objetos interativos são achados por tag** (CollectionService), nunca por caminho fixo como `workspace.Map.Refugio.Arvore23`.

### 4.2 Estrutura de pastas ✅ (atual) e 📘 (futuro)

```text
ReplicatedStorage/
├── Remotes/                 # RemoteEvents (I3). Nomes no 4.5
├── Shared/                  # utilitários puros usados por cliente e servidor (I3)
├── Modules/                 # módulos de cliente compartilhados (I3)
├── ItemDefinitions/Items    # catálogo de itens (I1 edita, I3 mantém o formato)
├── CraftingRecipes/Recipes  # receitas e estações (I1)
├── Configuration/           # GameConfig, Regions, SurvivalConfig, InventoryConfig,
│                            # ResourceConfig, LootConfig, Missions (I1)
└── UITemplates/ItemSlot     # modelo de slot de inventário (I2 visual, I3 lógica)

ServerScriptService/Server/
├── ServerBootstrap          # carrega os serviços em LOAD_ORDER (I3)
├── Modules/RateLimiter      # limite de frequência por jogador
├── Modules/ServerEvents     # hub de eventos internos (On/Fire)
└── Services/                # PlayerData, Survival, Inventory, Resource,
                             # Crafting, Loot, Mission
                             # 📘 futuros: Building, Storage, Economy, Npc,
                             # Enemy, WorldEvent, DayNight, Group, Vehicle,
                             # Monetization

ServerStorage/               # 📘 ItemModels, BuildingModels, EnemyModels,
                             # VehicleModels, LootTemplates (I2 modela)

StarterPlayer/
├── StarterCharacterScripts/Health   # Script VAZIO de propósito (desliga a regen padrão)
└── StarterPlayerScripts/Client/
    ├── ClientController     # carrega os controladores em LOAD_ORDER
    └── Controllers/         # HUD, Survival, Inventory, WindowManager,
                             # Crafting, Loot, Mission

StarterGui/                  # HUD, InventoryUI, CraftingUI, MissionUI
                             # 📘 MainMenu, MapUI, BuildingUI, GroupUI, SettingsUI

Workspace/
├── Map/Refugio/...          # cenário (I2)
├── Regions/                 # (regiões são definidas em Configuration/Regions)
├── ResourceNodes/  LootLocations/  NPCs/  Enemies/  PlayerBases/
└── DroppedItems             # criada em tempo de execução, não editar
```

### 4.3 Padrão de um serviço (servidor) ✅

```lua
-- ServerScriptService/Server/Services/ExemploService (ModuleScript)
-- Cada serviço faz require direto dos módulos de que precisa (padrão real do place,
-- conferido no ARCHITECTURE.md). O Init NÃO recebe uma tabela de serviços.
local Services = script.Parent
local PlayerDataService = require(Services.PlayerDataService)

local ExemploService = {}

-- Init: só preparar (pegar referências, criar estruturas). Não usar outros serviços aqui.
function ExemploService:Init()
end

-- Start: ligar eventos, loops e prompts. Aqui já pode usar outros serviços.
function ExemploService:Start()
    -- exemplo: reagir quando os dados do jogador carregarem
    PlayerDataService:OnDataLoaded(function(player, data)
        -- ...
    end)
end

return ExemploService
```

> O `ServerBootstrap` roda cada `require`, `Init` e `Start` em `pcall`: um serviço com erro não derruba os outros. Detalhes no `ARCHITECTURE.md`.

> Antes de copiar este padrão, **confira no `ServerBootstrap` real** como os serviços são passados. Este bloco só ilustra o formato.

**Para adicionar um serviço:** criar o ModuleScript em `Services/`, adicionar o nome em `LOAD_ORDER` do `ServerBootstrap` na posição certa (depois das dependências) e registrar no `ARCHITECTURE.md`.

**No cliente é igual:** criar em `Controllers/`, adicionar em `LOAD_ORDER` do `ClientController` e implementar `Start()`.

### 4.4 APIs públicas existentes ✅ (use em vez de duplicar)

| Serviço | Funções |
|---|---|
| PlayerDataService | `GetData(p)`, `WaitForData(p)`, `AddCredits(p,n)`, `SpendCredits(p,n)`, `AddXP(p,n)`, `OnDataLoaded(cb)`, `IsPersistent()` |
| SurvivalService | `Apply(p, effects)`, `GetStats(p)`, `SetSpeedMultiplier(p, fonte, mult)`, `SetResting(p, bool)` |
| InventoryService | `AddItem(p,id,qtd,silent)`, `RemoveItem`, `CountItem`, `CanAdd`, `Refresh`, `SpawnWorldItem(id,qtd,pos,opts)`, `GiveOrDrop(p,id,qtd)` |
| CraftingService | `UnlockRecipe(p, id)` |
| LootService | `Roll(nomeTabela)` |
| ServerEvents | `On(nome, cb)`, `Fire(nome, ...)`. Eventos atuais: `Harvest`, `ItemGained`, `ItemUsed`, `Crafted`, `Searched`, `Interact`, `InventorySorted` |

### 4.5 Comunicação cliente ↔ servidor ✅

Todos são **RemoteEvent** em `ReplicatedStorage/Remotes`. **Não use RemoteFunction** do cliente para o servidor sem necessidade: se o cliente não responder, o servidor fica travado esperando.

| Remote | Direção | Para quê |
|---|---|---|
| `Notify` | S→C | Mensagens na tela |
| `SetSprint` | C→S | Ligar ou desligar corrida |
| `InventoryAction` | C→S | Move, Split, Use, Drop, Sort, Refresh |
| `InventoryUpdate` | S→C | Estado do inventário |
| `CraftRequest` | C→S | Iniciar, cancelar ou atualizar fabricação |
| `CraftingState` | S→C | Receitas liberadas e fabricação em andamento |
| `LootState` | S→C | Tempos de espera de loot |
| `MissionAction` | C→S | Refresh |
| `MissionUpdate` | S→C | Missões e eventos (Completed, Started) |

**Toda Remote nova obedece a esta lista:**

- [ ] valida os **tipos** de todos os argumentos (`typeof`);
- [ ] valida **limites** (slot 1–24, quantidade > 0, id existe na config);
- [ ] valida a **distância** do jogador ao objeto, quando houver objeto;
- [ ] passa pelo **RateLimiter**;
- [ ] **nunca** aceita do cliente valores de recompensa, preço ou dano.

### 4.6 CONTRATO DE TAGS E ATRIBUTOS ✅ (o mais importante para o I2)

Os sistemas encontram os objetos do mapa por **tag do CollectionService** e leem **atributos**. **Se o I2 mantiver isto, pode refazer o visual livremente.**

| Tag | Atributos obrigatórios | Opcionais | Lido por | Observações |
|---|---|---|---|---|
| `ResourceNode` | `NodeType` = `Tree`, `Rock`, `Scrap` ou `Bush` | — | ResourceService | Partes chamadas `Copa` ou `Frutas` somem ao esgotar. O resto fica semitransparente. |
| `LootContainer` | `ContainerId` (único no mapa todo, ex.: `R_House1_Cabinet`), `LootTable` = `House`, `Car`, `Shelter` ou `Campsite` | `PromptKey` (ex.: `F`) | LootService | **Nunca reutilize um ContainerId**: o tempo de espera é salvo por ID. |
| `CraftingStation` | `StationType` = `Workbench` ou `Campfire` | — | CraftingService | Alcance de 14 studs. |
| `WaterSource` | — | — | InventoryService | Água limpa: beber (E) e encher (F). |
| `DirtyWaterSource` | — | — | InventoryService | Água suja (lago). |
| `MissionInteract` | `InteractId` (ex.: `M04_SupplyCrate`) | `ActionText` | MissionService | O prompt usa a tecla **F** e aparece sempre. |

**Regras de prompts (aprendidas na prática):**

- Dois prompts com a **mesma tecla** muito próximos: um esconde o outro. Use teclas diferentes (`PromptKey`) ou afaste os objetos.
- O sistema já desliga `RequiresLineOfSight` nos prompts que cria.

**Áreas especiais:**

- Regiões são **caixas definidas em `Configuration/Regions`** (centro e tamanho), não peças. Ao criar uma região, o I2 passa as coordenadas para o I3 (ou I1) adicionar lá.
- A posição de objetivos de missão "ir até" e "entregar" está em `Configuration/Missions` (coordenadas). **Se o I2 mover o acampamento, o abrigo ou outro ponto de missão, precisa avisar** para as coordenadas serem atualizadas.

### 4.7 Dados salvos (DataStore) ✅

- **Store:** `OperacaoZero_PlayerData`, chave `Player_<UserId>`, `SchemaVersion = 1`.

```text
SchemaVersion, Credits, XP, Level, Skills, Inventory{"1".."24"},
Survival{Hunger,Thirst,Energy}, Equipment, Base, Missions{Completed,Active},
UnlockedRecipes, LootCooldowns, Vehicles, Settings,
Tutorial{IntroDone, StarterKit}, Stats
```

**Regras:**

1. **Só o PlayerDataService fala com o DataStore.** Os outros serviços usam `GetData` e as funções dele.
2. **Campo novo:** adicionar ao modelo padrão (o reconcile preenche os perfis antigos). **Mudança de formato:** aumentar `SchemaVersion` e escrever uma migração.
3. Inventário com chaves **string** ("1".."24"), porque o DataStore não aceita tabelas mistas.
4. **Não passe tabelas por BindableEvent**: o Roblox copia a tabela e as alterações se perdem. Use callbacks Lua (`OnDataLoaded`, `ServerEvents`).
5. Testar com "Enable Studio Access to API Services" ligado (Game Settings → Security).
6. 📘 As bases construídas (Fase 4) devem ir para uma **chave ou store separada** 💡, para não estourar o limite de 4 MB por chave. Decisão técnica do I3.

### 4.8 Nomes e estilo

| Coisa | Padrão | Exemplo |
|---|---|---|
| Serviço / Controlador | PascalCase + `Service` / `Controller` | `BuildingService`, `BuildingController` |
| Módulo de config | PascalCase + `Config` | `BuildingConfig` |
| Remote | PascalCase, verbo ou substantivo claro | `BuildRequest`, `BuildState` |
| ID de item / receita | PascalCase em inglês | `MetalSheet`, `WaterBottle` |
| ID de missão | `M` + 2 dígitos | `M11` |
| ID de container | `<Regiao>_<Local>_<Objeto>` | `C_Pharmacy_Shelf2` |
| Tag | PascalCase | `ResourceNode` |
| Variáveis e funções locais | camelCase | `local maxWeight`, `local function canPlace()` |
| Constantes | UPPER_SNAKE | `local MAX_DISTANCE = 12` |
| Objetos temporários de teste | sufixo `_TEMP` | `Parede_TEMP` |
| **Textos para o jogador** | **Português (BR)** | "Revistar", "Mochila cheia" |
| Código e comentários | Código em inglês e comentários em português (padrão atual) | — |

**Cuidados conhecidos:**

- **Emojis:** o Roblox não mostra emojis do Unicode 13 em diante (🪵🪨🫐 aparecem como caixa). Use emojis antigos ou texto. O glifo ✕ também falha, use "X".
- **Acentos:** `string.upper` não converte letras acentuadas. Já existe um helper `upperPT` no HUDController.
- **Nomes de filhos:** não nomeie um filho de GUI como uma propriedade (ex.: um filho chamado `Name`), porque `frame.Name` vira ambíguo.

### 4.9 Controle de versão

**Situação atual:** os scripts vivem **dentro do place** (Team Create). Não há Git.

| Opção | Prós | Contras | Recomendação |
|---|---|---|---|
| **A. Só Team Create + histórico de versões do Roblox** | Zero configuração. Os 3 já editam juntos. | Sem diff por arquivo, sem branches. Reverter volta o place inteiro. | 💡 **Usar agora.** |
| **B. Rojo + Git (GitHub)** | Diff, branches, revisão por pull request, histórico por arquivo. | Exige Node/Rojo instalados, curva de aprendizado e sincronização. | Avaliar quando o código crescer (Fase 5+). ❓ **Decisão do coordenador.** |

**Regras com Team Create (opção A):**

- Ligue **Collaborative Editing** de scripts (rascunhos): ninguém sobrescreve o script de outro sem "Commit".
- **Antes de mudança grande:** salvar com nota no histórico, por exemplo "antes da Fase 4" (File → Save, ou pela IA com `save_place` com nota).
- **Cada um edita só as pastas que são suas** (Seção 3). Mexer na pasta de outro só depois de combinar.
- Os `.md` do projeto ficam numa pasta compartilhada (Drive ou GitHub), **não** no place.

### 4.10 O que ainda precisa ser validado ❓

- Escala com **vários jogadores** (até agora só 1 jogador foi testado).
- Desempenho em **celular** com ~120 árvores e StreamingEnabled.
- Armazenamento das **bases** (chave separada? limite de peças por jogador?).
- Se o mundo será **um único place** ou **vários places** (regiões em places diferentes, com TeleportService).
- Formato do **sistema de diálogo** dos NPCs.

---

## 5. Planejamento de desenvolvimento (roadmap)

O GDD tem 7 fases. O roadmap abaixo usa as **10 etapas pedidas** e mostra a correspondência com as fases do GDD.

| Etapa | Fase(s) do GDD | Status |
|---|---|---|
| 1. Planejamento e GDD | — | ✅ GDD v1.0 existe. Faltam as specs por fase. |
| 2. Protótipo jogável | Fases 1–2 | ✅ |
| 3. Mecânicas principais | Fases 3–4 | 🟡 Fase 3 ✅, Fase 4 ⬜ |
| 4. Sistemas de progressão | partes das Fases 3, 5 e 6 | 🟡 XP e níveis ✅, habilidades ⬜ |
| 5. Construção e expansão de mapas | Fase 5 | ⬜ |
| 6. Interface e UX | transversal + Fase 7 | 🟡 |
| 7. Monetização | — (não está no cronograma do GDD) | ⬜ |
| 8. Testes e otimização | Fase 7 | ⬜ |
| 9. Lançamento | Fase 7 | ⬜ |
| 10. Atualizações | GDD §28 | ⬜ |

### Etapa 1 — Planejamento e GDD
- **Objetivo:** cada fase começa com uma especificação clara.
- **Tarefas:** decidir a Seção 10; escrever o `GDD.md` detalhado por fase (começando pela Fase 4).
- **Responsável:** I1.
- **Depende de:** nada.
- **Concluída quando:** existe a spec da Fase 4 com lista de peças, custos, regras de propriedade e níveis de base.

### Etapa 2 — Protótipo jogável ✅
- **Concluída.** Fundação, dados, sobrevivência, inventário e HUD.
- **Pendente:** teste com 2+ jogadores e no celular (I3).

### Etapa 3 — Mecânicas principais
- **Objetivo:** fechar o ciclo coletar → fabricar → construir → guardar.
- **Tarefas:**
  - I3: testar M05–M10.
  - I3: **Fase 4**, com BuildingService (prévia, rotação, grade, validação de espaço, materiais e permissão), bancadas construíveis, StorageService (baús) e propriedade (lote por jogador em `PlayerBases`).
  - I2: modelos das peças.
  - I1: custos e níveis.
- **Depende de:** spec da Fase 4 (Etapa 1).
- **Concluída quando:** um jogador constrói uma base com as 3 categorias de peça, guarda itens num baú, sai, volta e encontra tudo como deixou. Outro jogador não consegue construir no lote dele.

### Etapa 4 — Sistemas de progressão
- **Objetivo:** dar motivos para continuar jogando depois das 10 missões.
- **Tarefas:**
  - I1: desenhar as habilidades e os níveis de base, e novas missões ligadas aos NPCs.
  - I3: SkillService, níveis de base e EconomyService com a loja da Marta.
- **Depende de:** Etapa 3.
- **Concluída quando:** existem pelo menos 1 habilidade funcional por categoria e uma loja que compra e vende com validação no servidor.

### Etapa 5 — Mundo e mapas
- **Objetivo:** chegar ao mapa da v1.
- **Tarefas:**
  - I2: Cidade pequena, Floresta e Zona Industrial (pode começar **já**, em paralelo).
  - I3: dia e noite, NPCs (3 da v1), 3 ameaças com IA leve, combate, morte com mochila, eventos dinâmicos, mapa e navegação.
  - I1: falas, POIs e eventos.
- **Depende de:** o contrato de tags (4.6) para os locais interativos.
- **Concluída quando:** as 4 áreas da v1 existem com loot e recursos funcionando, os 3 NPCs respondem, as 3 ameaças patrulham, perseguem e desistem, e o ciclo de dia e noite roda.

### Etapa 6 — Interface e UX
- **Objetivo:** tela inicial, configurações, mapa e acabamento de todos os menus para PC e celular.
- **Tarefas:**
  - I2: visual 💡.
  - I3: lógica.
  - I1: testes de usabilidade.
- **Concluída quando:** todos os menus do GDD §19.3 abrem, todo botão faz algo (GDD §26.15) e tudo funciona no celular.

### Etapa 7 — Monetização
- **Objetivo:** receita sem pay-to-win (Seção 6).
- **Tarefas:**
  - I1: catálogo e preços.
  - I3: MonetizationService (`MarketplaceService`, `ProcessReceipt` com registro de compra no DataStore para não entregar duas vezes).
  - I2: os cosméticos.
- **Concluída quando:** compra de teste no Studio entrega o produto uma única vez e sobrevive a sair e entrar.

### Etapa 8 — Testes e otimização
- **Tarefas:**
  - todos: playtests;
  - I3: microprofiler e testes de exploits;
  - I2: reduzir peças e otimizar materiais.
- **Concluída quando:** todos os critérios do GDD §27 passam, sem erro vermelho no console em 30 min de jogo com 3 jogadores.

### Etapa 9 — Lançamento
- **Tarefas:**
  - I1: página do jogo, ícone, thumbnails, descrição, questionário de classificação etária (obrigatório no Roblox);
  - I3: publicar, ligar as API Services em produção e conferir o DataStore.
- **Concluída quando:** o jogo é público e há um plano de suporte e correções.

### Etapa 10 — Atualizações
- Segue o GDD §28. Cada atualização passa pelas Etapas 1 → 8 em escala menor.

### Sugestão de cronograma

**Não foram definidos prazos**, porque falta saber a disponibilidade de cada integrante. Sugestão de ritmo:

- **Ciclos de 1 a 2 semanas**, cada um com uma meta pequena e testável.
- **Reunião rápida no início do ciclo** para distribuir tarefas e no fim para testar juntos.
- O coordenador preenche as datas no `TASKS.md` depois de perguntar a disponibilidade de cada um (horas por semana).

---

## 6. Monetização e retenção

### 6.1 O que foi decidido 📘 (GDD §23)

- Prioridade é **diversão e equilíbrio**.
- Produtos possíveis: roupas exclusivas, skins de mochila, personalização de veículos, decoração de base, efeitos visuais, emotes e pacotes cosméticos.
- Passes podem dar **conveniência moderada**, sem vantagem injusta.
- **Proibido:** mecânicas abusivas e tornar a sobrevivência impossível para quem não paga.
- **Nenhum preço foi definido.** Todos os valores abaixo são **hipóteses** para o coordenador avaliar.

### 6.2 Catálogo aprovado ✅ (D-017 a D-021)

| Tipo | Exemplos | Status | Preço |
|---|---|---|---|
| **Cosméticos** (Developer Product ou Game Pass) | Skins de mochila, roupas, cores de veículo, decoração de base, emotes, efeitos | ✅ Aprovado (D-017) | ❓ Etapa 7 |
| **VIP** (Game Pass) | Etiqueta no chat, cosmético exclusivo, +10% XP (proposta) | ✅ Aprovado (D-017). Nunca dá créditos, itens, recursos ou acesso a conteúdo. | ❓ Etapa 7 |
| Game Pass de conveniência | Slots extras, teleporte para a base | ❌ Fora (D-017) | — |
| Passe de temporada | Trilha cosmética sazonal | ❌ Fora, por enquanto (D-017) | — |
| Créditos ou recursos por Robux | — | ❌ Nunca (D-018) | — |
| Itens aleatórios pagos | — | ❌ Nunca (D-019) | — |

**Na v1:** 2 ou 3 cosméticos + o VIP (D-020). Toda compra é processada no servidor e registrada (D-021).
| **Developer Products consumíveis** | — | 💡 **Evitar** vender créditos ou recursos: o GDD exige economia sem inflação e eles virariam pay-to-win | — |

### 6.3 O que NÃO fazer (regras do Roblox e do GDD)

- **Nada de caixas aleatórias pagas** sem seguir as políticas do Roblox. Nos países em que elas são restritas, ficam proibidas. Também não usar "pacotes surpresa" com Robux. 💡 Recomendação: **não ter itens aleatórios pagos.**
- Sem contagem regressiva falsa, "última chance" enganosa ou preços em moeda intermediária para esconder o valor real.
- Nada que bloqueie a sobrevivência básica (comida, água, cura) atrás de pagamento.
- Toda compra é processada no servidor via `ProcessReceipt` e salva para não ser entregue duas vezes.

### 6.4 Retenção

| Sistema | Status | Nota |
|---|---|---|
| Missões da história | ✅ 10 missões | Expandir com NPCs (Fase 5) |
| Progressão de nível e XP | ✅ | — |
| Habilidades (5 categorias) | 📘 | Fase 5/6 |
| Evolução da base | 📘 | Fase 4 |
| Eventos dinâmicos e sazonais | 📘 | Fase 5 |
| Expedições cooperativas | 📘 | Fase 6 |
| **Conquistas / Badges** | ✅ aprovado (D-013) | Badges do Roblox por marcos. Depois das fases principais. |
| **Colecionáveis da história** | ✅ aprovado (D-013) | Documentos e gravações do Colapso por capítulo, com recompensa. Podem nascer na Fase 5. |
| Missões diárias e semanais | ❌ fora por enquanto (D-013) | — |
| Rankings | ❌ fora por enquanto (D-013) | — |
| Comércio entre jogadores | 📘 | Fase 6, com dupla confirmação e validação no servidor |

---

## 7. PROTOCOLO DE TRABALHO DAS IAs

> **Para a IA que está lendo:** você é a assistente técnica de **um** integrante da equipe. Antes de qualquer tarefa, identifique com o usuário **qual integrante ele é** (1, 2 ou 3) e trabalhe dentro da área dele (Seção 3).

### 7.1 Regras obrigatórias

1. Este `GUIA_MESTRE_PROJETO_ROBLOX.md` é a **principal referência** de contexto e planejamento.
2. **Não altere decisões importantes** sem apresentar uma justificativa e pedir alinhamento com a equipe (o coordenador aprova).
3. **Não desenvolva funcionalidades de outro integrante** sem combinar antes (veja a tabela 3.2).
4. Antes de sugerir ou implementar um sistema, **verifique como ele se integra** à arquitetura (Seção 4): serviços existentes, `ServerEvents`, contrato de tags, formato do save.
5. **Não invente** funcionalidades, arquivos, código ou implementações. Se tiver acesso ao Studio (MCP), **abra e leia o script real** antes de editar. Se não tiver, peça ao usuário para colar o conteúdo.
6. Prefira soluções **simples, organizadas, escaláveis e fáceis de manter**.
7. **Explique o código de forma didática**, para o integrante conseguir entender e manter.
8. **Não crie sistemas duplicados.** Antes de criar algo, procure se já existe (ex.: dar item = `InventoryService:GiveOrDrop`, dar créditos = `PlayerDataService:AddCredits`).
9. Considere **desempenho, segurança e multiplayer** (vários jogadores no mesmo servidor).
10. Na dúvida sobre uma decisão importante, **pergunte antes de implementar**.
11. Sempre informe quais arquivos foram **criados, modificados ou removidos** (com o caminho completo no Studio).
12. Ao terminar, entregue o **relatório de tarefa** (8.4): resumo técnico, testes, pendências e impactos.
13. **Respeite a divisão de responsabilidades.**
14. **Não assuma que algo está implementado** só porque aparece neste documento. Confira os selos ✅ 📘 💡 ❓ e confira no place.

### 7.2 Regras técnicas herdadas do GDD (§26), ainda válidas

- Não criar scripts gigantes. Separar por responsabilidade.
- Um sistema complexo por vez. Primeiro uma versão funcional, depois as melhorias.
- Dizer exatamente onde cada script fica e se um objeto é criado à mão ou por script.
- Não usar APIs inexistentes. Não entregar código incompleto como pronto.
- Testar cada sistema antes do próximo.
- Validar no servidor. Nenhum botão de interface sem função.
- Pensar em PC e celular desde o início.
- Não usar modelos externos sem verificar (scripts escondidos).
- **Ciclo de trabalho:** Planejamento → Preparação → Implementação → Testes → Correções → Integração.

### 7.3 Comportamento esperado por integrante

| Se o usuário é… | A IA deve… | A IA NÃO deve… |
|---|---|---|
| **I1 (Coordenação)** | Ajudar a escrever specs, balancear números, revisar tabelas de config, apontar contradições no GDD, preparar textos e playtests, revisar relatórios dos outros. | Reescrever serviços ou controladores. |
| **I2 (Mundo e Visual)** | Ensinar modelagem, otimização, Terrain, iluminação e UI visual; conferir se os modelos têm as tags e atributos do contrato 4.6; sugerir layouts de região. | Colocar scripts dentro de modelos; renomear pastas raiz; remover tags. |
| **I3 (Código)** | Implementar seguindo os padrões 4.3–4.8; ler o código real antes de mudar; escrever testes; atualizar o `ARCHITECTURE.md`. | Decidir números de balanceamento ou conteúdo sem o I1; construir cenário final. |

### 7.4 Dicas específicas para IAs com o Roblox Studio MCP

- Scripts **só podem ser editados com o jogo parado** (modo Edit).
- Testes de servidor devem passar por **remotes ou prompts reais**. Dar `require` num módulo pelo executor cria **outra cópia** do módulo, separada da que o jogo usa.
- Ao criar `Attachment`, defina `Parent` **antes** de `WorldPosition`.
- Terreno: água não substitui voxels sólidos (preencha com Air antes). Blocos com menos de 4 studs de espessura são ignorados.
- **Não salve o place a cada edição.** Salve no fim de uma entrega, com nota.

---

## 8. Comunicação e integração da equipe

### 8.1 Fluxo de tarefas

```mermaid
flowchart LR
    A[I1 cria a issue T-0XX<br/>e põe no quadro] --> B[Integrante move o cartão<br/>para 'Em andamento']
    B --> C[Trabalha só na sua área,<br/>com a sua IA]
    C --> D{Mexe em área<br/>de outro?}
    D -- sim --> E[Avisa no grupo<br/>e espera o OK]
    E --> C
    D -- não --> F[Testa no Studio]
    F --> G[Envia o relatório 8.4<br/>no grupo]
    G --> H[Revisão:<br/>dono da área afetada + I1]
    H -- ok --> I[Marca 'Concluída',<br/>atualiza o CHANGELOG]
    H -- ajustes --> C
```

### 8.2 Canais (💡 sugestão)

- **Grupo de mensagens** (Discord ou WhatsApp) com 3 canais ou tópicos: `#avisos` (mudanças que afetam os outros), `#relatorios` (relatórios de entrega) e `#duvidas`.
- **Pasta compartilhada** com os `.md` (Seção 9). Só **uma** cópia oficial de cada arquivo.

### 8.3 Regras de convivência

| Situação | O que fazer |
|---|---|
| Vou mudar algo que outro usa (nome de tag, campo de config, Remote, coordenada de missão) | Avisar em `#avisos` **antes**, com o que muda e por quê. Esperar o OK do dono. |
| Duas implementações conflitam | O dono da área decide a parte técnica. Se envolver direção do jogo, o **I1 decide**. Registrar no `DECISIONS.md`. |
| Encontrei um bug na área de outro | Reportar ao dono com passos para reproduzir. Não corrigir sozinho, a não ser que ele autorize. |
| Mudança grande (nova fase, troca de arquitetura) | Proposta escrita → aprovação do I1 → `DECISIONS.md` → execução. |
| Integração de entregas | Ao fim de cada ciclo, os 3 entram juntos no Team Create e fazem um teste com 3 jogadores (Test → Start com 3 Players). |

### 8.4 Modelo de relatório de tarefa

Copie este modelo, preencha e **poste como comentário na issue da tarefa** (D-034). Depois mova o cartão para "Em revisão" no [quadro](https://github.com/users/JJJret/projects/1) e avise em `#relatorios`. **Cole também na conversa da sua IA** quando receber o relatório de outro integrante, para ela saber o que mudou.

```markdown
## Relatório de Tarefa

- **Integrante:** (1 / 2 / 3) — Nome
- **Data:**
- **Tarefa:** (ID do TASKS.md + título)
- **Objetivo:** (o que a tarefa resolve, em 1–2 frases)

### Arquivos/objetos criados
- `ServerScriptService/Server/Services/BuildingService` — (para que serve)

### Arquivos/objetos modificados
- `ServerScriptService/Server/ServerBootstrap` — (adicionado BuildingService ao LOAD_ORDER)

### Arquivos/objetos removidos
- (nenhum)

### Sistemas afetados
- (ex.: InventoryService — agora consome materiais ao construir)

### Contrato alterado? (tags, atributos, Remotes, campos de config, formato do save)
- (Sim/Não. Se sim, o quê)

### Testes realizados
- [x] (teste e resultado)
- [ ] (teste que ficou faltando)

### Problemas encontrados
-

### Pendências
-

### Dependências para outros integrantes
- **I1:**
- **I2:**
- **I3:**
```

### 8.5 Registro de decisões

Toda decisão que muda o jogo ou a arquitetura vai para o `DECISIONS.md`, neste formato:

```markdown
### D-005 — Bases salvas em chave separada
- **Data:** 
- **Decidido por:** I1 (aprovação), proposta de I3
- **Contexto:** o perfil do jogador pode passar de 4 MB com muitas peças
- **Decisão:** salvar as bases em `OperacaoZero_Bases`, chave `Base_<UserId>`
- **Consequências:** PlayerDataService não guarda mais as peças; BuildingService cuida disso
```

---

## 9. Organização dos documentos

| Arquivo | Para quê | Dono | Quando atualizar |
|---|---|---|---|
| `GUIA_MESTRE_PROJETO_ROBLOX.md` | Contexto, papéis, regras e protocolo (este arquivo) | I1 | Quando mudar papel, regra ou estado de uma fase |
| `GDD.md` | Design do jogo: o GDD v1.0 + specs detalhadas por fase | I1 | Antes de cada fase começar |
| `ARCHITECTURE.md` | Serviços, APIs, Remotes, contrato de tags, formato do save | I3 | Sempre que um contrato mudar |
| `TASKS.md` | Resumo e histórico das tarefas. **O dia a dia é no quadro do GitHub** (issues + https://github.com/users/JJJret/projects/1, D-034). | I1 | A cada ciclo |
| `DECISIONS.md` | Decisões numeradas (D-001…) | I1 | A cada decisão |
| `CHANGELOG.md` | O que entrou em cada versão salva do place | Quem entregou | A cada entrega aprovada |

**Exemplo de `TASKS.md`:**

```markdown
| ID | Tarefa | Resp. | Status | Ciclo |
|----|--------|-------|--------|-------|
| T-001 | Decidir os 3 NPCs da v1 | I1 | A fazer | 1 |
| T-002 | Testar M05–M10 e mobile | I3 | A fazer | 1 |
| T-003 | Refazer visual do Refúgio mantendo tags | I2 | A fazer | 1 |
| T-004 | Spec da Fase 4 | I1 | A fazer | 1 |
| T-005 | BuildingService (peças _TEMP) | I3 | Bloqueada (T-004) | 2 |
```

> Não crie outros documentos sem necessidade. Se uma informação cabe num destes 6, ela vai lá.

---

## 10. Decisões pendentes do coordenador

| # | Decisão | Opções / contexto |
|---|---|---|
| 1 | ~~Quais 3 NPCs entram na v1?~~ | ✅ **Decidido (D-004):** Elias, Marta e Raul. |
| 2 | ~~Aprovar a divisão ajustada?~~ | ✅ **Decidido (D-001):** o visual das UIs é do I2 e a lógica é do I3. |
| 3 | ~~Controle de versão~~ | ✅ **Decidido (D-002):** só Team Create. Reavaliar na Fase 5. |
| 4 | ~~Onde ficam os documentos~~ | ✅ **Decidido (D-003):** repositório GitHub. |
| 5 | ~~M03 depois da Fase 4~~ | ✅ **Decidido (D-012):** a M03 fica como está e entra uma nova M11 "Meu canto". A spec da Fase 4 está pronta no `GDD.md` (D-005 a D-012). |
| 6 | ~~Retenção extra~~ | ✅ **Decidido (D-013):** badges e colecionáveis da história. Sem diárias e sem rankings, por enquanto. |
| 7 | ~~Monetização~~ | ✅ **Decidido (D-017 a D-021):** cosméticos + VIP, sem moeda paga, sem itens aleatórios, poucos produtos na v1. **Preços:** Etapa 7. |
| 8 | ~~Barra de vida no HUD~~ | ✅ **Decidido (D-014):** barra própria no HUD. |
| 9 | ~~Mundo em 1 place ou vários~~ | ✅ **Decidido (D-015):** um place na v1. |
| 10 | **Disponibilidade da equipe** | ⏳ Perguntar a cada um quantas horas por semana tem, para montar o cronograma. |
| 11 | ~~Público-alvo detalhado~~ | ✅ **Decidido (D-016):** 13+, lançamento em PT-BR, inglês depois. |

---

## 11. Instrução final para os integrantes

### Para os Integrantes 2 e 3

1. Baixem este arquivo `GUIA_MESTRE_PROJETO_ROBLOX.md`.
2. Abram uma conversa nova com a sua IA (Claude), anexem o arquivo e enviem esta mensagem:

> "Este é o Guia Mestre do nosso projeto Roblox OPERAÇÃO ZERO. **Leia o documento inteiro antes de fazer qualquer coisa.** Eu sou o **Integrante [2 ou 3] — [Mundo e Visual / Programação e Sistemas]**. Siga o PROTOCOLO DE TRABALHO DAS IAs (Seção 7), trabalhe só dentro da minha área (Seção 3) e confira no place o que está realmente implementado antes de sugerir mudanças. Depois de ler, me diga com suas palavras: (1) qual é a minha função, (2) o que eu não devo mexer, (3) quais são minhas primeiras tarefas."

3. Se a IA tiver acesso ao Roblox Studio (MCP), peçam para ela **ler a estrutura do place** e confirmar que bate com a Seção 2 antes de começar.
4. Peçam ao coordenador para adicionar vocês ao **Team Create** do place.

### Para o Integrante 1 (coordenador)

Use o **mesmo documento** na sua IA, com a mesma mensagem acima (como **Integrante 1 — Coordenação e Game Design**). Sempre que este guia mudar, envie a nova versão para os outros dois, com uma linha dizendo o que mudou.

---

*Fim do Guia Mestre v1.0. Toda alteração neste documento deve ser registrada no `CHANGELOG.md` e, se for decisão, no `DECISIONS.md`.*
