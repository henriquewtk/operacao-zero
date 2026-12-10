# ARCHITECTURE.md — OPERAÇÃO ZERO

> **Dono:** Integrante 3 (Programação e Sistemas)
> **Conferido no place em:** 07/12/2026 (placeId `134578800128293`, modo Edit)
> **Fonte da verdade:** o place. Este arquivo descreve o que **existe**; o `GUIA_MESTRE` descreve o que foi **decidido**.
> Atualize este arquivo sempre que mudar um contrato (tag, atributo, Remote, API pública, formato do save).

---

## 1. Visão geral

- **48 scripts**: 1 `Script` de servidor, 1 `LocalScript` de cliente, 1 `Script` vazio (`Health`) e 45 `ModuleScript`s.
- **Servidor:** um único `Script` (`ServerBootstrap`) carrega 13 serviços em ordem. Primeiro chama `Init()` em todos, depois `Start()`.
- **Cliente:** um único `LocalScript` (`ClientController`) carrega 13 controladores em ordem e chama `Start()` em cada um. O `WindowManager`, o `WorldMarker` e o `TouchButtons` não estão no `LOAD_ORDER`: os outros controladores os usam via `require`.
- **Dados de design** (itens, receitas, loot, missões, números) ficam em ModuleScripts de `ReplicatedStorage`, separados da lógica.
- **Comunicação interna** entre serviços: hub `ServerEvents` (`On` / `Fire`).
- **Comunicação cliente ↔ servidor:** 16 `RemoteEvent`s, todos validados e com limite de frequência.

O código vive **só no place** (D-002, D-003). Os caminhos citados aqui são caminhos do Studio.

---

## 2. Ordem de carregamento

**Servidor** (`ServerScriptService/Server/ServerBootstrap`):

```text
PlayerDataService → SurvivalService → InventoryService → ResourceService
→ CraftingService → LootService → MissionService → BuildingService → StorageService
→ DayNightService → EnemyService → CombatService → DeathService   (T-030)
```

- Cada `require`, `Init` e `Start` roda em `pcall`. Um serviço com erro gera `warn` e **não derruba** os outros.
- Os serviços **não** recebem uma tabela `services` no `Init`. Cada um faz `require` direto dos módulos de que precisa (ex.: `MissionService` dá `require` em `PlayerDataService`, `InventoryService`, `CraftingService`).
  ⚠️ O exemplo da seção 4.3 do Guia Mestre (`ExemploService:Init(services)`) **não** reflete o código real.

**Cliente** (`StarterPlayerScripts/Client/ClientController`):

```text
HUDController → SurvivalController → InventoryController
→ CraftingController → LootController → MissionController → BuildingController → StorageController
→ AmbienteController → DayNightController → CombatController → EnemyController → DeathController
-- previstos (comentado): InputController, InteractionController, CameraController
```

- Cada `Start()` roda em `task.spawn` + `pcall`.

---

## 3. Serviços do servidor e APIs públicas

Use estas funções em vez de duplicar lógica.

| Serviço | Funções públicas | Remotes que escuta | Eventos internos |
|---|---|---|---|
| `PlayerDataService` | `GetData(p)`, `WaitForData(p, timeout)`, `AddCredits(p, n, reason)`, `SpendCredits(p, n, reason)`, `AddXP(p, n)`, `OnDataLoaded(cb)`, `IsPersistent()`, `GetBaseData(p)` (documento da base; `nil` = não carregou) | — | — |
| `SurvivalService` | `Apply(p, {Hunger, Thirst, Energy, Health})`, `GetStats(p)`, `SetSpeedMultiplier(p, fonte, mult)`, `SetResting(p, bool)` | `SetSprint` | — |
| `InventoryService` | `AddItem(p, id, qty, silent)`, `RemoveItem(p, id, qty, silent)`, `PutInSlot(p, slot, id, qty)` e `TakeFromSlot(p, slot, qty)` (um espaço exato; silenciosos; T-012), `CountItem(p, id)`, `CanAdd(p, id, qty)`, `Refresh(p)`, `SpawnWorldItem(id, qty, pos, opts)`, `GiveOrDrop(p, id, qty)`, `GetLivingRoot(p)` (o `HumanoidRootPart`, ou `nil` se morto; T-030) | `InventoryAction` | dispara `ItemGained`, `ItemUsed`, `InventorySorted`, `Interact`, `InventoryChanged`, `HoldItem` |
| `ResourceService` | — | (ProximityPrompts) | dispara `Harvest`, `ItemGained` |
| `CraftingService` | `UnlockRecipe(p, id)` | `CraftRequest` | dispara `Crafted` |
| `LootService` | `Roll(nomeTabela)` | (ProximityPrompts) | dispara `ItemGained`, `Searched` |
| `MissionService` | — | `MissionAction` | escuta todos os eventos acima |
| `BuildingService` | — (a base é salva no documento do `PlayerDataService`, T-013) | `BuildRequest` | dispara `BaseClaimed`, `Built` |
| `StorageService` | — (o baú fica no documento da base, T-012) | `StorageAction` | — |
| `DayNightService` | — (move o `Lighting.ClockTime`) | — | — |
| `EnemyService` | `FindTarget(root, alcance, frontDot)`, `Damage(criatura, n, p)` | — | — |
| `CombatService` | — | `Attack` | escuta `HoldItem` e `InventoryChanged` |
| `DeathService` | — (as sacolas ficam no perfil) | `DeathBagTake` | — |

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
| Construção | `BuildingConfig.PlacePerSecond` (4/s, rajada 4) |
| Baús | 12/s, rajada 24 |
| Golpe (`Attack`) | 4/s, rajada 8 (além da recarga da arma) |
| Pegar a sacola de morte | 4/s, rajada 8 |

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
| `BaseClaimed` | `player` | BuildingService (fincou a bandeira) |
| `Built` | `player, pieceId` | BuildingService (colocou uma peça) |
| `InventoryChanged` | `player` | InventoryService (a cada atualização da mochila) |
| `HoldItem` | `player, espaço, itemId` | InventoryService (usou um item com `Hold` na barra rápida) |

`InventoryChanged` e `HoldItem` são do `CombatService`; os outros, só o `MissionService` escuta. Um serviço novo deve **disparar** eventos aqui, em vez de chamar o `MissionService` direto. `BaseClaimed` e `Built` alimentam o objetivo `Build` (T-018).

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
| `BuildRequest` | C→S | `"Claim", ponto, rot` · `"Place", pieceId, ponto, rot` · `"Remove", uid` · `"Upgrade"` · `"Move"` · `"Refresh"` | BuildingService |
| `BuildState` | S→C | — (`{ Flag, Level, Pieces }`, `{ Stored = true, Level, Pieces }` para base guardada, ou `nil`) | BuildingService |
| `StorageAction` | C→S | `"Open", uid` · `"Close"` · `"Deposit", espaçoMochila, espaçoBaú?, metade?` · `"Withdraw", espaçoBaú, espaçoMochila?, metade?` · `"Move", de, para` · `"StoreAll"` | StorageService |
| `StorageUpdate` | S→C | — (`{ Uid, Slots }` do baú aberto, ou `nil` = fechou) | StorageService |
| `Attack` | C→S | nenhum (o servidor decide arma, alvo e dano) | CombatService |
| `DeathBagTake` | C→S | nenhum (pega as sacolas do próprio jogador ao alcance) | DeathService |
| `DeathBagUpdate` | S→C | — (lista de `{ Position, Until }`) | DeathService |

