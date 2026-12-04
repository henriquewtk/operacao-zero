# ARCHITECTURE.md — OPERAÇÃO ZERO

> **Dono:** Integrante 3 (Programação e Sistemas)
> **Conferido no place em:** 03/12/2026 (placeId `134578800128293`, modo Edit)
> **Fonte da verdade:** o place. Este arquivo descreve o que **existe**; o `GUIA_MESTRE` descreve o que foi **decidido**.
> Atualize este arquivo sempre que mudar um contrato (tag, atributo, Remote, API pública, formato do save).

---

## 1. Visão geral

- **28 scripts**: 1 `Script` de servidor, 1 `LocalScript` de cliente, 1 `Script` vazio (`Health`) e 25 `ModuleScript`s.
- **Servidor:** um único `Script` (`ServerBootstrap`) carrega 7 serviços em ordem. Primeiro chama `Init()` em todos, depois `Start()`.
- **Cliente:** um único `LocalScript` (`ClientController`) carrega 6 controladores em ordem e chama `Start()` em cada um. O `WindowManager` não está no `LOAD_ORDER`: os outros controladores o usam via `require`.
- **Dados de design** (itens, receitas, loot, missões, números) ficam em ModuleScripts de `ReplicatedStorage`, separados da lógica.
- **Comunicação interna** entre serviços: hub `ServerEvents` (`On` / `Fire`).
- **Comunicação cliente ↔ servidor:** 9 `RemoteEvent`s, todos validados e com limite de frequência.

O código vive **só no place** (D-002, D-003). Os caminhos citados aqui são caminhos do Studio.

---

## 2. Ordem de carregamento

**Servidor** (`ServerScriptService/Server/ServerBootstrap`):

```text
PlayerDataService → SurvivalService → InventoryService → ResourceService
→ CraftingService → LootService → MissionService
-- reservado (comentado): BuildingService, StorageService (Fase 4)
```

- Cada `require`, `Init` e `Start` roda em `pcall`. Um serviço com erro gera `warn` e **não derruba** os outros.
- Os serviços **não** recebem uma tabela `services` no `Init`. Cada um faz `require` direto dos módulos de que precisa (ex.: `MissionService` dá `require` em `PlayerDataService`, `InventoryService`, `CraftingService`).
  ⚠️ O exemplo da seção 4.3 do Guia Mestre (`ExemploService:Init(services)`) **não** reflete o código real.

**Cliente** (`StarterPlayerScripts/Client/ClientController`):

```text
HUDController → SurvivalController → InventoryController
→ CraftingController → LootController → MissionController
-- previstos (comentado): InputController, InteractionController, CameraController
```

- Cada `Start()` roda em `task.spawn` + `pcall`.

---

## 3. Serviços do servidor e APIs públicas

Use estas funções em vez de duplicar lógica.

| Serviço | Funções públicas | Remotes que escuta | Eventos internos |
|---|---|---|---|
| `PlayerDataService` | `GetData(p)`, `WaitForData(p, timeout)`, `AddCredits(p, n, reason)`, `SpendCredits(p, n, reason)`, `AddXP(p, n)`, `OnDataLoaded(cb)`, `IsPersistent()` | — | — |
| `SurvivalService` | `Apply(p, {Hunger, Thirst, Energy, Health})`, `GetStats(p)`, `SetSpeedMultiplier(p, fonte, mult)`, `SetResting(p, bool)` | `SetSprint` | — |
| `InventoryService` | `AddItem(p, id, qty, silent)`, `RemoveItem(p, id, qty, silent)`, `CountItem(p, id)`, `CanAdd(p, id, qty)`, `Refresh(p)`, `SpawnWorldItem(id, qty, pos, opts)`, `GiveOrDrop(p, id, qty)` | `InventoryAction` | dispara `ItemGained`, `ItemUsed`, `InventorySorted`, `Interact` |
| `ResourceService` | — | (ProximityPrompts) | dispara `Harvest`, `ItemGained` |
| `CraftingService` | `UnlockRecipe(p, id)` | `CraftRequest` | dispara `Crafted` |
| `LootService` | `Roll(nomeTabela)` | (ProximityPrompts) | dispara `ItemGained`, `Searched` |
| `MissionService` | — | `MissionAction` | escuta todos os eventos acima |

**Módulos de apoio** (`ServerScriptService/Server/Modules`):

- `ServerEvents`: `On(nome, cb)` e `Fire(nome, ...)`. Usa callbacks Lua, não BindableEvent, então tabelas passam por referência.
- `RateLimiter`: token bucket. `RateLimiter.new(porSegundo, rajada)` e `:Allow(player) -> boolean`.