**Checklist para todo Remote novo:** validar tipos (`typeof`), validar limites e IDs contra a config, validar distância quando houver objeto, passar pelo `RateLimiter` e nunca aceitar do cliente valores de recompensa, preço ou dano. Se o pedido mexe em itens, exigir o jogador vivo (`InventoryService:GetLivingRoot`); senão dá para burlar a sacola de morte.

---

## 6. Contrato de tags e atributos (para quem mexe no mapa)

Os sistemas acham objetos **por tag** (`CollectionService`) e leem **atributos**. Mantendo isto, o visual pode mudar à vontade.

| Tag | Atributos obrigatórios | Opcionais | Lido por | No place hoje |
|---|---|---|---|---|
| `ResourceNode` | `NodeType` = `Tree` \| `Rock` \| `Scrap` \| `Bush` | — | ResourceService | 703 (Tree 611, Rock 58, Bush 29, Scrap 5) |
| `LootContainer` | `ContainerId` (único no mapa todo), `LootTable` = `House` \| `Car` \| `Shelter` \| `Campsite` \| `Cabin` \| `Supermarket` \| `Pharmacy` \| `Garage` \| `Workshop` \| `Warehouse` | `PromptKey` | LootService, LootController | 98 (House 35, Warehouse 14, Cabin 13, Campsite 12, Workshop 9, Pharmacy 4, Supermarket 4, Car 3, Garage 3, Shelter 1) |
| `CraftingStation` | `StationType` = `Workbench` \| `Campfire` | — | CraftingService, CraftingController | 2 (1 de cada) + as bancadas e fogueiras construídas (o BuildingService põe a tag) |
| `WaterSource` | — | — | InventoryService | 1 |
| `DirtyWaterSource` | — | — | InventoryService | 4 |
| `MissionInteract` | `InteractId` | `ActionText` | MissionService, MissionController | 1 (`M04_SupplyCrate`) |
| `EnemySpawn` | `EnemyType` = `Wolf` (uma chave de `EnemyConfig.Types`) | — | EnemyService (só ao iniciar) | 10 (`Workspace/Enemies/Areas`) |

**ContainerIds em uso (não reutilizar):** `R_Camp_Crate1`, `R_Camp_Crate2`, `R_Car_Glovebox`, `R_House1_Cabinet`, `R_House1_Table`, `R_House2_Cabinet`, `R_House2_Table`, `R_Shelter_Crate`; Floresta (T-025): `F_RiverCabin_Shelf`, `F_RiverCabin_Table`, `F_RadioCabin_Shelf`, `F_RadioCabin_Table`, `F_CampNE_Crate1`, `F_CampNE_Crate2`, `F_CampSW_Crate1`, `F_CampSW_Crate2`, `F_Park_Booth`, `F_Park_Crate`; Cidade (T-025): `C_Gas_Shelf`, `C_Market_Shelf1`, `C_Market_Shelf2`, `C_Market_Shelf3`, `C_Pharmacy_Counter`, `C_Pharmacy_Back`, `C_HouseN1_Cabinet`, `C_HouseN2_Table`, `C_HouseS1_Cabinet`, `C_HouseS2_Table`, `C_HouseS3_Cabinet`, `C_LeoHouse_Wardrobe`, `C_Clothes_Counter`, `C_Garage_Bench`, `C_Garage_Toolbox`, `C_AptN_Boxes`, `C_AptS_Locker`, `C_PoliceCar_Trunk`, `C_StreetCar_Glovebox`; Zona Industrial (T-025): `I_Factory_Bench1`, `I_Factory_Bench2`, `I_Factory_Office`, `I_Warehouse_Rack1`, `I_Warehouse_Rack2`, `I_Warehouse_Rack3`, `I_Workshop_Bench`, `I_Workshop_Cabinet`, `I_WaterPlant_Locker`; mapa ampliado (T-042): `N_WaterfallCave_Crate`, `N_Mine_Crate1`, `N_Mine_Crate2`, `N_WestCave_Backpack`, `N_RangerHouse_1`, `N_RangerHouse_2`, `N_Pier_Tackle`, `N_FishVillage1_1` a `N_FishVillage3_2`, `N_Lighthouse_1`, `N_Lighthouse_2`, `N_Ship_Crate`, `N_Ship_Bridge`, `N_Farm_Barn_Bench`, `N_Farm_Barn_Crate`, `N_Farm_House_1`, `N_Farm_House_2`, `N_PostoMilitar_1` a `_6`, `N_EstacaoPico_1` e `_2`, `N_TorreRadio_1`, `N_AbrigoMontanhista_1` e `_2`, `N_Pedreira_1` a `_3`, `N_TorreVigia_1`, `N_Vilarejo_1` a `_9`, `N_Igreja_1` e `_2`, `N_Palafitas_1` a `_5`. `ServerStorage/GeradorTerreno` tem o relevo; a margem do lago segura a água no nível 26.

**Atributos que os serviços criam em tempo de execução** (não colocar à mão):
- `ResourceNode`: `Charges`. As partes também recebem `BaseTransparency`.
- Item solto no chão: `Qty`.
- `Player`: `Credits`, `Level`, `XP`, `Hunger`, `Thirst`, `Energy`, `HeldSlot` (espaço do item na mão).
- Criatura: `BiteAt` (muda a cada mordida).

**Regras de prompts:**
- O prompt de missão usa a tecla **F**, `AlwaysShow`, alcance 8 (o servidor aceita até 12 studs) e segura por 1 s. O cliente só o mostra quando ele é o objetivo atual.
- Dois prompts com a mesma tecla muito próximos: um esconde o outro. Use `PromptKey` ou afaste os objetos.
- Prompts dentro de `Workspace/PlayerBases` com atributo `Owner` diferente do jogador ficam **escondidos no cliente** (só o dono vê os da própria base). O servidor confere de novo. Na bandeira: **E** "Melhorar base" e **F** "Mudar base de lugar" (`UIOffset` 72), como na fonte de água, com alcance **6**. No baú: **E** "Abrir baú" (`OpenChestPrompt`), alcance 10. Na porta e no portão: **E** "Abrir"/"Fechar" (`DoorPrompt`). Na cama: **E** "Descansar" (`RestPrompt`). Os dois com alcance 10. A bandeira tem alcance menor porque, com a mesma tecla, o Roblox mostra o prompt mais no centro da tela, e a bandeira vencia o baú perto dela.