**Limites de frequência em uso:**

| Onde | `RateLimiter.new(...)` |
|---|---|
| Inventário (ações) | 12/s, rajada 24 |
| Inventário (pegar item do chão) | 6/s, rajada 10 |
| Corrida (`SetSprint`) | 8/s, rajada 16 |
| Coleta | 2/s, rajada 4 |
| Crafting | 4/s, rajada 8 |
| Loot | 1/s, rajada 3 |
| Missões (ação) | 2/s, rajada 4 |
| Missões (interagir) | 2/s, rajada 3 |

---

## 4. Eventos internos (`ServerEvents`)

| Evento | Argumentos | Quem dispara |
|---|---|---|
| `Harvest` | `player, nodeType, qtd` | ResourceService |
| `ItemGained` | `player, itemId, qtd` | InventoryService (pegar do chão), ResourceService, LootService |
| `ItemUsed` | `player, itemId, category` | InventoryService |
| `Crafted` | `player, recipeId, resultId, qtd` | CraftingService |
| `Searched` | `player, containerId, lootTable` | LootService |
| `Interact` | `player, nome` (`"Drink"`, `"FillBottle"`, `"FillDirty"`) | InventoryService (fontes de água) |
| `InventorySorted` | `player` | InventoryService |

Hoje só o `MissionService` escuta esses eventos. Um serviço novo (ex.: `BuildingService`) deve **disparar** eventos aqui, em vez de chamar o `MissionService` direto. 📘 Previstos na Fase 4 (T-018): `BaseClaimed` e `Built`.

---

## 5. Remotes (`ReplicatedStorage/Remotes`)

Todos são `RemoteEvent`. Não há `RemoteFunction`.

| Remote | Direção | Argumentos (do cliente) | Dono no servidor |
|---|---|---|---|
| `Notify` | S→C | — (`text, kind`) | todos |
| `SetSprint` | C→S | `wants: boolean` | SurvivalService |
| `InventoryAction` | C→S | `action, a, b` (`Move`, `Split`, `Use`, `Drop`, `Sort`, `Refresh`) | InventoryService |
| `InventoryUpdate` | S→C | — | InventoryService |
| `CraftRequest` | C→S | `action, recipeId` | CraftingService |
| `CraftingState` | S→C | — | CraftingService |
| `LootState` | S→C | — (`cooldowns, serverTime`) | LootService |
| `MissionAction` | C→S | `action` (`Refresh`) | MissionService |
| `MissionUpdate` | S→C | — (`missions, event`) | MissionService |

**Checklist para todo Remote novo:** validar tipos (`typeof`), validar limites e IDs contra a config, validar distância quando houver objeto, passar pelo `RateLimiter` e nunca aceitar do cliente valores de recompensa, preço ou dano.

---

## 6. Contrato de tags e atributos (para o Integrante 2)

Os sistemas acham objetos **por tag** (`CollectionService`) e leem **atributos**. Mantendo isto, o visual pode mudar à vontade.

| Tag | Atributos obrigatórios | Opcionais | Lido por | No place hoje |
|---|---|---|---|---|
| `ResourceNode` | `NodeType` = `Tree` \| `Rock` \| `Scrap` \| `Bush` | — | ResourceService | 144 (Tree 120, Rock 13, Scrap 5, Bush 6) |
| `LootContainer` | `ContainerId` (único no mapa todo), `LootTable` = `House` \| `Car` \| `Shelter` \| `Campsite` | `PromptKey` | LootService, LootController | 8 |
| `CraftingStation` | `StationType` = `Workbench` \| `Campfire` | — | CraftingService, CraftingController | 2 (1 de cada) |
| `WaterSource` | — | — | InventoryService | 1 |
| `DirtyWaterSource` | — | — | InventoryService | 1 |
| `MissionInteract` | `InteractId` | `ActionText` | MissionService, MissionController | 1 (`M04_SupplyCrate`) |

**ContainerIds em uso (não reutilizar):** `R_Camp_Crate1`, `R_Camp_Crate2`, `R_Car_Glovebox`, `R_House1_Cabinet`, `R_House1_Table`, `R_House2_Cabinet`, `R_House2_Table`, `R_Shelter_Crate`.

**Atributos que os serviços criam em tempo de execução** (não colocar à mão):
- `ResourceNode`: `Charges`. As partes também recebem `BaseTransparency`.
- Item solto no chão: `Qty`.
- `Player`: `Credits`, `Level`, `XP`, `Hunger`, `Thirst`, `Energy`.