**Regiões** não são peças: são caixas em `Configuration/Regions`. Hoje só existe `Refugio` (centro `0, 50, -40`, tamanho `560 × 200 × 560`). `Regions.IsSafe(posição, margem)` diz se o ponto está numa região com `Danger = "Seguro"` ou perto dela, em qualquer altura (T-030).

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
    Base = { Owned = false, Level = 0 },         -- Fase 4: só o resumo (D-036); perfis antigos ainda têm Structures = {} vazio
    Missions = { Completed = {}, Active = {} },  -- Completed[id] = os.time(); Active[id] = { Step, Progress }
    UnlockedRecipes = {},      -- [recipeId] = true
    LootCooldowns = {},        -- [ContainerId] = os.time() de liberação
    DeathBags = {},            -- T-030: lista de { X, Y, Z, Until = os.time() em que some, Items = { ["7".."24"] = { Id, Qty } } }
    Vehicles = {}, Settings = {},
    Tutorial = { IntroDone = false, StarterKit = false },
    Stats = { FirstJoin, LastJoin, PlayTime },
}
```

**Regras:**
1. Só o `PlayerDataService` fala com o DataStore.
2. Campo novo: adicione ao `newTemplate()`; o `reconcile` preenche os perfis antigos.
3. Mudança de formato: suba `SchemaVersion` e escreva `Migrations[n]`.
4. Bases (D-036, T-013): store `OperacaoZero_Bases`, chave `Base_<UserId>` (nomes em `GameConfig.Data.BaseStoreName`/`BaseKeyPrefix`). O `PlayerDataService` carrega a base logo depois do perfil (antes do `OnDataLoaded`) e a salva junto com ele: autosave, ao sair e no `BindToClose`, com a mesma trava de sessão (`lockAndLoad`/`writeLocked`). Se a base não carregar, `GetBaseData` devolve `nil` e o `BuildingService` recusa os pedidos, para nunca sobrescrever a base real. Sem DataStore (Studio sem API), a base é temporária.

**Documento da base** (`newBaseTemplate()` em `PlayerDataService`; quem escreve é o `BuildingService`):

```lua
{
    SchemaVersion = 1,
    Level = 0,            -- 0 = sem base
    Flag = { X, Y, Z, R }, -- bandeira no mundo (R = giro em passos de 90°); nil com Level >= 1 = base guardada
    Pieces = { ["uid"] = { Id, X, Y, Z, R, T, F } }, -- posição e giro relativos à bandeira; T = hora da colocação (regra dos 60 s); F = OnFloor
    NextUid = 1,
    Permissions = {},     -- Fase 6 (D-008)
    MovedAt = 0,          -- os.time() da última mudança de lugar (espera de 10 min)
    Chests = { ["uid"] = { ["1".."12"] = { Id, Qty } } }, -- T-012: conteúdo de cada baú (uid da peça), mesmo formato da mochila
}
```

---

## 8. Conteúdo implementado (contado no place)

| Tipo | Qtd | IDs |
|---|---|---|
| Itens | 30 | T-030: CookedMeat, Crowbar, Leather, RawMeat; BaseFlag (T-011), Bandage, Battery, CannedBeans, CerealBar, Cloth, DirtyWater, DuctTape, ElectronicParts, EmptyBottle, Hatchet, MedKit, MetalSheet, Painkillers, Pickaxe, Plank, Rope, Scrap, SodaCan, Spear, Stone, SupplyBox, Torch, WaterBottle, WildBerries, Wood |
| Receitas | 12 | CookedMeat (T-030), BaseFlag (T-011), Bandage, BoiledWater, Hatchet, MedKit, MetalSheet, Pickaxe, Plank, Rope, Spear, Torch |
| Missões | 11 | M01 … M11 |
| Tabelas de loot | 10 | Cabin, Campsite, Car, Garage, House, Pharmacy, Shelter, Supermarket, Warehouse, Workshop |

**Tipos de objetivo de missão** que o `MissionService` entende (para o I1 usar em `Configuration/Missions`):
`Interact`, `UseItem`, `Search`, `Harvest`, `Craft`, `Collect`, `Sort`, `Reach`, `Deliver`, `Build`.
`Build` (T-018): `Target = "Flag"` conta o evento `BaseClaimed` e conclui na hora se a base do jogador já está no mapa, porque uma segunda bandeira seria recusada. **Quem já tem base pula os passos antes dele (T-040, D-038 item 11):** se o jogador tem base, no mapa ou guardada (documento da base com `Level >= 1`), e a missão está num passo anterior ao `Build Flag`, o laço de 1 s leva direto a esse passo. Com a base no mapa ele conclui na mesma hora; com a base guardada, espera o jogador fincar a bandeira (o `BaseClaimed` vale também para a base guardada). Na M11, os passos 1 a 4 são pulados. Vale também para perfis que já estavam no meio da missão. Com `Target = Id da peça` ou `Targets = { Ids }` (qualquer um), conta o evento `Built`, só para peças colocadas **depois** que o passo começou.
`Reach` e `Deliver` usam `Position` + `Radius` (padrão 12) e são checados 1×/s.
`Collect` = **"ter na mochila"** (D-037): o progresso é `CountItem` (o que o jogador tem agora, até `Count`). Se ele já tem tudo, o passo conclui na hora, e passos `Collect` seguidos concluem juntos. O item **não** é consumido. A checagem roda no `ItemGained` (imediata) e 1×/s (cobre itens fabricados e largados). Regra para o I1: antes de todo `Craft`, um `Collect` para cada ingrediente que os passos anteriores não garantem.
Um objetivo pode ter `GiveItem`. Um tipo novo exige código no `MissionService` (pedir ao I3).

---

## 9. Árvore do place (o que existe)

```text
ReplicatedStorage/
├── Configuration/  GameConfig, Regions, SurvivalConfig, InventoryConfig,
│                   ResourceConfig, LootConfig, Missions, BuildingConfig, WorldConfig (T-035),
│                   CombatConfig, EnemyConfig (T-030)
├── CraftingRecipes/Recipes
├── ItemDefinitions/Items
├── Remotes/        (16 RemoteEvents, seção 5)
├── UITemplates/ItemSlot
├── Shared/         (vazia)
├── Models/DeathBag (sacola de morte, T-030)
└── Modules/        BuildingRules

ServerScriptService/Server/
├── ServerBootstrap
├── Modules/   RateLimiter, ServerEvents
└── Services/  PlayerData, Survival, Inventory, Resource, Crafting, Loot, Mission, Building, Storage,
               DayNight, Enemy, Combat, Death

ServerStorage/   BuildingModels (12 modelos, T-010); ItemModels (5 Tools) e EnemyModels (Wolf_TEMP), T-030;
                 VehicleModels, LootTemplates  (vazias)

StarterPlayer/
├── StarterCharacterScripts/Health   (vazio de propósito: desliga a regen padrão)
└── StarterPlayerScripts/Client/
    ├── ClientController
    └── Controllers/  HUD, Survival, Inventory, WindowManager, Crafting, Loot, Mission, Building, Storage,
                      Ambiente, DayNight, Combat, Enemy, Death, WorldMarker, TouchButtons

StarterGui/   HUD, InventoryUI, CraftingUI, MissionUI, BuildingUI, TouchButtons (T-030),
              DialogueUI, ShopUI, MapUI   (só o visual, sem script ainda: T-035, seção 13)

Workspace/
├── Map/Refugio/   Vegetacao (120 árvores, agora pinheiros com a copa PinheiroCopa, T-008), Sucata (4 pilhas), Arbustos (6),
│                  AbrigoInicial, BancadaSimples, Fogueira, FonteAgua,
│                  CasaAbandonada1, CasaAbandonada2, CarroAbandonado,
│                  EstradaVelha, AcampamentoAbandonado, DetalhesRefugio (lâmpadas acesas com PointLight, varal, horta)
├── Map/Floresta/  Arvores (491 "Pinheiro", tag ResourceNode, NodeType=Tree, PrimaryPart=Tronco),
│                  Rochas (45, NodeType=Rock), Arbustos (23), PonteDoRio, Locais: CabanaDoRio,
│                  CabanaDaAntena, AcampamentoNordeste, AcampamentoSudoeste, PlacaFlorestal,
│                  PontoRio1-3 (DirtyWaterSource), ViadutoQuebrado, ParqueAbandonado   (I1, T-025, place v36);
│                  os dois com uma pasta Abandono (T-045, place v80): concreto sujo, ferragens, carros enferrujados,
│                  barreiras, entulho, hera, chão seco, gôndolas caídas, placa "NÃO FIQUE AQUI À NOITE" e Ambiente com sons,
│                  Vida (T-045, place v78): Arvores (1.100: 784 "Pinheiro" e 316 "ArvoreFolhas", ResourceNode),
│                  Vegetacao (arbustos, samambaias, capim, flores nas 4 clareiras, troncos e pedras com musgo),
│                  Ambiente (névoa no chão, vaga-lumes no rio e nas clareiras, sons de mata e de rio)
├── Map/Cidade/    Locais: PostoDeCombustivel, Supermercado, Farmacia (DOC_04), Garagem, CasaDoLeo (DOC_06),
│                  LojaDeRoupas, 6 casas, PredioNorte, PredioSul, PredioAlto (marco), Carros (Viatura com DOC_05),
│                  Rua (postes, varais de lâmpadas, entulho)   (I1, T-025, place v37)
├── Map/Novo/       mapa ampliado (D-042, T-042): LagoDoVale (Cachoeira com gruta, CasaDoGuarda, CaisDePesca, CanoaVirada e `Vida`: `Arvores` com 754 árvores que dão para cortar (374 de folhas e salgueiros, 380 pinheiros), `Vegetacao`, `Margem` com taboas, `Agua` com vitórias-régias e `Ambiente` com névoa, spray da cachoeira, vaga-lumes e sons, T-045), SerraDoNorte (MinaVelha, EstacaoNoPico, TorreDeRadio, AbrigoDeMontanhista), FlorestaOeste (GrutaDoOeste, PostoMilitar),
│                  Litoral (VilaDePescadores, Farol, NavioEncalhado), PlanaltoLeste (FazendaAbandonada, Pedreira, TorreDeVigia), ColinasDoSul (Vilarejo com Igreja e poço), Pantano (Palafitas, BarcoAfundado),
│                  Natureza (Arvores: pinheiros com tag ResourceNode; Rochas: tag ResourceNode, NodeType=Rock), LimitesDoMapa (paredes invisíveis)
├── Map/ZonaIndustrial/  CercaIsolamento, Locais: PortaoArrombado, Fabrica (DOC_07, chaminés), Armazem, Oficina,
│                  CentralDeAgua (tanques, tubo até o rio, sala de controle com DOC_08, máscaras), Patio   (I1, T-025, place v39)
├── Terrain        mapa inteiro x −2120..1880, z −2000..2000 (D-042), gerado por ServerStorage/GeradorTerreno; a área antiga (x −1240..1000, z −560..480) manteve rio, estrada e trilha; estradas novas (T-042, place v73): asfalto da Cidade até a fazenda; terra até a pedreira, a torre de vigia, o vilarejo, o litoral (vila, farol e navio), o posto militar, a Gruta do Oeste e as palafitas; trilhas até a estação no pico, o abrigo de montanhista e a torre de rádio
├── Enemies/Areas  (10 partes AreaDeLobos1..10, tag EnemySpawn; as criaturas vivas ficam em Enemies, T-030)
└── Regions, ResourceNodes, LootLocations, NPCs, PlayerBases  (todas vazias)
```

`workspace.StreamingEnabled = true`.

`ServerStorage/MundoModelos`: malhas geradas no Studio (T-041). `PinheiroCopa` (copa das árvores da Floresta), `Carro`, `BombaCombustivel`, `Tambor`, `Gondola`, `Armario`, `Mesa`, `PrateleiraMercado`, `Bancada`, `TanqueAgua` (usados no tamanho natural, repetidos lado a lado quando o móvel é largo). Abandono (D-044, T-045): `BarreiraConcreto`, `Entulho`, `BancoQuebrado`, `ArbustoSeco` (sem textura, cor marrom), `UrsoVelho`, `LixeiraTombada`; `CarroFerrugemModelo` e `HeraModelo` são modelos feitos de peças (carro enferrujado e cipós pendurados). Natureza viva (D-044, T-045): `ArvoreFolhas`, `Salgueiro`, `Taboas`, `TroncoMusgo`, `Samambaia`, `Capim`, `Flores`, `PedraMusgo`, `Arbusto`, `VitoriaRegia`. As árvores de folhas e os salgueiros são modelos com a tag `ResourceNode` (`NodeType` = `Tree`): `Tronco` é um toco curto escondido dentro da malha, que aparece quando a `Copa` some ao esgotar; `Colisor` é um cilindro invisível. As peças pequenas não têm colisão nem sombra. `MaterialService/AssistantMaterials`: materiais gerados para as fachadas, `OZ_FachadaReboco` (base Plaster, prédios da Cidade), `OZ_ConcretoSujo` (base Concrete, Zona Industrial e prédio alto) e `OZ_ChapaOndulada` (base CorrodedMetal, armazém). Para usar, coloque `Material` = base e `MaterialVariant` = nome. Nos carros com loot, a `Carroceria` (com a tag) virou caixa invisível de colisão e a malha `Modelo` vai junto. Nos móveis com loot é igual: a peça com a tag fica invisível e as malhas `<Nome>_Modelo` ficam no mesmo lugar. `ServerStorage/Backup_Iluminacao_2026-12-04`: valores de iluminação de antes da D-041. `ServerStorage/Backup_UI_T014_2026-12-04`: `BuildingUI` e `ChestPanel` como eram antes da T-014.  `ServerStorage/Backup_UI_T038_2026-12-04`: HUD e as 4 janelas como eram antes da T-038. `ServerStorage/Backup_UI_T035_2026-12-04`: HUD e iluminação (`Lighting`: cópia dos efeitos e os valores do serviço como atributos) como eram antes da T-035.

---

## 10. Diferenças entre o place e o Guia Mestre (03/12/2026)

| # | Guia Mestre diz | Place tem | Ação |
|---|---|---|---|
| 1 | "A vida usa a barra padrão do Roblox" (2.3) | O HUD tem uma barra própria de Saúde (`HUD/Survival/Health`). | Resolvido (D-014, T-030): o `SurvivalController` esconde a barra padrão. Corrigir o guia (I1). |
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
- **Alvos de toque no celular (T-038):** meta de **44 px na tela** para tudo que se toca.
  - **Escala das janelas:** use `WindowManager.ScreenScale(w, h, touchH)` em vez de calcular o `UIScale` na mão. No PC continua a conta antiga (0,5 a 1,2). No celular (toque sem mouse), usa a altura útil (sem a barra do topo, `GuiService:GetGuiInset()`) e margens pequenas; `touchH` é a altura que a janela ocupa no celular, se for diferente.
  - **Escala do HUD no celular:** `altura útil / 400`, entre 0,8 e 1,1 (no PC continua `lado menor / 720`).
  - **Tamanhos antes do `UIScale`:** botões e linhas de lista com **52** de altura. O X de fechar é uma área de toque de 52 × 52 no canto da janela (transparente, sem texto) e o visual fica no filho decorativo `Close.Box`.
  - **HUD:** os 4 botões (Mochila, Fabricar, Missões, Construir) ficam numa grade 2 × 2 de 110 × 54 no canto direito, e o `MissionTracker` fica logo abaixo, em `{1,-12},{0,186}`. **No celular (T-030)** o `MissionTracker` vai para a esquerda, em `{0,12},{0,186}`, embaixo das barras, e mostra só o objetivo atual, para abrir espaço aos botões Atacar e Correr.
  - Conta de referência: celular 750 × 381 (o emulador do iPhone 17 Pro) com a barra do topo de 36 a 58 → todos os botões ficam entre ~42 e ~49 px.
  - Cópia de antes: `ServerStorage/Backup_UI_T038_2026-12-04` (HUD, InventoryUI, CraftingUI, MissionUI e BuildingUI).
- **Nomes de elementos de interface:** não use nomes que já são métodos de `Instance` (`Remove`, `Destroy`, `Clone`, `Name`...). `Tabs.Remove` devolve a função `Instance:Remove`, não o botão. Por isso as abas da construção se chamam `BuildTab` e `RemoveTab`.
- **Chaves com `math.round`:** `math.round(-0.3)` dá `-0`, e `tostring(-0)` é `"-0"`, uma chave diferente de `"0"`. Monte chaves com `string.format("%d", n)`.
- **Prévias finas somem na grama alta do terreno.** Use peças de pelo menos 1 stud de altura e um `Highlight` com `DepthMode = AlwaysOnTop`.
- **`RemoveItem(..., true)` (silencioso) não atualiza a mochila no cliente.** Depois de tirar itens assim, chame `InventoryService:Refresh(p)` uma vez (ou dê um `AddItem` não silencioso, como o crafting faz). Na T-011 a construção esquecia isso; corrigido na T-013.

---

## 12. Construção (Fase 4, T-011, T-012, T-013 e T-019)

**Arquivos:**

| Onde | O quê |
|---|---|
| `ReplicatedStorage/Configuration/BuildingConfig` | Todos os números da spec (grade, distâncias, níveis, 11 peças com custo, tamanho, nível e encaixe). **O I1 ajusta aqui.** |
| `ReplicatedStorage/Modules/BuildingRules` | Regras compartilhadas: encaixe na grade, apoio, lote, sobreposição, reembolso. O servidor valida com elas e o cliente usa as mesmas para a prévia verde/vermelha. |
| `ServerScriptService/Server/Services/BuildingService` | Pedidos `Claim`, `Place`, `Remove`, `Upgrade` e `Move`; tudo validado no servidor. Grava a base no documento salvo a cada mudança e a recria quando o dono entra. |
| `StarterPlayerScripts/Client/Controllers/AmbienteController` | Vida do mundo, só no cliente (D-044). Para cada região em `ZONES` (hoje Lago do Vale, Floresta e Parque), lê a pasta `Ambiente` do mapa: liga os emissores `VagaLumes` à noite, muda a taxa da `Nevoa` a partir do atributo `BaseRate` (×2,5 ao amanhecer, ×1,7 à noite), troca o volume dos sons `Passaros` (dia) e `Noite` (grilos e sapos), faz a textura da cachoeira correr solta até 8 borboletas perto do jogador de dia (pasta local `workspace.AmbienteLocal`) e toca os sons `Rangido` de vez em quando, com o jogador perto. Não mexe na iluminação (T-030). |
| `StarterPlayerScripts/Client/Controllers/BuildingController` | Menu (tecla **G** ou botão "Construir"), prévia, rotação (**R**), colocar (clique), cancelar (**X** ou botão direito), remover (**Z**, com confirmação). No celular, a mira é o centro da tela e há os botões Girar/Colocar/Cancelar. |
| `StarterGui/BuildingUI` + `HUD/BuildButton` | Visual da T-014 (estilo abaixo), place v49. Quem mexer no visual mantém **os nomes** abaixo. |

**Grade e lote:** a bandeira fica no centro de uma célula de 8 studs, que é o centro do lote. O nível 1 (40 × 40) tem 5 × 5 células. As fundações ficam todas na altura do chão da bandeira (1 stud de altura). As paredes ficam nas bordas das células, os telhados 8 studs acima das fundações e os móveis livres sobre as fundações. Cerca e fogueira ficam no chão.

**Distância de POI:** medida da **caixa** do modelo (`BuildingConfig.POIs`, por nome em `Map/Refugio`) até a borda do lote. A spec diz "do centro do POI"; para a estrada, que tem 220 studs, o centro deixaria construir em cima dela.

**No mapa:** `Workspace/PlayerBases/<UserId>` (Folder) tem os atributos `Owner`, `PlotCenter`, `PlotSize` e `Level`, com:
- `Flag`: Model; as partes têm o atributo `IsFlag` e não bloqueiam peças. No `Pole` ficam os prompts `UpgradePrompt` (só enquanto existe nível seguinte) e `MovePrompt`, com os atributos `BuildAction` e `Owner`. O cliente abre a confirmação (`BuildingUI.Confirm`) e manda `"Upgrade"` ou `"Move"`;
- `Pieces/<peça>`: cada peça tem os atributos `PieceUid`, `PieceId` e `Owner`. A bancada e a fogueira ganham a tag `CraftingStation`.

**Modelos das peças (T-010/T-016, I3 desde a D-039):** o serviço usa `ServerStorage/BuildingModels/<Id>` (ex.: `Wall`), com `PivotTo` no **centro** da caixa da peça, e `BuildingModels/Flag` para a bandeira, com `PivotTo` em `base.Flag` (pé do mastro). Desde a T-016 não existe mais visual `_TEMP`. Se um modelo faltar, o Output mostra `[Building] Falta o modelo ...` e a peça vira um bloco simples do tamanho da caixa (a bandeira vira só o mastro `Pole`), para a base não quebrar nem perder nada. O modelo precisa ter o pivô no centro, o comprimento no eixo X local e o tamanho de `BuildingConfig.Pieces[Id].Size`. **`DoorWall` e `Gate`** precisam de uma parte chamada **`Door`** (a folha que abre). Na **`Bed`**, um `Seat` é opcional: sem ele, o serviço cria um invisível em cima da cama.

**Nomes da interface (contrato para a T-014):**
`BuildingUI.Window.{Header.Close, Tabs.BuildTab, Tabs.RemoveTab, Status, List.RowTemplate.{PieceName, Cost}}`, `BuildingUI.ActionBar.{Reason, Hint, Buttons.{Rotate, Place, Cancel}}`, `BuildingUI.Confirm.{Text, Yes, No}`, `HUD.BuildButton`.

**Estilo das telas (T-014):** é a base para as próximas telas (T-035, T-038). Painéis retos, sem canto arredondado, em carvão `#1b1d1c` com borda fina `#4a4e4a` e um `UIGradient` leve. O cabeçalho é `#0f100f`, com título em **Oswald Bold** maiúsculo. O texto corrido usa **BuilderSans**. Aba ativa: texto claro com sublinhado âmbar; aba inativa: texto cinza. Botão principal em âmbar `#ffb067` com texto escuro, botão de perigo em `#b8402e` e os demais em `#262927` com borda. O custo das peças fica em `#d9a66a`. Botões de toque com 52 de altura (antes do `UIScale`; T-038, ver seção 11). As cores seguem a paleta da D-041 (GDD 5.1b).
Partes só decorativas, que nenhum script usa e podem mudar à vontade: `Window.HeaderLine`, `Window.TabsLine`, `Tabs.BuildTab.Underline`, `RowTemplate.Accent`, `Confirm.TopLine`, `ChestPanel.TitleLine` e `ChestPanel.TitleAccent`. A cor de `ChestPanel.Half` é trocada pelo `StorageController` (ligado/desligado).
Cópia do visual anterior: `ServerStorage/Backup_UI_T014_2026-12-04`.