**Regras de prompts:**
- O prompt de missão usa a tecla **F**, `AlwaysShow`, alcance 8 (o servidor aceita até 12 studs) e segura por 1 s. O cliente só o mostra quando ele é o objetivo atual.
- Dois prompts com a mesma tecla muito próximos: um esconde o outro. Use `PromptKey` ou afaste os objetos.

**Regiões** não são peças: são caixas em `Configuration/Regions`. Hoje só existe `Refugio` (centro `0, 50, -40`, tamanho `560 × 200 × 560`).

---

## 7. Dados salvos (DataStore)

- **Store:** `OperacaoZero_PlayerData`. **Chave:** `Player_<UserId>`. **SchemaVersion:** `1`. (Valores em `Configuration/GameConfig.Data`.)
- Salva a cada **120 s**, ao sair e no `BindToClose`. Trava de sessão de **300 s**. Até **5** tentativas, com espera crescente.
- Sem DataStore disponível (Studio sem API), o jogador joga com dados temporários e **nada** sobrescreve o perfil real.
- A tabela `Migrations` está **vazia**: ainda não houve mudança de formato.

**Modelo padrão** (`newTemplate()` em `PlayerDataService`):

```lua
{
    SchemaVersion = 1,
    Credits = 50,              -- GameConfig.Economy.StartingCredits
    XP = 0, Level = 1,
    Skills = {},               -- Fase 5+
    Inventory = {},            -- ["1".."24"] = { Id, Qty }  (chaves texto)
    Survival = { Hunger = 100, Thirst = 100, Energy = 100 },
    Equipment = {},
    Base = { Owned = false, Structures = {} },   -- Fase 4
    Missions = { Completed = {}, Active = {} },  -- Completed[id] = os.time(); Active[id] = { Step, Progress }
    UnlockedRecipes = {},      -- [recipeId] = true
    LootCooldowns = {},        -- [ContainerId] = os.time() de liberação
    Vehicles = {}, Settings = {},
    Tutorial = { IntroDone = false, StarterKit = false },
    Stats = { FirstJoin, LastJoin, PlayTime },
}
```

**Regras:**
1. Só o `PlayerDataService` fala com o DataStore.
2. Campo novo: adicione ao `newTemplate()`; o `reconcile` preenche os perfis antigos.
3. Mudança de formato: suba `SchemaVersion` e escreva `Migrations[n]`.
4. 📘 Fase 4 (D-007): a base é salva ao sair e recriada ao entrar. 💡 Proposta do I3: guardar as estruturas numa store separada (`OperacaoZero_Bases`, chave `Base_<UserId>`), para não estourar 4 MB por chave. Hoje o save só tem `Base = { Owned, Structures }`. Precisa virar decisão no `DECISIONS.md` antes da T-013.

---

## 8. Conteúdo implementado (contado no place)

| Tipo | Qtd | IDs |
|---|---|---|
| Itens | 25 | Bandage, Battery, CannedBeans, CerealBar, Cloth, DirtyWater, DuctTape, ElectronicParts, EmptyBottle, Hatchet, MedKit, MetalSheet, Painkillers, Pickaxe, Plank, Rope, Scrap, SodaCan, Spear, Stone, SupplyBox, Torch, WaterBottle, WildBerries, Wood |
| Receitas | 10 | Bandage, BoiledWater, Hatchet, MedKit, MetalSheet, Pickaxe, Plank, Rope, Spear, Torch |
| Missões | 10 | M01 … M10 |
| Tabelas de loot | 4 | Campsite, Car, House, Shelter |

**Tipos de objetivo de missão** que o `MissionService` entende (para o I1 usar em `Configuration/Missions`):
`Interact`, `UseItem`, `Search`, `Harvest`, `Craft`, `Collect`, `Sort`, `Reach`, `Deliver`.
`Reach` e `Deliver` usam `Position` + `Radius` (padrão 12) e são checados 1×/s.
`Collect` = **"ter na mochila"** (D-037): o progresso é `CountItem` (o que o jogador tem agora, até `Count`). Se ele já tem tudo, o passo conclui na hora, e passos `Collect` seguidos concluem juntos. O item **não** é consumido. A checagem roda no `ItemGained` (imediata) e 1×/s (cobre itens fabricados e largados). Regra para o I1: antes de todo `Craft`, um `Collect` para cada ingrediente que os passos anteriores não garantem.
Um objetivo pode ter `GiveItem`. Um tipo novo exige código no `MissionService` (pedir ao I3).

---

## 9. Árvore do place (o que existe)