**Formato da base na memória** (o mesmo enviado em `BuildState`): `{ Flag = CFrame, Level, Pieces = { [uid] = { Id, CFrame, PlacedAt, OnFloor } } }`. A base guardada é `{ Stored = true, Level, Pieces }`, com as peças no formato salvo. O documento salvo está na seção 7.

**Salvar, voltar e guardar (T-013, D-007):**
- Cada mudança (fincar, colocar, remover, melhorar) regrava o documento. O `PlayerDataService` salva o documento no autosave, ao sair e no `BindToClose`. Ao sair, a pasta da base some do mapa.
- **Ao entrar:** se o lugar salvo passa no `Rules.CheckClaim` (outros lotes, POIs, região, chão) e no `Rules.CheckPieces` (nenhuma peça em cima de árvore, rocha ou objeto do mapa; T-043. Jogadores, itens no chão e criaturas não contam), a base volta igual. Se não passa, fica **guardada** e o jogador recebe "Sua base está guardada. Escolha um novo local".
- **Base guardada:** o menu mostra só "Fincar bandeira (base guardada)", sem gastar outra bandeira. A prévia usa o lote do nível da base e fica vermelha se alguma peça bater em algo (`Rules.CheckPieces`, T-043); o servidor confere de novo ao fincar. Ao colocar uma peça nova, itens no chão e criaturas (`Workspace/Enemies`) também não contam (`Rules.CheckOverlap`, place v108). A base inteira volta onde a bandeira for fincada, **girada junto com a bandeira** (R).
- **Cerca e fogueira no chão:** na volta, a altura é recalculada pelo terreno do lugar novo. As outras peças mantêm a altura relativa à bandeira.
- **Mudar de lugar** (prompt F na bandeira): grátis, com espera de `BuildingConfig.MoveCooldown` (600 s) entre mudanças. A primeira mudança é livre. A base fica guardada, e o documento fica sem `Flag`; se o jogador sair assim, continua guardada.
- **Melhorar** (prompt E na bandeira): primeiro confere o lote maior com `Rules.CheckClaim`; se falhar, mostra "Sem espaço para expandir aqui. Mude a base de lugar.". Depois confere os materiais e os créditos, cobra tudo sem pausa e atualiza `PlotSize`/`Level` na pasta. No nível máximo, o `UpgradePrompt` some.
- Peça com `Id` que não existe mais na config: aviso no Output, e ela sai do documento. **Não mude os `Id` das peças.**

**Baús (T-012):**
- **Abrir:** prompt E no baú, só para o dono. O servidor só procura o baú na pasta da base do próprio jogador (`PieceUid`, `PieceId == "Chest"`) e confere a distância (`BuildingConfig.ChestDistance`, 12 studs) em **todo** pedido. Longe, baú removido ou base guardada: o servidor manda `nil` e o cliente fecha.
- **Mover itens:** com o baú aberto, clicar num espaço da mochila guarda a pilha, e clicar num espaço do baú pega a pilha de volta. Arrastar põe no espaço exato; se ele estiver ocupado por outro item, vai para onde couber. "Mover metade" (botão) vale para clique e arrasto. "Guardar tudo" guarda a mochila inteira, **menos a barra rápida**. Arrastar dentro do baú move ou junta pilhas.
- **Limites:** 12 espaços (`BuildingConfig.ChestSlots`), o mesmo `MaxStack` da mochila e sem limite de peso no baú. Ao tirar, vale o peso da mochila. Mensagens: "Baú cheio.", "Mochila cheia." e "Baú cheio: parte dos itens ficou na mochila.".
- **Salvar:** o conteúdo fica em `Chests[uid]` no documento da base (seção 7) e é salvo junto com ela. Mudar a base de lugar mantém os baús; fincar uma base **nova** zera `Chests`.
- **Remover:** o `BuildingService` recusa com "Esvazie o baú antes de remover." enquanto houver itens. Removido vazio, `Chests[uid]` sai do documento.
- **Cliente:** o `StorageController` monta 12 `ItemSlot` (atributo `ChestSlot`) em `InventoryUI.Window.ChestPanel.Grid` e abre a janela da mochila com o painel no lugar de `Details`. Ele usa o que o `InventoryController` exporta: `PaintStack(botão, pilha)`, `HookDrag(botão, podeArrastar, aoSoltar, aoClicar)`, `SlotAt(posição)` e `SetTransfer({ Click, Drop } ou nil)`. Com um `SetTransfer` ativo, clique e arrasto para fora da mochila vão para o baú. **Arrasto por toque (T-037, place v110 a v112):** no toque, o movimento e o fim vêm de `UserInputService.TouchMoved` e `TouchEnded`, aceitos só a menos de 150 px do último ponto do arrasto (o dedo do joystick não conta). Não se usa o `InputObject` do toque nem o `InputEnded` do botão: no iPhone o botão recebe `InputEnded` quando o dedo sai dele, e o objeto pode mudar no meio do arrasto. Um `InputBegan` em outro espaço enquanto o dedo se move (há menos de 0,3 s) é ignorado; fora disso, cancela o arrasto que sobrou. Soltar sem ter arrastado só conta como toque se o dedo andou menos de 30 px. Fechar a mochila cancela o arrasto, e um `Heartbeat` apaga da `DragLayer` todo ícone que não seja o do arrasto atual. O mouse usa `InputChanged` e `InputEnded`. Com `GameConfig.DebugDrag = true`, a `DragLayer` mostra um registro dos toques recebidos (diagnóstico; fica `false`). Testado no iPhone 13 Pro Max no place v111. O rodapé da mochila mostra `GameConfig.Version` (0.4.4).
- **Nomes da interface (visual na T-014):** `InventoryUI.Window.ChestPanel.{Title, Grid, StoreAll, Half}`. `Grid` tem um `UIGridLayout`, e os espaços `Chest1..Chest12` são criados pelo código.