```text
ReplicatedStorage/
├── Configuration/  GameConfig, Regions, SurvivalConfig, InventoryConfig,
│                   ResourceConfig, LootConfig, Missions
├── CraftingRecipes/Recipes
├── ItemDefinitions/Items
├── Remotes/        (9 RemoteEvents, seção 5)
├── UITemplates/ItemSlot
├── Shared/         (vazia)
└── Modules/        (vazia)

ServerScriptService/Server/
├── ServerBootstrap
├── Modules/   RateLimiter, ServerEvents
└── Services/  PlayerData, Survival, Inventory, Resource, Crafting, Loot, Mission

ServerStorage/   ItemModels, BuildingModels, EnemyModels, VehicleModels, LootTemplates  (todas vazias)

StarterPlayer/
├── StarterCharacterScripts/Health   (vazio de propósito: desliga a regen padrão)
└── StarterPlayerScripts/Client/
    ├── ClientController
    └── Controllers/  HUD, Survival, Inventory, WindowManager, Crafting, Loot, Mission

StarterGui/   HUD, InventoryUI, CraftingUI, MissionUI

Workspace/
├── Map/Refugio/   Vegetacao (120 árvores), Sucata (4 pilhas), Arbustos (6),
│                  AbrigoInicial, BancadaSimples, Fogueira, FonteAgua,
│                  CasaAbandonada1, CasaAbandonada2, CarroAbandonado,
│                  EstradaVelha, AcampamentoAbandonado
└── Regions, ResourceNodes, LootLocations, NPCs, Enemies, PlayerBases  (todas vazias)
```

`workspace.StreamingEnabled = true`.

---

## 10. Diferenças entre o place e o Guia Mestre (03/12/2026)

| # | Guia Mestre diz | Place tem | Ação |
|---|---|---|---|
| 1 | "A vida usa a barra padrão do Roblox" (2.3) | O HUD **tem** uma barra própria de Saúde (`HUD/Survival/Health`, atualizada pelo `SurvivalController`), e nenhum script desliga a barra padrão (`CoreGuiType.Health` continua ligado no Play). | **D-014** decidiu esconder a barra padrão. Falta 1 linha no cliente (`SetCoreGuiEnabled(Health, false)`), prevista na T-030. |
| 2 | "~27 itens" (2.2) | **25** itens (a própria lista do guia soma 25). | Corrigir o guia (I1). |
| 3 | 4 pilhas de sucata | 4 modelos `PilhaDeSucata`, mas **5** nós com `NodeType = Scrap`. | Conferido: o 5º nó é o `CarroAbandonado`, que dá sucata (tecla E) e loot (tecla F, `PromptKey`). Está certo. |
| 4 | Fases 1–3 concluídas | Era `"0.1.0 (Fase 1 - Fundação)"`. | Resolvido (T-007, place v18): `GameConfig.Version = "0.3.0 (Fase 3 - Gameplay)"`. |
| 5 | Exemplo de serviço com `Init(services)` (4.3) | Os serviços não recebem `services`; usam `require` direto. | Corrigir o exemplo do guia. |
| 6 | Place "Local de NINEFILIX: 12032026_1" | O Studio mostra o place como "teste" (placeId `134578800128293`). | Confirmar que é o mesmo place. |
| 7 | Pastas de `ServerStorage` e `Workspace` marcadas como 📘 futuras | As pastas **já existem**, vazias. | Nenhuma: só registro. |

---

## 11. Notas técnicas para quem programa

- **Dano de queda (corrigido em 03/12/2026, T-005):** no servidor, a parada de uma queda chega espalhada em vários quadros por causa da interpolação da rede (ex.: `-123, -91, -42, -2`). O código antigo comparava só dois quadros seguidos e **nunca** aplicava dano. Agora o `SurvivalService` guarda o pico da queda (`state.FallPeak`) e aplica o dano quando a velocidade cai abaixo de 30% do pico. Medido: 8 studs = 0, 15 studs ≈ 4, 40 studs ≈ 64 de dano. Regra geral: **não confie em mudanças de 1 quadro na física de um personagem vista pelo servidor.**
- **Testes automatizados pela IA:** teleportar o personagem e logo em seguida mandar um Remote pode chegar ao servidor antes da nova posição. Espere ~1 s depois do teleporte.
- **Prompts com a mesma tecla:** só o mais próximo aparece, e `InputHoldBegin` em um prompt escondido não faz nada.
- **Orientação no celular (D-035):** `StarterGui.ScreenOrientation = LandscapeSensor`. O jogo fica sempre deitado e só vira entre os dois lados. Conferido no emulador (iPhone 17 Pro em pé → tela 750×381, `LandscapeRight`). Telas novas só precisam funcionar deitadas.