**Porta, portão e cama (T-019):**
- **Porta e portão:** o prompt "Abrir"/"Fechar" fica na parte `Door`. Nos modelos `DoorWall` e `Gate`, é a folha `Door`; num bloco simples (modelo faltando), é a peça inteira. Só o dono aciona, e o servidor confere quem acionou e a distância (12 studs). O servidor guarda o atributo `Open` e **nunca** tira a colisão. Quem tira é o `BuildingController`, só no cliente do dono, com `CanCollide = false` e `LocalTransparencyModifier = 0.7`. A física do personagem roda no cliente de cada jogador, então o dono atravessa e, para os outros, a porta continua sólida e fechada. O estado não é salvo: ao voltar, tudo começa fechado.
- **Cama:** "Descansar" senta o dono no `Seat` da cama (o `CanTouch` desligado impede outros de sentar encostando). Enquanto ele está sentado, vale `SurvivalService:SetResting(true)`, com energia 3× mais rápida (`SurvivalConfig.EnergyRestMultiplier`). Pular, morrer ou remover a cama desliga.
- **Renascer:** depois de morrer, o dono reaparece em cima da cama de maior uid, a última colocada (GDD 4.4). Sem cama, ou com a base guardada, reaparece no abrigo (`SpawnRefugio`). Ao entrar no jogo, o ponto de partida continua sendo o abrigo.

**Modelos das peças (T-010, place v52):** os 11 modelos e a `Flag` existem em `ServerStorage/BuildingModels`, feitos só de partes (low-poly, paleta da D-041), sem scripts.
- Cada peça tem `PrimaryPart` com `PivotOffset` no centro da caixa. As partes com colisão ocupam exatamente `BuildingConfig.Pieces[Id].Size`. Os enfeites (musgo, cintas, travesseiro, ferramentas, lenha) ficam com `CanCollide`, `CanQuery` e `CanTouch` desligados, para não contar na sobreposição nem na mira.
- `DoorWall` e `Gate`: a folha é uma parte só, chamada `Door`. Só ela abre, então nada de enfeite separado na folha.
- `Bed` traz o `BedSeat` (invisível, em cima do colchão). `Campfire` traz `FireCore` com `Fire` e uma `PointLight` âmbar (alcance 16, sem sombra).
- **`Flag`:** pivô no pé do mastro (no chão, como `base.Flag`), com `Pole` (`PrimaryPart`; recebe os prompts de melhorar e mudar de lugar), `Cloth` e enfeites, todas as partes com `IsFlag`. Usada pelo `spawnFlag` desde a T-016.

---

## 13. Visual da Fase 5: noite, nevoeiro e telas novas (T-035)

Só o visual, adiantado pelo I3 (D-039). As telas novas ainda **não têm script**: a T-030 ligou a noite (seção 14), a T-032 liga o diálogo e a loja, e a T-034 liga o mapa e o nevoeiro. Place v68. **Quem programar mantém os nomes abaixo.**

| Onde | O quê | Quem liga |
|---|---|---|
| `ReplicatedStorage/Configuration/WorldConfig` | Iluminação do dia, da noite e do nevoeiro. **O I1 ajusta aqui**, olhando no celular. | `DayNightService` e `DayNightController` (T-030); T-034 (nevoeiro) |
| `StarterGui/HUD/Survival` | Barra de vida maior, no estilo da T-014. | Já funciona (`SurvivalController`). A barra padrão do Roblox está escondida (T-030). |
| `StarterGui/DialogueUI` | Caixa de diálogo dos NPCs. | T-032 |
| `StarterGui/ShopUI` | Loja da Marta (comprar e vender). | T-032 |
| `StarterGui/MapUI` | Mapa com regiões, marcadores e legenda. | T-034 |

**Regras das 3 telas novas:**
- Começam com `Enabled = false`. Têm `ResetOnSpawn = false`, `IgnoreGuiInset = false`, `ZIndexBehavior = Sibling` e um `UIScale` chamado `Scale`.
- Escala: `WindowManager.ScreenScale(660, 380)` na loja e no mapa, e `ScreenScale(660, 212)` no diálogo (caixa de 196 mais a margem de 16).
- `DisplayOrder`: loja e mapa 5, como as outras janelas; diálogo 6, por cima delas.
- Os modelos com `Visible = false` (`RowTemplate`, `ResponseTemplate`, `RegionTemplate` e `Markers.Templates`) são clonados pelo código, que preenche e liga `Visible`. Os textos de exemplo (Elias, feijão, 575 créditos) servem só para ver o visual.
- Estilo da seção 12 (T-014) e botões com 52 de altura (T-038).

**`DialogueUI`:** `Box`, embaixo no centro, 660 × 196.
- `Speaker` (nome, em âmbar), `Role` (ex.: "Comerciante"), `Page` (ex.: "1/2"; vazio quando é uma página só), `Text` (a fala, com `RichText`) e `Close`.
- `Responses` é uma fila de botões alinhada à direita:
  - `ResponseTemplate` (botão secundário, 190 × 52) é clonado para cada resposta. A resposta principal pode usar o estilo primário (fundo âmbar, texto escuro).
  - `Next` ("Continuar  »", `LayoutOrder` 100; a Oswald não tem o `▸`, que virava um quadradinho) passa a página. Esconda quando houver respostas.
- A caixa fica por cima da barra rápida. Sugestão para a T-032: esconder a barra rápida durante o diálogo.

**`ShopUI`:** `Window`, 660 × 380.
- `Header.Title`, `Header.Credits` (o saldo) e `Header.Close`.
- `Tabs.BuyTab` e `Tabs.SellTab`, com o `Underline` na aba ativa, como na `BuildingUI`.
- `Status`: fala curta da Marta ou aviso.
- `List` (`ScrollingFrame` com tamanho automático em Y) e o `RowTemplate` (botão de 52): `Icon`, `ItemName`, `Sub` (ex.: "Você tem 4") e `Price`.
- `Details.Empty` aparece quando nada foi escolhido. `Details.Info` tem `Icon`, `ItemName`, `Meta`, `Description`, `QtyRow.{Minus, Amount, Plus, TotalTitle, Total}`, `Reason` (por que não dá, em laranja) e `Action` (botão primário "Comprar" ou "Vender").

**`MapUI`:** `Window`, 660 × 380.
- `Header.Title`, `Header.Region` (a região onde o jogador está) e `Header.Close`.
- `Map` (316 × 316, corta o que passa da borda) tem o `Canvas`, que é o mundo inteiro (D-042):
  - `Terrain`: desenho fixo do vale (serras, mar, lago, rios e estradas). **É aproximado:** refazer quando a T-042 terminar.
  - `Grid`: linhas a cada 1/8 do mapa.
  - `Regions` e o `RegionTemplate`: um quadro por região, com o nome (`Label`) no alto e a névoa (`Fog`, com "?") enquanto a região não foi descoberta.
  - `Markers` e os modelos em `Markers.Templates`: `Player` (seta), `Mission`, `Base`, `Bag` e `Poi` (ponto com `Label`).
- `Map.North` ("N") e o painel `Side`: `Legend` (5 linhas), `Discovered` ("Regiões descobertas: X de Y"), `Places` ("Lugares descobertos: N") e `Hint`.
- **Posição:** `u = (x + 2120) / 4000` e `v = (z + 2000) / 4000`, e então `Position = UDim2.fromScale(u, v)`. Quadros e marcadores têm `AnchorPoint` (0,5; 0,5). O quadro de uma região mede `UDim2.fromScale(largura / 4000, profundidade / 4000)`. Norte = −Z = para cima.
- **Direção do jogador:** `Player.Rotation = math.deg(math.atan2(look.X, -look.Z))`, em que 0 é o norte.
- **Ordem de desenho:** os marcadores já vêm em ordem (`ZIndex`: Poi 1, Bag e Base 2, Mission 3 e Player 4, por cima de tudo). Entre os quadros de região, o menor precisa de `ZIndex` maior que o grande em volta (ex.: Refúgio por cima da Floresta).
- **Zoom (sugestão para a T-034):** com o mapa inteiro, 4.000 studs cabem em 316, e o Refúgio fica com ~44 px.
  - Testado: `Canvas.Size = UDim2.fromScale(Z, Z)` e `Canvas.Position = UDim2.fromScale(math.clamp(0.5 - u*Z, 1 - Z, 0), math.clamp(0.5 - v*Z, 1 - Z, 0))` centralizam no jogador sem mostrar o que fica fora do mundo.
  - Com Z = 2,5 (~1.600 studs na janela), nomes e marcadores ficam legíveis. Os marcadores não mudam de tamanho com o zoom.
- D-043 (GDD 5.1d, item 3): pedidos como "ir até o farol" não têm seta no mapa.

**`HUD.Survival`:** os nomes não mudaram: `Health`, `Hunger`, `Thirst` e `Energy`, cada um com `Icon`, `Track.Fill` e `Value`, e os atributos `FillColor` e `Low`. A vida ganhou uma barra maior (18 de altura, vermelha) com o texto decorativo `Track.Label` ("VIDA"). As barras ficaram quadradas, no estilo da T-014.

**`WorldConfig` (iluminação):**
- `WorldConfig.Lighting.Day` e `.Night` listam propriedades por objeto, pelo nome dentro de `Lighting`: `Lighting` (o próprio serviço), `Atmosphere`, `ColorGrade` (`ColorCorrectionEffect`), `Bloom` e `SunRays`.
- `WorldConfig.Lighting.Fog.Day` e `.Fog.Night` vão **por cima** do preset atual. Mudam só a névoa, as cores e os efeitos; o brilho e o ambiente continuam os do preset.
- **Como aplicar:** para cada objeto, `obj[prop] = valor`. Para uma transição suave, `TweenService:Create(obj, info, props)`: todos os valores são números ou `Color3`.
  - Para tirar o nevoeiro, aplique de novo o preset do período (`Day` ou `Night`).
  - Se a troca de dia e noite acontecer com nevoeiro, aplique o preset novo e depois o `Fog` do mesmo período.
- O `ClockTime` não está nos presets: quem move o relógio é o `WorldConfig.Cycle` (seção 14).
- **Testes:**
  - `Day` é a iluminação do place (D-041), com o `Ambient` clareado para `8c8e96` na D-045 (place v105): a mata fechada não fica preta de dia;
  - `Night` foi clareada na T-030, porque ficava quase preta embaixo das árvores: o chão perto do jogador aparece (GDD 5.2);
  - com o nevoeiro dá para ver ~60 studs (GDD 5.7).
- No modo Edit, o place continua com a iluminação do dia. A cópia de antes está em `ServerStorage/Backup_UI_T035_2026-12-04` (HUD e `Lighting`).

---

## 14. Sobrevivência e combate (Bloco 5A, T-030)

**Os números ficam em config (o I1 ajusta):** `WorldConfig.Cycle`, `Dawn` e `Dusk` (ciclo), `CombatConfig` (armas), `EnemyConfig` (criaturas) e `InventoryConfig.DeathBagLifetime` (sacola).

**Dia e noite:**
- O `DayNightService` move o `ClockTime` (15 min de dia e 8 de noite), igual para todos. Cada servidor começa às 8 h.
- O `DayNightController` mistura os presets `Day` e `Night` conforme `WorldConfig.NightAmount(hora)`: 0 é dia, 1 é noite.
- O relógio anda devagar das 8 às 9 h e das 16 às 17 h, para o sol ficar baixo por mais tempo (GDD 5.1b).

**Item na mão:**
- Item com `Hold = true` em `Items` precisa de uma `Tool` em `ServerStorage/ItemModels/<Id>`, com `CanBeDropped = false`.
- Usar o item na barra rápida segura ou guarda. Tirar o item do espaço ou renascer esvazia a mão.

**Golpe:**
- Clique esquerdo, ButtonR2 ou o botão "Atacar" do celular. Não funciona com uma janela aberta (`WindowManager:IsAnyOpen()`).
- O `CombatService` decide tudo e usa `EnemyService:FindTarget`. Item sem linha no `CombatConfig` bate como soco. Não há dano entre jogadores.

**Criaturas:**
- **Área:** uma parte com a tag `EnemySpawn` e o atributo `EnemyType`. Para criar outra, duplique a parte em `Workspace/Enemies/Areas`.
- As criaturas só existem com um jogador a até 150 studs do centro da área, e são no máximo 40 no servidor.
- **Estados:** `Patrol`, `Chase`, `Flee` e `Return`. Um único loop decide por todas a cada 0,25 s (com 20 lobos: média de 0,17 ms no PC de teste).
- Não entram no Refúgio nem miram quem está nele ou a menos de 10 studs (`SafeMargin`). Também não entram na água.
- **Modelo novo (T-026):** `Humanoid` com `HipHeight`, `HumanoidRootPart` e `Head`, com `ModelStreamingMode = Atomic`. Troque o nome em `EnemyConfig.Types.Wolf.Model`. O `EnemyController` só anima o modelo provisório e sai quando chegarem as animações.

**Sacola de morte:**
- Ao morrer, os espaços 7 a 24 vão para uma sacola no local, menos os itens `Quest`. A barra rápida fica com o jogador.
- A sacola fica no perfil (`DeathBags`): continua lá se o dono sair ou trocar de servidor, e some 10 min depois, mesmo com ele fora. Só o cliente do dono a desenha.
- Sem chão embaixo do corpo (caiu do mapa), ela vai para o abrigo.
- **Jogador morto** não usa baú, loot, fabricação nem construção, e não larga itens. O que não couber na mochila de quem morreu cai no chão.

**Módulos de apoio do cliente:**
- `WorldMarker`: marcador com ícone e distância (missão e sacola).
- `TouchButtons`: botões "Atacar" e "Correr", visíveis só com toque. O `ContextActionService` punha o botão em cima do pulo e ignorava `SetPosition`.
