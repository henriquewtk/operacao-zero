# GDD — OPERAÇÃO ZERO

**Dono:** Integrante 1 (Coordenação e Game Design)

**Este arquivo tem duas partes:**
- **Parte A — Especificações por fase:** detalhes decididos para cada fase, prontos para o I2 e o I3 executarem.
- **Parte B — GDD v1.0 original:** a visão completa do jogo, sem alterações.

Quando uma spec da Parte A contradiz a Parte B, **vale a Parte A**, que é mais recente. Cada mudança está registrada no `DECISIONS.md`.

---

# PARTE A — ESPECIFICAÇÕES POR FASE

## FASE 4 — CONSTRUÇÃO (spec v1, 03/12/2026)

> **Status:** ✅ **concluída e aprovada pelo I1 no playtest (T-017, 05/12/2026).** Pendentes: teste com 2 jogadores (vai para a T-031) e toque no celular de verdade (T-037).
> **Decisões:** D-005 a D-012 no `DECISIONS.md`.
> **Os números de custo e tamanho são valores iniciais** para o playtest (T-017). O I3 deve deixá-los em `ReplicatedStorage/Configuration/BuildingConfig`, para o I1 ajustar sem mexer no código.

### 4.1 Resumo da experiência

1. O jogador fabrica uma **Bandeira de base** na bancada.
2. Escolhe um lugar livre no Refúgio e finca a bandeira. Isso cria o **lote** dele, um quadrado visível no chão.
3. Abre o **menu de construção**, escolhe uma peça e vê uma **prévia transparente**: verde onde pode, vermelha onde não pode. Gira a peça e confirma.
4. As peças custam materiais da mochila. Só o dono constrói, remove ou abre baús no próprio lote.
5. Ao sair do jogo, a base é salva e some do mapa. Ao voltar, em qualquer servidor, ela reaparece.
6. Pagando materiais e créditos na bandeira, o lote sobe de nível, fica maior e libera mais peças.

### 4.2 Bandeira de base e lote (D-005, D-007)

| Regra | Valor |
|---|---|
| Bandeiras por jogador | **1** |
| Receita da bandeira | Bancada · 4 Tábua + 2 Tecido + 1 Corda · 5 s · disponível desde o início |
| Onde pode fincar | Dentro da região **Refúgio** (v1), em terreno sólido e fora da água |
| Distância mínima de POIs (abrigo, casas, acampamento, bomba, bancada pública, estrada, carro) | **40 studs** do centro do POI até a borda do lote |
| Distância entre lotes | Os lotes não podem se sobrepor. **10 studs** de folga entre bordas. |
| Inclinação máxima do terreno | Diferença de altura no lote ≤ **6 studs** (evita bases flutuando) |
| Visual do lote | Borda no chão visível **só para o dono** quando o menu de construção está aberto |
| Mover a base | Interagir com a bandeira → "Mudar base de lugar". A base inteira vai junto (as peças são salvas relativas à bandeira). Grátis, com espera de **10 min**. |

**Ao voltar ao jogo (D-007):**
- Se o local da base estiver livre no servidor novo, a base reaparece **no mesmo lugar**.
- Se outro lote estiver ocupando o espaço, a base fica **"guardada"**. O jogador recebe o aviso "Sua base está guardada. Escolha um novo local" e coloca a bandeira de novo com a prévia, e a base toda reaparece ali. **Nada é perdido.**

### 4.3 Níveis da base (D-010)

A melhoria é feita **na bandeira** (prompt "Melhorar base"). Nesta fase entram os **níveis 1 e 2**. Os níveis 3 e 4 vêm com as estações avançadas (fase futura).

| Nível | Nome (GDD) | Lote | Limite de peças | Baús | Custo para chegar |
|---|---|---|---|---|---|
| 1 | Abrigo simples | 40 × 40 studs | 40 | 2 | Fincar a bandeira |
| 2 | Base estruturada | 64 × 64 studs | 90 | 4 | 20 Tábua + 4 Chapa de metal + 10 Pedra + **150 créditos** |
| 3 | Base equipada | 📘 futuro | — | — | — |
| 4 | Complexo avançado | 📘 futuro | — | — | — |

Ao subir de nível, o lote cresce a partir do centro. Se crescer sobre outro lote ou POI, a melhoria é bloqueada com o aviso "Sem espaço para expandir aqui. Mude a base de lugar".

### 4.4 Peças da Fase 4 (D-009)

**3 categorias, 11 peças.** Custo inicial com itens que já existem no jogo.

| Categoria | Peça (ID) | Tamanho aprox. | Custo | Nível mín. | Encaixe |
|---|---|---|---|---|---|
| **Estrutura** | Fundação (`Foundation`) | 8 × 1 × 8 | 4 Tábua + 4 Pedra | 1 | Grade 8×8 no chão do lote. Pode encostar em outra fundação. |
| | Parede (`Wall`) | 8 × 8 × 0,6 | 4 Tábua | 1 | Borda de uma fundação |
| | Parede com porta (`DoorWall`) | 8 × 8 × 0,6 | 5 Tábua + 2 Sucata | 1 | Borda de fundação. A porta abre e fecha. **Só o dono atravessa.** |
| | Parede com janela (`WindowWall`) | 8 × 8 × 0,6 | 4 Tábua + 1 Sucata | 1 | Borda de fundação |
| | Telhado (`Roof`) | 8 × 0,6 × 8 | 3 Tábua + 1 Chapa de metal | 1 | Em cima de paredes (topo da grade) |
| **Móveis e úteis** | Baú (`Chest`) | 4 × 3 × 2,5 | 6 Tábua + 2 Sucata | 1 | Livre sobre fundação, rotação de 90° |
| | Cama (`Bed`) | 4 × 2 × 7 | 4 Tábua + 3 Tecido | 1 | Livre sobre fundação |
| | Bancada (`Workbench`) | 6 × 4 × 3 | 6 Tábua + 4 Sucata + 2 Pedra | 1 | Livre sobre fundação |
| | Fogueira (`Campfire`) | 4 × 2 × 4 | 5 Pedra + 3 Madeira | 1 | No chão do lote ou sobre fundação, **sem telhado em cima** |
| **Externo e defesa** | Cerca (`Fence`) | 8 × 4 × 0,5 | 3 Madeira | 1 | No chão, dentro do lote, em grade de 8 |
| | Portão (`Gate`) | 8 × 4 × 0,5 | 4 Madeira + 1 Corda | 2 | Como a cerca. Abre e fecha. **Só o dono passa.** |

**Funções das peças úteis:**
- **Baú:** 12 slots, só o dono abre. Transferência mochila ↔ baú pela mesma lógica do inventário (arrastar, dividir, "guardar tudo"). Os itens do baú são salvos com a base. **O baú só pode ser removido vazio.**
- **Cama:** vira o **ponto de renascimento** do dono (uma por base; a última colocada vale). Prompt "Descansar": a energia recupera **3×** mais rápido enquanto o jogador está deitado (usa o `SurvivalService:SetResting` que já existe).
- **Bancada e fogueira:** funcionam como as públicas (tags `CraftingStation` + `StationType`). As receitas são as mesmas.
- **Porta e portão:** prompt "Abrir/Fechar". Só o dono interage. Para outros jogadores, ficam sempre sólidos.

**Para depois (fora da Fase 4):** escada, iluminação, gerador e reservatório (Fase 5, junto com a noite); bancada avançada, estação eletrônica e estação médica (níveis 3 e 4).

### 4.5 Regras de construção (D-006, D-008)

**Validação, sempre no servidor:**
1. O jogador tem uma bandeira fincada e a posição está **dentro do lote dele**.
2. Ele tem o **nível de base** exigido pela peça e o lote não passou do **limite de peças**.
3. Ele tem os **materiais** na mochila (removidos só depois de validar tudo, de forma atômica, como no crafting).
4. A posição respeita o **encaixe** da peça (tabela 4.4) e **não se sobrepõe** a outra peça, jogador ou objeto do mapa.
5. O jogador está a no máximo **30 studs** do ponto de colocação.
6. Limite de frequência: no máximo ~**4 peças por segundo** (RateLimiter).

**Grade e rotação:**
- A grade é de **8 studs**, alinhada à bandeira. Ao mover a base, tudo continua alinhado.
- Rotação de **90°**.
- Móveis ficam livres sobre a fundação: posição contínua, só a rotação é em passos de 90°.

**Remover peças (D-011):**
- Modo "Remover" no menu. Clicar numa peça própria remove após confirmação.
- **Devolve 100%** do custo se a peça foi colocada há **até 60 s**; depois disso, **50%** (arredondado para baixo, mínimo 1 de cada material quando o custo era maior que 1).
- Não dá para remover uma fundação que sustenta paredes, móveis ou telhado. Remova o que está em cima primeiro.
- O baú só sai vazio.

**Segurança (D-008):** bases são **protegidas**. Ninguém além do dono constrói, remove, abre baú ou atravessa porta e portão. Não existe dano a peças. **Na Fase 6** entram as permissões do GDD (Proprietário, Administrador, Membro, Visitante). O formato salvo já deve prever uma lista de permissões, vazia por enquanto.

### 4.6 Controles

| Ação | PC | Celular | Gamepad |
|---|---|---|---|
| Abrir/fechar menu de construção | **G** ou botão "Construir" no HUD | Botão "Construir" no HUD | ButtonX (sugestão; o I3 confirma) |
| Escolher peça | Clique no menu | Toque no menu | D-pad |
| Mover prévia | Mouse | A prévia fica no centro da tela (mira) | Câmera |
| Girar | **R** | Botão "Girar" | ButtonR1 |
| Confirmar | Clique esquerdo | Botão "Colocar" | ButtonA |
| Cancelar | **X** ou clique direito | Botão "Cancelar" | ButtonB |
| Modo remover | **Z** | Aba "Remover" no menu | — |

O menu de construção entra no **WindowManager** (uma janela por vez). A prévia fica **verde** (pode colocar) ou **vermelha** (não pode), com o motivo escrito ("Fora do seu lote", "Faltam 2 Tábua", "Espaço ocupado").

### 4.7 Nova missão M11 — "Meu canto" (D-012)

A M11 começa depois da M10, como as outras. A M03 continua como está.

| Passo | Tipo | Texto | Detalhe |
|---|---|---|---|
| 1 | Collect | Tenha 4 tábuas | Regra 4 da D-037 |
| 2 | Collect | Tenha 2 tecidos | Regra 4 da D-037 |
| 3 | Collect | Tenha 1 corda | Regra 4 da D-037 |
| 4 | Craft | Fabrique uma Bandeira de base | Na bancada |
| 5 | **Build** (novo tipo) | Finque a bandeira num lugar livre | Evento `BaseClaimed`. Conclui sozinho se a base já está no mapa |
| 6 | Build | Construa 2 fundações | Evento `Built`, peça `Foundation` |
| 7 | Build | Construa 3 paredes (qualquer tipo de parede) | `Wall`, `DoorWall` ou `WindowWall` |
| 8 | Build | Construa um baú | `Chest` |

> **D-038:** quem já tem base (no mapa ou guardada) quando chega aos passos 1 a 4 pula direto para o passo 5, sem fabricar uma bandeira que sobraria.

**Recompensa:** 120 créditos + 120 XP + 4 Tábua.

> Para o I3: são necessários os tipos de objetivo `Build` e os eventos `BaseClaimed` e `Built` no `ServerEvents`, no mesmo padrão dos eventos atuais.

### 4.8 Dados salvos

Decisão técnica do I3. Requisitos do design:
- Salvar: bandeira (posição e rotação no mundo), nível da base, cada peça (ID, posição e rotação **relativas à bandeira**, hora da colocação para a regra dos 60 s), conteúdo dos baús e lista de permissões (vazia).
- ✅ **Decidido (D-036):** as bases ficam na store separada `OperacaoZero_Bases`, chave `Base_<UserId>`, com a mesma proteção do perfil.
- Nenhuma perda de base em queda de servidor: salvar a base no autosave e ao sair, com a mesma proteção do `PlayerDataService`.

### 4.9 Divisão do trabalho

| Quem | O quê |
|---|---|
| **I2** | Modelos das 11 peças + bandeira em `ServerStorage/BuildingModels`, com os nomes de ID da tabela 4.4. Cada modelo com `PrimaryPart` e tamanho exato da grade. **Sem scripts dentro.** Visual do menu de construção (D-001). |
| **I3** | `BuildingConfig` (com os números desta spec), BuildingService, StorageService (baús), salvamento da base, BuildingController, prévia, controles, M11 e os tipos de objetivo novos. Começa com peças `_TEMP` (blocos simples) para não esperar o I2. |
| **I1** | Ajustar os números no `BuildingConfig` depois do playtest e aprovar a fase (T-017). |

### 4.10 Critérios de conclusão da Fase 4

- [x] Fabricar a bandeira e fincar num lugar válido. Em lugar inválido aparece o motivo.
- [x] Construir as 11 peças com prévia verde ou vermelha, rotação e custo correto.
- [x] O servidor rejeita: peça fora do lote, sem material, sobreposta, acima do limite, nível insuficiente.
- [x] Remover devolve 100% antes de 60 s e 50% depois. Baú cheio e fundação com peças em cima não saem.
- [x] O baú guarda itens e eles continuam lá depois de sair e voltar.
- [x] A cama vira ponto de renascimento e acelera a energia.
- [ ] Porta e portão: o dono passa, outro jogador não. *(no servidor a porta continua sólida para os outros; falta testar com 2 jogadores, T-031)*
- [ ] Outro jogador não constrói, remove nem abre baú no seu lote (teste com 2 jogadores, vai para a T-031).
- [x] A base some ao sair, volta ao entrar e vai para o modo "guardada" quando o espaço está ocupado.
- [x] A melhoria para o nível 2 cobra o custo, aumenta o lote e o limite.
- [x] M11 completa de ponta a ponta com recompensa.
- [ ] Funciona no celular (botões Girar, Colocar e Cancelar). *(botões conferidos no Studio; o toque real é a T-037)*

---

## FASE 5 — MUNDO (spec v1, 03/12/2026)

> **Status:** aprovada pelo I1. **Decisões:** D-022 a D-029 no `DECISIONS.md`.
> **Os números (vida, dano, preços, tempos) são valores iniciais** para o playtest. O I3 os coloca em arquivos de configuração (`EnemyConfig`, `CombatConfig`, `ShopConfig`, `WorldConfig`), para o I1 ajustar sem mexer no código.
> **Começa depois que a Fase 4 for aprovada (T-017).** O I2 pode adiantar mapas e modelos antes disso.

### 5.0 Ordem de entrega: 3 blocos

Cada bloco é testado e aprovado antes do próximo (GDD §26).

| Bloco | Conteúdo | Resultado jogável |
|---|---|---|
| **5A — Perigo** | Dia e noite, barra de vida (D-014), combate corpo a corpo, **Lobo**, morte com sacola, zona segura do Refúgio | Sair do Refúgio à noite é arriscado. Dá para lutar, morrer e recuperar a mochila. |
| **5B — Pessoas** | NPCs Elias, Marta e Raul; diálogo; introdução pulável; loja da Marta; Elias entregando as missões M01–M11 | O jogo tem rosto: um tutorial com personagem e uma economia de créditos. |
| **5C — Mundo aberto** | Floresta, Cidade pequena e Zona Industrial completas; **Infectado** e **Brutamontes**; contratos do Raul; mapa com descoberta; **Nevoeiro**; colecionáveis (capítulo 1) | O mapa da v1 está completo, com motivo para explorar cada região. |

---

### 5.1 Regiões e progressão do mapa (D-029, D-015)

Todas as regiões são **acessíveis a pé desde o início**. O perigo e as recompensas crescem com a distância do Refúgio. Tudo fica num único place.

| Região | Nível de perigo | Ameaças | Destaques | Tabelas de loot |
|---|---|---|---|---|
| **Refúgio Inicial** | 0, zona segura | Nenhuma (nada nasce nem entra) | Abrigo, NPCs, bancada, bomba d'água | House, Car, Shelter, Campsite (já existem) |
| **Floresta** | 1 | Lobos | Muita madeira e pedra, rio, cabanas, acampamentos | Cabin 📘, Campsite |
| **Cidade Abandonada (pequena)** | 2 | Infectados (mais à noite) | Casas, supermercado, farmácia, posto de combustível, garagem | House, Supermarket 📘, Pharmacy 📘, Garage 📘 |
| **Zona Industrial** | 3 | Infectados + Brutamontes | Fábrica, armazém, oficina, máquinas | Workshop 📘, Warehouse 📘 |

- **Layout:** aprovado pelo I1 na T-023 (D-040). Detalhes na seção 5.1a logo abaixo.
- **Coordenadas:** cada região nova entra em `Configuration/Regions` (centro e tamanho).

#### 5.1a Layout das regiões (T-023, D-040)

Vista de cima, com o **norte = −Z** (para cima no mapa). O mapa inteiro ocupa **x de −1240 a 1000 e z de −560 a 480** (cerca de 2.240 × 1.040 studs). O terreno atual só cobre o Refúgio (x −400 a 440, z −400 a 480) e precisa ser estendido.

```
 z −560 ┌───────────────────────── FLORESTA (perigo 1) ─────────────────────────┐
        │                rio ↓        ┌──── REFÚGIO ────┐                        │
 z −280 ┌──────────┐       │          │   zona segura   │          ┌──────────┐
        │   ZONA   │       │          │                 │ estrada  │          │
        │INDUSTRIAL│ ◄─trilha─────────│  abrigo (0,0)   │══════════│  CIDADE  │
        │ perigo 3 │◄──────┘ rio      │                 │          │ perigo 2 │
 z  200 └──────────┘                  └─────────────────┘          └──────────┘
 z  480 └────────────────────────────────────────────────────────────────────────┘
      x −1240     −760          −280                280         520        1000
```

| Ordem | Id | Nome | Centro | Tamanho (X × Y × Z) | Distância do abrigo | A pé (~16 studs/s) |
|---|---|---|---|---|---|---|
| 1 | `Refugio` | Refúgio Inicial | (0, 50, −40) | 560 × 200 × 560 | — | — |
| 2 | `Cidade` | Cidade Abandonada | (760, 50, −40) | 480 × 200 × 480 | ~760 (centro) | ~50 s |
| 3 | `ZonaIndustrial` | Zona Industrial | (−1000, 50, −40) | 480 × 200 × 480 | ~1.000 (centro) | ~65 s |
| 4 | `Floresta` | Floresta | (−120, 50, −40) | 1280 × 200 × 1040 | em volta do Refúgio | — |

> Para o I3: a **ordem importa**. `GetRegionAt` devolve a primeira caixa que contém a posição, e a caixa da Floresta cobre o Refúgio. Por isso a Floresta fica por último.

**Caminhos e água**
- **Estrada velha:** continua para o leste a partir do fim atual (x 300, z −100) até virar a rua principal da Cidade (z −100). É o caminho natural para a Cidade.
- **Trilha:** sai da borda oeste do Refúgio (x −280, z −40) e atravessa a Floresta até a Zona Industrial. Mais estreita que a estrada, sem placa no começo.
- **Rio:** nasce no norte da Floresta (perto de x −520, z −560), desce para o sul e vira para o oeste, entrando na Zona Industrial pela parte sul (z 130 a 200). Lá ele alimenta a **central de tratamento de água**. Serve de guia natural até a Zona Industrial.
- **Bordas do mapa:** montanhas, rochedos ou água funda em volta, para o jogador não sair do mapa.

**Onde fica cada coisa** (posições aproximadas, para o I1 ajustar ao construir)

| Região | Local | Onde | Liga com |
|---|---|---|---|
| Floresta | Cabana do rio | Margem do rio, norte (≈ −520, −300) | Contrato `C_F1` |
| Floresta | Cabana com antena no telhado | Morro no noroeste (≈ −420, −480) | `DOC_02` |
| Floresta | Placa numa trilha afastada | Desvio ao sul da trilha (≈ −600, 360) | `DOC_03` (escondido) |
| Floresta | 2 acampamentos | Nordeste (≈ 360, −460) e sudoeste (≈ −320, 400) | Loot `Campsite` |
| Floresta | Viaduto de estrada quebrado | Cruza a Floresta de leste a oeste no norte (z ≈ −440), visível de longe | Marco no horizonte (5.1b) |
| Floresta | Parque de diversões abandonado | Sudeste (≈ 300, 360), roda-gigante tomada pela hera | Marco no horizonte e área de loot (5.1b) |
| Floresta | Áreas de lobos | Pelo menos 80 studs fora da borda do Refúgio | Lobo (5.4) |
| Cidade | Posto de combustível | Entrada da cidade, na estrada (≈ 560, −100) | Primeiro local que o jogador vê |
| Cidade | Rua principal | z −100, de x 560 a 960 | Infectados à noite |
| Cidade | Supermercado, farmácia, garagem, casas | Dos dois lados da rua | `DOC_04` (farmácia), `DOC_05` (garagem ou viatura), `DOC_06` (quarto de criança numa casa) |
| Zona Industrial | Portão com cerca e placa de isolamento | Entrada pela trilha (≈ −760, −40) | Fala do Elias sobre "isolar a Zona Industrial" |
| Zona Industrial | Fábrica, armazém, oficina | Centro e norte da zona | `DOC_07` (escritório da fábrica), loot `Workshop`/`Warehouse` |
| Zona Industrial | Central de tratamento de água | Sul, na beira do rio (≈ −1000, 160) | `DOC_08` (sala de controle dos tanques) e as máscaras do `DOC_04` |
| Zona Industrial | Brutamontes (1 ou 2) | Pátio da fábrica e perto da central | 5.4 |

- **Construir base** continua permitido só no Refúgio (v1). A Floresta logo em volta fica livre de bases.
- **Desempenho no celular:** o place usa StreamingEnabled. Cada região deve ser montada como um Model próprio em `Workspace/Map/<Id>`, com poucas peças repetidas (árvores e casas reutilizadas).
- **Tabelas novas** (📘): o I1 escreve os itens e as chances em `LootConfig` (tarefa própria). Tema de cada uma:
  - Supermarket: comida e bebida;
  - Pharmacy: curativo, analgésico, kit médico raro;
  - Garage e Workshop: sucata, fita, ferramentas;
  - Warehouse: chapas, peças eletrônicas, baterias;
  - Cabin: tecido, corda, comida.

#### 5.1c Mapa ampliado: vale cercado por montanhas (D-042)

> **Status:** todos os lugares da tabela abaixo estão no mapa (T-042, place v73), com estradas e trilhas ligando as regiões e 52 baús no mapa novo. Antes disso (place v57): terreno do mapa inteiro, lago com cachoeira e gruta, Mina São Bento, Gruta do Oeste, 1.549 pinheiros, 170 rochas de recurso, ~400 afloramentos de rocha e paredes invisíveis nas bordas. Próximo passo: dividir o mundo nos 7 blocos da 5.1d. A ideia é a de um grande vale de sobrevivência (inspirado no clima de jogos como *Sons of the Forest*, **sem copiar mapa, lugares nem nomes**). As quatro regiões da 5.1a **ficam onde estão**, no centro, e o mapa cresce em volta delas.

- **Tamanho:** cerca de **4.000 × 4.000 studs**, de **x −2120 a 1880** e **z −2000 a 2000**. Cruzar de ponta a ponta leva uns 4 minutos a pé.
- **Bordas:** montanhas altas fecham o norte, o leste e o oeste. O sul termina no **mar**, com uma parede invisível um pouco depois da praia.
- **Relevo:** colinas no vale inteiro, paredões de rocha e encostas íngremes perto das montanhas. Neve acima de uns 260 studs de altura.

```
 z −2000 ┌──────────────── SERRA DO NORTE (neve, perigo 3) ─────────────────┐
         │  abrigo de     estação no pico     mina velha      torre de      │
         │  montanhista   cachoeira ▼ (gruta atrás)  (caverna)  rádio       │
 z −900  │ FLORESTA        LAGO DO VALE                        PLANALTO      │
         │ OESTE (gruta)       └─ riacho ─┐                    LESTE         │
 z −560  │        ┌──────────── mapa da 5.1a (D-040) ───────────┐ fazenda    │
         │        │ ZONA IND. ◄ FLORESTA ◄ REFÚGIO ═► CIDADE     │ pedreira   │
 z  480  │        └──────────────────────────────────────────────┘           │
         │ PÂNTANO          COLINAS DO SUL (vilarejo e igreja)                │
 z 1550  │ (palafitas)                                                        │
         │ ~~~~~~ LITORAL: praia, rochedos, vila de pescadores, farol ~~~~~~  │
 z  2000 └───────────────────────────── mar ─────────────────────────────────┘
       x −2120        −1240                     0                1000      1880
```

| Região nova | Onde | Perigo | Relevo | Lugares para explorar |
|---|---|---|---|---|
| **Serra do Norte** | z −2000 a −1000 | 3 | Montanhas até ~450 studs, neve no alto, paredões | Estação meteorológica no pico, abrigo de montanhista, **mina velha** (caverna), torre de rádio |
| **Lago do Vale** | ≈ (−420, −880), ~460 de largura | 1 | Lago no meio de um vale. **Cachoeira** desce do paredão ao norte | Cais de pesca, casa do guarda, canoa virada, **gruta atrás da cachoeira** |
| **Floresta Oeste** | x −2120 a −1240 | 2 | Morros com pinheiros fechados e paredões | **Gruta do Oeste**, posto de controle militar abandonado (liga com a ordem de "isolar a Zona Industrial") |
| **Planalto Leste** | x 1000 a 1880 | 2 | Campos abertos em morros suaves | Fazenda abandonada (celeiro e silos), pedreira, torre de vigia |
| **Colinas do Sul** | z 480 a 1500 | 2 | Colinas suaves | Vilarejo com igreja, estrada da Cidade até o litoral |
| **Pântano** | ≈ (−1300, 1100) | 2 | Baixo e alagado, poças e lama | Palafitas, barco afundado, cabana de pescador |
| **Litoral** | z 1550 a 2000 | 1 | Praia e rochedos que descem até o mar | Vila de pescadores, farol, navio encalhado |

- **Água:** o lago desagua num riacho que desce até a nascente do rio atual (≈ −520, −560). O rio continua a oeste, passa pela Zona Industrial, entra no Pântano e chega ao mar.
- **Cavernas (3):** gruta da cachoeira, mina velha e Gruta do Oeste. São escuras por dentro, com loot melhor e perigo (infectados na Fase 5C).
- **Celular:** o terreno é gerado com `StreamingEnabled` (já ligado). Os detalhes (árvores, rochas, props) ficam perto dos lugares e caminhos, sem encher o mapa inteiro.
- **Para o I3:** as caixas novas de `Configuration/Regions` entram **antes** da Floresta. As coordenadas finais entram aqui quando o terreno estiver pronto.

#### 5.1d A história no mapa grande e os blocos de trabalho (D-043)

**Como a história ocupa o mapa:**
1. **A distância conta a história.** Quanto mais longe do Refúgio, mais fundo o jogador entende o Colapso.

   | Onde | O que o jogador descobre |
   |---|---|
   | Refúgio | Os sobreviventes e o dia a dia depois do Colapso |
   | Floresta e Cidade | O que aconteceu com as pessoas |
   | Zona Industrial | O agente sedativo e o papel da ZERO (cânone da 4.8) |
   | Posto militar (Floresta Oeste) | Quem isolou a região e por quê |
   | Estação no pico (Serra do Norte) | Um sinal de rádio de fora: **gancho do capítulo 2** |
   | Farol e navio encalhado (Litoral) | Quem tentou fugir pelo mar e não conseguiu |

2. **O capítulo 1 fica no centro.** Os 8 documentos (DOC_01 a DOC_08) continuam onde estão. As regiões novas recebem o **capítulo 2**, com documentos novos a partir do `DOC_09` e contratos do Raul nelas.
3. **Pontos de referência guiam o jogador.** A cachoeira, o farol e a antena no pico são vistos de longe. O Elias manda o jogador "ir até o farol", sem seta no mapa.
4. **A cena conta junto com os documentos.** Exemplos: máscaras com filtro dentro do navio e barreiras e placas no posto militar.
5. **Nem todo lugar tem história.** Muitos são só pontos de sobrevivência (loot, abrigo, perigo). Isso deixa o mundo vivo sem cansar o jogador com texto.

**Blocos de trabalho:** quando os lugares da T-042 estiverem prontos, o mundo é dividido em 7 blocos. Cada bloco vira uma tarefa no quadro e é trabalhado sozinho: acabamento, loot, inimigos, som, iluminação e história daquela parte, sem mexer no resto.

| Bloco | Regiões |
|---|---|
| 1 | Refúgio |
| 2 | Floresta + Lago do Vale |
| 3 | Cidade + Colinas do Sul |
| 4 | Zona Industrial + Pântano + Floresta Oeste |
| 5 | Serra do Norte e cavernas |
| 6 | Litoral |
| 7 | Planalto Leste |

#### 5.1b Direção de arte: mundo, atmosfera e iluminação (D-041)

**Referências de clima** (só como inspiração de sensação, nunca copiar personagens, prédios, logos ou cenas): jogos de sobrevivência em que a **natureza tomou conta do mundo** depois do colapso, como *The Last of Us* e *Never Be Alone*. O OPERAÇÃO ZERO usa um visual **low-poly estilizado**, que roda bem no celular, com luz e névoa fazendo o trabalho pesado.

**Os 4 pilares**
1. **A natureza venceu.** Hera e musgo nos prédios, grama alta rachando o asfalto, árvores crescendo dentro de casas, carros cobertos de folhas. Nada está limpo nem novo.
2. **Luz baixa e quente de dia.** Sol baixo, raios de luz atravessando as árvores (sol "de fim de tarde" na maior parte do dia), poeira no ar e sombras longas.
3. **Névoa sempre presente.** Uma névoa leve esconde o horizonte de dia e deixa a distância azulada. À noite e no evento de Nevoeiro (5.6) ela fecha. O que está longe vira silhueta.
4. **Silêncio e sinais de gente que foi embora.** Varais de lâmpadas apagadas, faixas pintadas à mão, cadeiras viradas, brinquedos no chão, recados nas paredes. O mundo conta a história sem texto.

**Paleta**
| Uso | Cor | Onde |
|---|---|---|
| Verde musgo dessaturado | `#4f5d3a` | Vegetação, hera, grama |
| Cinza concreto frio | `#6b6f72` | Prédios, asfalto, Zona Industrial |
| Marrom madeira velha | `#5a4632` | Cabanas, cercas, móveis |
| Âmbar do sol e das chamas | `#ffb067` | Luz do dia baixa, fogueira, tocha, janelas acesas do Refúgio |
| Azul da noite | `#26364a` | Céu e sombras à noite |
| Vermelho de alerta (pouco) | `#b8402e` | Placas de isolamento, objetos de missão |

**Cada região tem seu clima**
| Região | Sensação | Luz e névoa | Detalhes que contam a história |
|---|---|---|---|
| **Refúgio** | Abrigo, calor, alívio | Luz mais quente e clara, névoa fraca. Janelas e fogueira acesas à noite. | Varal de roupas, horta, lâmpadas penduradas que **funcionam** (o único lugar com luz) |
| **Floresta** | Bonita e perigosa | Raios de sol entre pinheiros altos, névoa média no chão. | Viaduto de estrada quebrado cruzando as árvores, faixa pintada à mão, acampamentos abandonados, **parque de diversões abandonado com roda-gigante tomada pela hera** (ponto de referência no horizonte) |
| **Cidade** | Melancolia, abandono | Luz fria e acinzentada, névoa média. Rua principal como corredor, com um prédio alto no fim servindo de marco. | Varais de lâmpadas apagadas cruzando a rua, vitrines quebradas, carros parados no meio da rua, hera subindo nas fachadas |
| **Zona Industrial** | Ameaça, segredo | A mais escura e enevoada, de tom esverdeado e frio. Chaminés e tanques em silhueta. | Cerca alta com placas "ÁREA ISOLADA", portão arrombado, tambores, máscaras com filtro no chão (ligam com o `DOC_04`) |

**Iluminação no Roblox** (valores de partida, para ajustar olhando no celular)
| Ajuste | Dia | Noite | Nevoeiro |
|---|---|---|---|
| `Lighting.Technology` | `Future` | `Future` | `Future` |
| `ClockTime` (sol baixo) | 8–9 e 16–17 na maior parte do dia | 0–4 | — |
| `Atmosphere.Density` | 0,30 | 0,40 | 0,65 |
| `Atmosphere.Haze` | 1,5 | 2,0 | 3,0 |
| `Atmosphere.Color` / `Decay` | âmbar claro / azul acinzentado | azul escuro / azul | cinza / cinza |
| `ColorCorrection` | Saturação −0,15, contraste +0,1, leve âmbar | Saturação −0,3, leve azul | Saturação −0,35 |
| `Bloom` | Intensidade 0,6 | 0,8 (luzes e tocha brilham) | 0,4 |
| `SunRays` | Intensidade 0,15 | desligado | desligado |
| `DepthOfField` | **desligado no celular** | — | — |

- A noite segue a regra da 5.2: escura, **nunca preta**. O chão perto do jogador sempre aparece.
- O código do dia e noite (T-030, I3) troca esses valores com transição suave. Os números ficam numa tabela de configuração, para o I1 ajustar sem mexer em código.
- **Celular primeiro:** nada de sombras de muitas luzes ao mesmo tempo. No máximo poucas luzes dinâmicas por área (fogueira, tocha, Refúgio). Sem `DepthOfField` e sem partículas pesadas.

**Contraste: a natureza viva e o que o homem construiu morto (D-044)**

> **Status:** bloco 2 com a natureza pronta (T-045, place v78). **Lago do Vale:** mata fechada, margem com taboas e vitórias-régias, névoa sobre a água, cachoeira com spray, borboletas de dia, vaga-lumes à noite e sons. **Floresta do centro:** +1.100 árvores com partes fechadas e abertas, chão coberto, 4 clareiras com flores, névoa no chão, vaga-lumes no rio e sons de mata. **Parque e viaduto** (place v80): chão seco, gôndolas caídas, carrossel cedendo, lâmpadas mortas, bancos quebrados, lixo, placa "NÃO FIQUE AQUI À NOITE", metal rangendo; no viaduto, concreto sujo, ferragens expostas, engavetamento, um carro pendurado na ponta quebrada, barreiras, hera e vento. Falta no bloco 2: conferir a performance no celular.

O mapa é o grande diferencial do jogo. Onde a natureza manda, o mundo é denso, verde e cheio de vida. Onde o homem construiu, o lugar é seco, cinza e assusta. O Refúgio é a única exceção quente. A tabela acima continua valendo; esta amplia o mapa grande (D-042).

| Região | Clima | O que precisa ter |
|---|---|---|
| **Lago do Vale** (a vitrine) | A parte **mais viva** do mundo | Mata fechada até a beira da água, juncos e taboas nas margens, troncos caídos com musgo, pedras, flores, borboletas de dia e vaga-lumes à noite, névoa baixa sobre a água, cachoeira com espuma e som de água e pássaros |
| **Florestas** (centro e Oeste) | Densa, bonita e perigosa | Pinheiros de várias alturas com copa fechada, mato, samambaias e arbustos embaixo, troncos caídos, pedras com musgo. Clareiras e trilhas guiam o jogador, para a mata não virar parede |
| **Pântano** | Bonito e opressivo | Água parada escura, árvores mortas tortas, raízes expostas, névoa verde e baixa, lama, juncos altos, barcos podres, palafitas afundando |
| **Cidade, Zona Industrial, posto militar, vilarejo** | Seco e aterrorizante (clima de *The Last of Us*, só como inspiração) | Asfalto rachado com mato saindo, poeira no ar, carros enferrujados, entulho, janelas quebradas, manchas escuras, hera nas fachadas, luz fria e desbotada. **Sem sangue explícito** (13+) |
| **Serra do Norte** | Isolamento | Vento, neve, pedra nua, pinheiros raros e tortos |
| **Litoral** | Abandono | Maresia cinza, sal, barcos e coisas largadas na areia |
| **Refúgio** | A exceção quente | Continua acolhedor; o contraste com o resto é o alívio do jogador |

**Regras para o celular:**
- A densidade fica perto das trilhas, dos lugares e da água; longe delas, a névoa esconde a distância.
- Vegetação feita de poucas malhas leves repetidas, com o streaming que o jogo já usa. Partes pequenas (juncos, flores, mato) sem colisão e sem sombra.
- Partículas e sons por área, ligados só perto do jogador.
- No fim de cada bloco, conferir a performance no celular antes de seguir.

### 5.2 Dia e noite (D-025)

| Regra | Valor |
|---|---|
| Ciclo completo | **23 min**: 15 min de dia + 8 min de noite, com transições de ~1 min (amanhecer e anoitecer) |
| Sincronia | Igual para todos no servidor. O relógio do HUD (já existe) mostra a hora do jogo. |
| Noite: visual | Escura, mas **nunca preta**. O jogador sempre enxerga o chão perto dele. A tocha (já existe) emite luz com raio de ~20 studs. |
| Noite: perigo | Infectados: **+50%** de quantidade e **+50%** de distância de detecção, e ficam mais rápidos. Lobos: +25% de detecção. |
| Noite: o que NÃO muda | Coleta, loot e crafting funcionam normalmente. **Dormir não pula a noite** (é multiplayer). A cama só recupera energia. |

### 5.3 Combate corpo a corpo (D-023)

- Ataque com o **item da mão** (barra rápida) ou soco. Botão: **clique esquerdo** no PC, **botão "Atacar"** no celular, **ButtonR2** no gamepad.
- **O servidor valida:** recarga, alcance, se o alvo está à frente e se ele existe. **O cliente nunca informa dano.**
- **Cada golpe gasta 4 de energia.** Sem energia, os golpes ficam mais lentos (recarga ×1,5).
- **Sem armas de fogo e sem arco na v1.**

| Arma | Dano | Recarga | Alcance |
|---|---|---|---|
| Soco | 5 | 0,8 s | 5 studs |
| Machadinha | 12 | 0,9 s | 6 |
| Picareta | 14 | 1,1 s | 6 |
| Lança | 20 | 1,0 s | 8 |
| Pé de cabra (Épico, só do Brutamontes) | 24 | 1,0 s | 7 |

- **Vida do jogador:** 100. A **barra de vida própria** entra no HUD junto com o combate (D-014). A regeneração continua igual: natural acima de 50% de fome e sede, mais curativos e remédios.
- **Animações** de ataque e reação: simples. O I2 cria e o I3 integra.

### 5.4 Ameaças (D-022)

**Regras gerais de IA** (GDD §11.2): patrulhar → detectar → perseguir → atacar → perder o interesse → voltar ao ponto de origem.

**Desempenho:**
- Uma criatura só "pensa" quando há um jogador a até **150 studs**. Fora disso, fica parada ou some.
- Máximo de **40 criaturas ativas** por servidor.
- Atualização da IA a cada **0,2–0,5 s**, não a cada frame. Cálculo de caminho só durante a perseguição.
- **Nenhuma criatura nasce, entra ou persegue dentro do Refúgio.** Ao chegar na borda, ela desiste.

| | **Lobo** | **Infectado** | **Brutamontes** (infectado grande) |
|---|---|---|---|
| Onde | Floresta | Cidade, Zona Industrial. À noite, também na borda da Floresta. | Só na Zona Industrial (1 ou 2 no mapa) |
| Grupo | Dupla | 1 a 3 (mais à noite) | Sozinho |
| Vida | 60 | 80 | 400 |
| Dano | 8 por mordida (a cada 1,2 s) | 10 (a cada 1,5 s) | **25**, com **1 s de preparação visível** (dá para desviar) |
| Velocidade | 20 (rápido; correndo, 22, o jogador escapa por pouco) | 12 de dia / 15 à noite | 10 |
| Detecção | 40 studs (50 à noite) | 30 de dia / 45 à noite | 35 |
| Desiste | 70 studs de distância ou 15 s sem ver o jogador | 60 studs ou 12 s | 50 studs ou 10 s |
| Comportamento especial | **Foge com menos de 20% de vida** | Lento e insistente | Golpe forte e lento, telegrafado |
| Recompensa | 1–2 **Couro** 📘 + 1 **Carne crua** 📘 | Tabela "Infected": tecido, sucata, enlatado, curativo, bateria rara | Tabela "Brute": peças eletrônicas, bateria, chapa de metal, **Pé de cabra** (Épico, raro) |
| Renascimento | 3 min | 2 min | 10 min |
| XP por abate | 10 | 12 | 60 |

**Itens novos** (definidos na seção "Itens, loot e contratos", T-029):
- **Couro** (material, usado em mochila e roupas no futuro, vende para a Marta);
- **Carne crua** (comer cru dá −8 de vida, como a água suja);
- **Carne assada**: receita nova na **fogueira**, 1 Carne crua, 8 s. Recupera bem a fome.

### 5.5 Morte (D-024)

1. Ao morrer, **tudo da mochila** (slots 7–24) vai para uma **sacola** no local da morte. A **barra rápida (slots 1–6) fica com o jogador**. **Itens de missão nunca caem.**
2. **Só o dono** pega a sacola, que dura **10 min** (na Fase 6, membros do grupo também poderão pegar). Um marcador e o mapa mostram onde ela está.
3. Morrer de novo antes de recuperar cria uma sacola nova. A antiga continua até expirar.
4. O jogador renasce na **cama** da base (Fase 4) ou, sem cama, no **abrigo do Refúgio**. Volta com **50%** de fome, sede e energia, pelo menos (regra que já existe).
5. **Nada é destruído.** Base, créditos, XP e missões ficam intactos.

### 5.6 NPCs (D-004, D-027)

Todos ficam no **Refúgio**. Interação com prompt "Conversar" (tecla **E**), que abre uma **caixa de diálogo** com o texto e de 1 a 3 botões de resposta. **Nenhum botão sem ação** (GDD §26.15).

**Elias, o sobrevivente veterano: tutorial e história principal**
- **Introdução** (GDD §3.1), só no primeiro acesso, com botão **"Pular"** sempre visível:
  1. logo OPERAÇÃO ZERO;
  2. 3 telas curtas de texto sobre o Colapso;
  3. o personagem acorda no abrigo;
  4. Elias se apresenta e entrega a mochila (o kit inicial atual);
  5. a M01 começa.
- Passa a **entregar as missões M01–M11**:
  - Concluir uma missão dá a recompensa automaticamente, como hoje.
  - A **próxima** missão aparece como "Fale com Elias" (marcador nele) e começa ao conversar, com uma fala curta explicando o objetivo.
- **Perfis antigos:** quem já tem uma missão ativa continua nela. A regra nova vale da próxima em diante.
- **Falas:** o I1 escreve as falas de introdução, início e fim de cada missão.

**Marta, a comerciante: loja (D-026)**
- Janela de loja com duas abas: **Comprar** e **Vender**. O servidor valida saldo, quantidade e posse (GDD §13.2).
- **Preços fixos.** O que a Marta **vende** fica em `ShopConfig`. O que ela **paga** é sempre o campo `Value` do item em `ItemDefinitions/Items` (fonte única, D-032), cerca de ¼ do preço de venda.
- **Limite de venda:** **300 créditos por dia** por jogador (reinicia às 00:00 UTC). Evita farm e inflação.

| Marta **vende** | Preço | | Marta **compra** | Paga |
|---|---|---|---|---|
| Garrafa d'água | 15 | | Madeira | 1 |
| Feijão enlatado | 20 | | Pedra | 1 |
| Curativo | 25 | | Sucata | 2 |
| Analgésico | 40 | | Tecido | 2 |
| Tocha | 30 | | Tábua | 3 |
| Corda | 20 | | Corda | 4 |
| Fita adesiva | 25 | | Couro 📘 | 6 |
| Machadinha | 80 | | Chapa de metal | 8 |
| Picareta | 100 | | Peças eletrônicas | 8 |
| **Mochila reforçada** (melhoria permanente, +6 slots, 1 por jogador; não é item, D-032) | 500 | | Bateria | 7 |

**Para onde vão os créditos:** loja, melhoria da base (nível 2 = 150) e, no futuro, veículos e serviços.

**Raul, o explorador: contratos repetíveis (D-027)**
- Um **quadro de contratos** com **3 opções** por jogador, renovadas a cada **2 horas reais**. O jogador aceita **1 por vez** e pode desistir sem penalidade.
- **Tipos** (usam objetivos que o `MissionService` já conhece):
  - **Investigar:** ir até um ponto e revistar X locais na região.
  - **Coletar e entregar:** trazer N itens ao Raul.
  - **Limpeza:** abater N criaturas de um tipo.
- **Recompensa por nível de perigo:**

| Região | Créditos | XP |
|---|---|---|
| Floresta | 40–60 | 30 |
| Cidade | 80–120 | 60 |
| Zona Industrial | 150–200 | 100 |

- O primeiro contrato do Raul é liberado **depois da M05**, para não atrapalhar o tutorial.
- **Para o I3:** precisa de "missões repetíveis, geradas a partir de modelos". Decisão técnica dele: pode ser no `MissionService` ou num `ContractService` separado. O I1 escreve a lista de modelos de contrato em config.

### 5.7 Evento dinâmico: Nevoeiro (D-028)

| Regra | Valor |
|---|---|
| Chance | **25% por ciclo** de dia e noite, em hora aleatória |
| Duração | 4–6 min |
| Aviso | Mensagem no HUD 30 s antes: *"Um nevoeiro denso se aproxima..."*, e a névoa cresce aos poucos |
| Efeito visual | Visibilidade de ~60 studs (Atmosphere e Lighting) |
| Efeito no jogo | **A detecção das criaturas também cai 30%**: o nevoeiro é perigoso, mas permite passar escondido |
| Desempenho | Só iluminação e atmosfera. Nenhuma partícula pesada (celular). |

Os outros eventos do GDD (tempestade, queda de energia, comboio, expedição especial) ficam para depois.

### 5.8 Mapa e descoberta (GDD §4.3)

- **Janela de mapa:** tecla **M** e botão no HUD, integrada ao WindowManager.
- **Mostra:**
  - as regiões já **descobertas** (as outras ficam encobertas);
  - posição e direção do jogador;
  - marcador da missão ou contrato;
  - a bandeira da base;
  - a sacola de morte;
  - os POIs descobertos.
- **Descoberta:** uma região é revelada ao entrar nela. Um POI, ao chegar a até 40 studs dele. Fica salvo no perfil.
- **Locais secretos** não aparecem até serem descobertos (GDD §4.3).

### 5.9 Colecionáveis da história: capítulo 1 (D-013)

- **8 documentos** do Colapso espalhados pelas regiões: 1 no Refúgio, 2 na Floresta, 3 na Cidade e 2 na Zona Industrial. Locais fixos, alguns escondidos.
- Coletar abre a leitura (texto curto, estilo diário, relatório ou bilhete). Fica salvo numa aba **"Registros"** na janela de missões.
- **Completar o capítulo:** 200 créditos + 150 XP (e badge no futuro).
- **Textos:** o I1 escreve os 8. Devem dar pistas sobre o Colapso **sem revelar tudo** (GDD §2.2).

### 5.10 Divisão do trabalho

| Quem | O quê |
|---|---|
| **I1** | Falas do Elias (intro + missões), Marta e Raul; 8 documentos; modelos de contratos do Raul; tabelas de loot novas (5.1 e 5.4); itens novos (Couro, Carne crua, Carne assada, Mochila reforçada); aprovar o layout das regiões; playtests de cada bloco. |
| **I2** | Floresta, Cidade pequena e Zona Industrial, com tags do contrato (loot, recursos, estações); modelos de Elias, Marta, Raul, Lobo, Infectado e Brutamontes; animações de ataque e reação; visual da noite e do nevoeiro; visual da caixa de diálogo, da loja, do mapa e da barra de vida (D-001); props dos 8 documentos. |
| **I3** | DayNight, Combat, Enemy (IA leve), Death (sacola), Npc + diálogo, Shop, Contratos, WorldEvent (nevoeiro), Discovery + MapController, Collectibles, introdução, barra de vida (lógica), configs com os números desta spec, novos campos no save (com migração de `SchemaVersion`). |

### 5.11 Critérios de conclusão da Fase 5

**Bloco 5A**
- [ ] O ciclo de 23 min roda igual para todos. A noite é escura mas jogável, e a tocha ilumina.
- [ ] A barra de vida própria aparece no HUD (PC e celular).
- [ ] Os 4 tipos de ataque causam o dano certo. O servidor rejeita golpes fora de alcance ou antes da recarga.
- [ ] O lobo patrulha, detecta, persegue, ataca, foge com pouca vida, desiste e volta. Nunca entra no Refúgio.
- [ ] Morrer cria a sacola (a barra rápida fica com o jogador). Só o dono pega. Ela some em 10 min. O renascimento é na cama ou no abrigo.

**Bloco 5B**
- [ ] Introdução completa e pulável, só no primeiro acesso.
- [ ] Elias entrega M01–M11. Os perfis antigos continuam funcionando.
- [ ] A loja da Marta compra e vende com validação, respeitando o limite diário. A Mochila reforçada dá +6 slots permanentes.
- [ ] O Raul oferece 3 contratos, renova a cada 2 h, só 1 ativo, e dá as recompensas certas.

**Bloco 5C**
- [ ] As 3 regiões novas existem com loot e recursos funcionando e desempenho ok no celular.
- [ ] Infectados ficam mais fortes e numerosos à noite. O Brutamontes telegrafa o golpe.
- [ ] O mapa revela regiões e POIs aos poucos e mostra os marcadores.
- [ ] O nevoeiro aparece com aviso, reduz a visão e a detecção, e termina.
- [ ] Os 8 documentos são coletáveis e salvos. Completar o capítulo dá a recompensa.
- [ ] Teste com 3 jogadores sem erros no console.

---

## FASE 5 — TEXTOS DOS NPCs E DA INTRODUÇÃO (T-027, v1, 03/12/2026)

> **Status:** rascunho v1 escrito pelo I1 com a IA. Os textos podem ser ajustados no playtest.

**Regras de estilo:**
- **Tom:** sério, com toques de humor.
- **Tamanho:** 1 a 2 frases por tela e no máximo 3 telas por conversa.
- **Tratamento:** sempre "você".

**Para o I3:**
- Cada fala tem um **ID**. Coloque os textos numa config de diálogos (ex.: `Configuration/Dialogues`) usando esses IDs, para o I1 editar sem mexer em código e para a tradução futura (D-016).
- `|` separa as telas de uma mesma fala.
- `{nome}` é o nome de exibição do jogador e `{x}` é um valor variável.

### Personagens

| NPC | Quem é | Como fala |
|---|---|---|
| **Elias** | Uns 60 anos, ex-bombeiro. Tirou dezenas de pessoas da cidade no começo do Colapso e montou o Refúgio. Paciente e protetor. **Sabe mais do que conta** sobre o que aconteceu. | Calmo, frases curtas, metáforas de bombeiro ("fogo", "turno", "brigada"). Chama o jogador de "garoto" ou "garota" só quando se emociona; no resto, pelo nome. |
| **Marta** | Ex-dona de um mercadinho de bairro. Prática, adora uma barganha, carinhosa do jeito dela. Anota tudo num caderninho. | Rápida, esperta, provoca com bom humor. Fala de preço como quem fala do tempo. |
| **Raul** | Uns 20 e poucos anos, explorador. Faz mapas à mão, é otimista e exagera nas próprias aventuras. | Empolgado, usa exclamações, conta vantagem e depois admite a verdade. |

---

### Introdução (só no primeiro acesso, com botão "Pular" sempre visível)

| ID | Tela | Texto |
|---|---|---|
| `INTRO_01` | Logo | **OPERAÇÃO ZERO** |
| `INTRO_02` | Texto sobre fundo escuro | Primeiro caiu a energia. Depois os telefones. Em uma semana, as cidades estavam vazias. |
| `INTRO_03` | Texto | Ninguém explicou o que aconteceu. Chamaram de **O Colapso**, e cada um seguiu como pôde. |
| `INTRO_04` | Texto | Você não lembra como chegou aqui. Só lembra de andar... até não aguentar mais. |
| `INTRO_05` | O personagem acorda no abrigo. Elias está ao lado. | **Elias:** Ei, calma. Você está a salvo aqui. Desculpa, faz tempo que não converso com gente nova. \| Eu sou o Elias. Te achei perto da estrada ontem à noite, sem forças. |
| `INTRO_06` | Elias entrega a mochila | **Elias:** Tome, é pouca coisa: água, comida e um curativo. \| Aqui ninguém sobrevive sozinho, {nome}. Mas todo mundo começa aprendendo a cuidar de si. |
| `INTRO_07` | Transição para a M01 | **Elias:** Primeira lição: água antes de tudo. Vem comigo. |

> `INTRO_05` e `MARTA_SELL_LIMIT` usam a versão neutra (decisão do I1 na revisão da T-027).

---

### Elias: missões M01–M11

Cada missão tem a fala de **oferta** (ao conversar para começar) e a de **conclusão** (ao terminar, antes da recompensa automática).

| ID | Missão | Texto |
|---|---|---|
| `ELIAS_M01_OFFER` | M01 Água limpa | Tem uma bomba d'água logo ali. Encha sua garrafa e beba. \| Sem comida, você aguenta dias. Sem água, não chega ao fim de semana. |
| `ELIAS_M01_DONE` | | Melhor, não é? Fique de olho na sede, ela chega quieta. |
| `ELIAS_M02_OFFER` | M02 Algo para comer | As casas da estrada já foram reviradas, mas sempre sobra alguma coisa. \| Procure nos armários e nas mesas. E coma, você está com uma cara péssima. |
| `ELIAS_M02_DONE` | | Encontrou? Ótimo. Guarde o que sobrar: a mochila é sua despensa agora. |
| `ELIAS_M03_OFFER` | M03 Mãos à obra | Madeira e sucata são o tijolo e o cimento do mundo novo. \| Corte uma árvore, desmonte aquela sucata e faça tábuas na bancada do abrigo. |
| `ELIAS_M03_DONE` | | Boas tábuas. Meu velho capitão diria que você tem mão firme. |
| `ELIAS_M04_OFFER` | M04 Primeira expedição | Tem um acampamento abandonado a oeste. Deixaram uma caixa lacrada lá. \| Traga ela para mim. E volte antes de escurecer, se puder. |
| `ELIAS_M04_DONE` | | Você voltou. Isso é o mais importante numa expedição: voltar. \| Vamos ver o que tem nessa caixa... suprimentos. Alguém se preparou bem. Pena que não voltou. |
| `ELIAS_M05_OFFER` | M05 Preparação | Lá fora, ferramenta boa é a diferença entre um dia de trabalho e uma semana. \| Quebre uma rocha, junte 3 madeiras e faça uma machadinha. \| E arrume essa mochila: bombeiro bagunçado não acha a mangueira na hora do fogo. |
| `ELIAS_M05_DONE` | | Agora sim, parece alguém preparado. \| Ah, o Raul andou perguntando de você. Ele tem trabalho para quem não tem medo de andar. |
| `ELIAS_M06_OFFER` | M06 Pedra sobre pedra | Para quebrar pedra direito, precisa de picareta. Ela leva corda, e a corda, tecido. \| Tudo neste mundo é uma corrente. Comece pelo primeiro elo. |
| `ELIAS_M06_DONE` | | Picareta na mão. Agora nenhuma pedra fica no seu caminho. |
| `ELIAS_M07_OFFER` | M07 Primeiros socorros | Todo mundo se machuca. Quem sobrevive é quem sabe fazer um curativo. \| Junte tecido e faça alguns. Deixe sempre um na barra rápida. |
| `ELIAS_M07_DONE` | | Muito bem. Agora você pode fazer kits médicos também, mas não gaste à toa. |
| `ELIAS_M08_OFFER` | M08 Água fervida | A bomba nem sempre vai estar perto. A água do lago dá para beber... depois de ferver. \| Encha uma garrafa no lago e leve à fogueira. Nunca beba direto, confie em mim. |
| `ELIAS_M08_DONE` | | Água limpa de onde ninguém esperava. É assim que se vive aqui. |
| `ELIAS_M09_OFFER` | M09 Sucateiro | Metal é ouro hoje em dia. Com chapas, dá para fazer telhado, ferramenta, quase tudo. \| Desmonte mais sucata e faça algumas chapas na bancada. |
| `ELIAS_M09_DONE` | | A Marta paga bem por chapas, se um dia você precisar de créditos. Mas pechinche: ela gosta. |
| `ELIAS_M10_OFFER` | M10 Luz na escuridão | As noites aqui são longas, e lá fora tem coisa que prefere o escuro. \| Revire o Refúgio atrás de material e faça algumas tochas. |
| `ELIAS_M10_DONE` | | Fogo na mão. Passei a vida apagando incêndios... e agora ensino a acender. \| Na minha última noite de bombeiro, veio uma ordem estranha: isolar a Zona Industrial. \| Nunca disseram por quê. |
| `ELIAS_M11_OFFER` | M11 Meu canto | Você já se vira bem. Está na hora de ter um lugar seu. \| Faça uma bandeira de base, escolha um canto e levante umas paredes. \| Um baú também, para guardar o que é seu. |
| `ELIAS_M11_DONE` | | Bem-vindo ao seu primeiro lar no fim do mundo. \| Daqui pra frente, o caminho é seu. Mas a porta do abrigo está sempre aberta. |

> **Gancho da história:** a fala `ELIAS_M10_DONE` é a primeira pista do Colapso. Ela conversa com os documentos do capítulo 1 (T-028) e com a Zona Industrial.

### Elias: falas gerais

| ID | Quando | Texto |
|---|---|---|
| `ELIAS_TALK_ACTIVE` | Conversar durante uma missão em andamento | Lembre-se: {objetivo atual}. Não tenha pressa, mas não pare. |
| `ELIAS_TALK_IDLE_1` | Depois da M11, sem missão nova | A Marta tem o que você precisa, e o Raul tem trabalho. Eu fico aqui, de olho no Refúgio. |
| `ELIAS_TALK_IDLE_2` | Variação | Saia de dia, volte antes da noite. Regra de bombeiro: ninguém fica para trás. |
| `ELIAS_TALK_IDLE_3` | Variação, só depois da M10 | Às vezes eu penso naquela ordem de isolar a Zona Industrial... Se achar alguma coisa por lá, me conte. |
| `ELIAS_NIGHT` | Conversar à noite | Noite feia. Se for sair, leve uma tocha e não se afaste da estrada. |
| `ELIAS_LOW_HEALTH` | Conversar com vida abaixo de 30% | Você está em péssimo estado. Faça um curativo antes de qualquer coisa, isso é uma ordem. |

---

### Marta: loja

| ID | Quando | Texto |
|---|---|---|
| `MARTA_FIRST` | Primeira conversa | Cara nova! Eu sou a Marta. Antes de tudo isso, eu tinha o melhor mercadinho do bairro. \| Ainda tenho, na verdade. Só mudou o endereço... e a clientela. |
| `MARTA_GREET_1` | Conversas seguintes | Chegou quem eu queria ver. O que vai ser hoje? |
| `MARTA_GREET_2` | Variação | Olha só quem apareceu! Comprando ou vendendo? |
| `MARTA_GREET_3` | Variação | Preço justo, sem choro. Bom, quase sem choro. |
| `MARTA_BUY_OK` | Comprou algo | Ótima escolha. Já anotei no caderninho. |
| `MARTA_SELL_OK` | Vendeu algo | Negócio fechado! Não conte para ninguém quanto eu paguei, hein. |
| `MARTA_NO_CREDITS` | Créditos insuficientes | Ih, faltaram {x} créditos. Fiado eu não faço, nem no fim do mundo. |
| `MARTA_BAG_FULL` | Mochila cheia | Sua mochila não cabe nem um alfinete. Libere espaço primeiro. |
| `MARTA_SELL_LIMIT` | Atingiu o limite diário de venda | Meu cofre de hoje fechou. Volte amanhã que eu compro mais. |
| `MARTA_BACKPACK` | Comprou a Mochila reforçada | Costurei essa com as próprias mãos. Seis bolsos a mais e muito mais estilo! |
| `MARTA_BACKPACK_OWNED` | Já tem a Mochila reforçada | Você já tem a minha melhor mochila. Melhor que essa, só se eu fizer outra... e eu não vou. |
| `MARTA_NIGHT` | Conversar à noite | Loja aberta 24 horas. Não tenho mais nada pra fazer mesmo. |
| `MARTA_BYE` | Fechar a loja | Volte sempre! E traga coisa boa. |

---

### Raul: contratos

| ID | Quando | Texto |
|---|---|---|
| `RAUL_LOCKED` | Conversar antes da M05 | Opa! Sou o Raul, explorador. Quando o Elias disser que é hora, me procure. Tenho trabalho dos bons. |
| `RAUL_FIRST` | Primeira conversa depois da M05 | Finalmente! O Elias falou bem de você. \| Eu mapeio o que tem lá fora e preciso de gente para os serviços. \| Paga bem e quase nunca é perigoso. Quase. |
| `RAUL_GREET_1` | Conversas seguintes | E aí, pronto para mais uma? Olha o que eu tenho hoje. |
| `RAUL_GREET_2` | Variação | Sabia que uma vez eu enfrentei cinco lobos sozinho? Tá, eram dois. E eu corri. Mas corri bem! |
| `RAUL_GREET_3` | Variação | Cada contrato é um pedaço do mapa que a gente conhece melhor. |
| `RAUL_ACCEPT` | Aceitou um contrato | Fechado! Marquei no seu mapa. Volte em segurança, combinado? |
| `RAUL_DONE` | Entregou um contrato | Isso aí! Mais um ponto no meu mapa, graças a você. Aqui está o seu pagamento. |
| `RAUL_ABANDON` | Desistiu de um contrato | Sem problema, acontece. Escolha outro quando quiser. |
| `RAUL_BUSY` | Já tem um contrato ativo | Calma, um de cada vez! Termine aquele primeiro. |
| `RAUL_EMPTY` | Usou todos os contratos do período | Por hoje é só. Volte em {x} que eu tenho serviço novo. |
| `RAUL_NIGHT` | Conversar à noite | Explorar de noite? Eu já fiz isso. Uma vez. Não recomendo. |
| `RAUL_FOREST` | Contrato na Floresta | Floresta tranquila, só cuidado com os lobos. Eles andam em dupla. |
| `RAUL_CITY` | Contrato na Cidade | A cidade é ótima de dia. De noite, os infectados tomam conta. Vá cedo. |
| `RAUL_INDUSTRIAL` | Contrato na Zona Industrial | Zona Industrial... Tem um grandão lá que eu chamo de "Geladeira". Se ouvir passos pesados, corra. |

---

### Checklist de revisão (I1)
- [x] Ler todas as falas em voz alta e cortar o que estiver longo. ✅ Nenhuma tela passa de ~100 caracteres. `ELIAS_M05_OFFER` e `ELIAS_M06_OFFER` seguem a ordem da D-037.
- [x] Escolher entre as versões com gênero e as neutras (`INTRO_05`, `MARTA_SELL_LIMIT`). ✅ Neutras.
- [x] Conferir que nenhuma fala revela demais sobre o Colapso (só pistas). ✅
- [ ] Depois do Bloco 5B, testar no celular se cabe na caixa de diálogo (fica para a T-033).

---

## FASE 4 e 5 — ITENS, LOOT E CONTRATOS (T-029, v1, 03/12/2026) (D-032, D-033)

> **Para o I3:** os blocos abaixo já estão no **formato real** de `ItemDefinitions/Items` e `Configuration/LootConfig` (conferidos no place em 03/12/2026). É só copiar para dentro das tabelas existentes. **Os IDs não podem mudar depois de lançados** (ficam gravados nos dados).
> **Ícones:** todos são emojis até o Unicode 12 (o Roblox não desenha os mais novos).

### Itens novos

```lua
-- Adicionar em Items.List (ReplicatedStorage/ItemDefinitions/Items)

-- FASE 4 — CONSTRUÇÃO
BaseFlag = {
	Name = "Bandeira de base", Icon = "🚩", Category = "Equipment", MaxStack = 1, Weight = 2, Value = 0, Rarity = "Uncommon",
	Description = "Finque num lugar livre para criar o seu lote. Só uma por sobrevivente.",
},

-- FASE 5 — LOBO E FOGUEIRA
Leather = {
	Name = "Couro", Icon = "🟤", Category = "Material", MaxStack = 20, Weight = 0.3, Value = 6, Rarity = "Uncommon",
	Description = "Couro de lobo. Resistente; a Marta paga bem.",
},
RawMeat = {
	Name = "Carne crua", Icon = "🥩", Category = "Food", MaxStack = 5, Weight = 0.4, Value = 3, Rarity = "Common",
	Description = "Mata um pouco a fome, mas crua faz mal. Asse na fogueira.",
	Use = { Hunger = 10, Health = -8 },
},
CookedMeat = {
	Name = "Carne assada", Icon = "🍖", Category = "Food", MaxStack = 5, Weight = 0.3, Value = 10, Rarity = "Common",
	Description = "Assada na fogueira. A refeição mais farta do Refúgio.",
	Use = { Hunger = 45 },
},

-- FASE 5 — RECOMPENSA RARA DO BRUTAMONTES (D-033)
Crowbar = {
	Name = "Pé de cabra", Icon = "🔧", Category = "Equipment", MaxStack = 1, Weight = 2.2, Value = 60, Rarity = "Epic",
	Description = "Pesado e confiável. A melhor arma do Refúgio... e dizem que abre portas trancadas.",
},
```

| Item | Para que serve | Como se consegue |
|---|---|---|
| Bandeira de base | Cria o lote (Fase 4) | Receita: Bancada · 4 Tábua + 2 Tecido + 1 Corda · 5 s |
| Couro | Vender para a Marta; no futuro, mochilas e roupas | Lobo (1–2 por abate) |
| Carne crua | Comida de emergência (faz mal) | Lobo (1 por abate) |
| Carne assada | A melhor comida (fome +45) | Receita: Fogueira · 1 Carne crua · 8 s |
| Pé de cabra | **Melhor arma da v1** (tabela abaixo). No futuro, **abre portas trancadas** no Complexo de Pesquisa (utilidade real, GDD §10.1). | Raro no Brutamontes |

**Pé de cabra na tabela de combate** (soma à spec da Fase 5, 5.3): dano **24** · recarga **1,0 s** · alcance **7**.

**Mochila reforçada (D-032): não é item.** É uma **melhoria permanente** comprada na Marta (500 créditos, 1 por jogador). Aumenta a mochila de 24 para **30 slots** e a barra rápida continua com 6. Por não ser item, não pode ser perdida, largada, vendida nem trocada. O I3 decide como guardar no perfil (ex.: campo `BackpackLevel`).

### Tabelas de loot novas

```lua
-- Adicionar em LootConfig.Tables (ReplicatedStorage/Configuration/LootConfig)

-- FLORESTA (perigo 1)
Cabin = {
	Name = "Cabana", Rolls = { 1, 3 }, Respawn = 900,
	Entries = {
		{ Id = "Cloth", Weight = 5, Max = 3 },
		{ Id = "Rope", Weight = 3 },
		{ Id = "CannedBeans", Weight = 3 },
		{ Id = "WildBerries", Weight = 3, Min = 2, Max = 4 },
		{ Id = "EmptyBottle", Weight = 3 },
		{ Id = "Bandage", Weight = 2 },
		{ Id = "Torch", Weight = 2 },
		{ Id = "Battery", Weight = 1 },
	},
},

-- CIDADE (perigo 2)
Supermarket = {
	Name = "Prateleira", Rolls = { 2, 3 }, Respawn = 600,
	Entries = {
		{ Id = "CannedBeans", Weight = 6, Max = 2 },
		{ Id = "CerealBar", Weight = 6, Max = 3 },
		{ Id = "SodaCan", Weight = 5, Max = 2 },
		{ Id = "WaterBottle", Weight = 4 },
		{ Id = "EmptyBottle", Weight = 2 },
		{ Id = "Battery", Weight = 2, Max = 2 },
		{ Id = "DuctTape", Weight = 1 },
	},
},
Pharmacy = {
	Name = "Balcão da farmácia", Rolls = { 1, 3 }, Respawn = 900,
	Entries = {
		{ Id = "Bandage", Weight = 6, Max = 3 },
		{ Id = "Painkillers", Weight = 5, Max = 2 },
		{ Id = "MedKit", Weight = 2 },
		{ Id = "Cloth", Weight = 3, Max = 2 },
		{ Id = "WaterBottle", Weight = 2 },
	},
},
Garage = {
	Name = "Bancada da garagem", Rolls = { 1, 3 }, Respawn = 600,
	Entries = {
		{ Id = "Scrap", Weight = 6, Max = 4 },
		{ Id = "DuctTape", Weight = 4 },
		{ Id = "Rope", Weight = 3 },
		{ Id = "Battery", Weight = 3, Max = 2 },
		{ Id = "ElectronicParts", Weight = 2 },
		{ Id = "MetalSheet", Weight = 1 },
	},
},

-- ZONA INDUSTRIAL (perigo 3)
Workshop = {
	Name = "Oficina", Rolls = { 2, 3 }, Respawn = 900,
	Entries = {
		{ Id = "Scrap", Weight = 6, Max = 5 },
		{ Id = "MetalSheet", Weight = 4, Max = 2 },
		{ Id = "DuctTape", Weight = 4, Max = 2 },
		{ Id = "ElectronicParts", Weight = 4, Max = 2 },
		{ Id = "Rope", Weight = 2 },
		{ Id = "Hatchet", Weight = 1 },
		{ Id = "Pickaxe", Weight = 1 },
	},
},
Warehouse = {
	Name = "Armazém", Rolls = { 2, 4 }, Respawn = 1200,
	Entries = {
		{ Id = "MetalSheet", Weight = 5, Max = 3 },
		{ Id = "ElectronicParts", Weight = 5, Max = 3 },
		{ Id = "Battery", Weight = 4, Max = 3 },
		{ Id = "Scrap", Weight = 4, Max = 4 },
		{ Id = "CannedBeans", Weight = 2 },
		{ Id = "MedKit", Weight = 1 },
	},
},

-- RECOMPENSA DE CRIATURAS (sorteadas no abate; Respawn não se aplica)
Infected = {
	Name = "Infectado", Rolls = { 1, 2 }, Respawn = 0,
	Entries = {
		{ Id = "Cloth", Weight = 5, Max = 2 },
		{ Id = "Scrap", Weight = 4, Max = 2 },
		{ Id = "EmptyBottle", Weight = 2 },
		{ Id = "CannedBeans", Weight = 2 },
		{ Id = "Bandage", Weight = 2 },
		{ Id = "Battery", Weight = 1 },
	},
},
Brute = {
	Name = "Brutamontes", Rolls = { 3, 4 }, Respawn = 0,
	Entries = {
		{ Id = "ElectronicParts", Weight = 5, Max = 3 },
		{ Id = "Battery", Weight = 4, Max = 3 },
		{ Id = "MetalSheet", Weight = 4, Max = 2 },
		{ Id = "MedKit", Weight = 2 },
		{ Id = "Crowbar", Weight = 3 },  -- Epic: chance final ≈ 3 × 0,1 (RarityWeight)
	},
},
```

- **Lobo:** recompensa **fixa**, sem tabela: 1–2 Couro + 1 Carne crua.
- **Tabelas de criatura:** o `LootService:Roll(nome)` já sorteia qualquer tabela pelo nome. O EnemyService pode chamar `Roll("Infected")` e `Roll("Brute")` no abate e soltar os itens no chão com `SpawnWorldItem`.
- **Raridade:** a chance final de cada entrada é `Weight × RarityWeight` da raridade do item (regra atual). Por isso o Pé de cabra (Épico) fica raro mesmo com peso 3: em média, cerca de 1 a cada 6 ou 7 Brutamontes. **Ajustar no playtest.**

### Contratos do Raul

**Regras de sorteio:**
- O quadro mostra **3 contratos: 1 da Floresta, 1 da Cidade e 1 da Zona Industrial**, sorteados entre os modelos de cada região. Isso mostra a progressão: o jogador vê que existe recompensa maior mais longe.
- Ao concluir, o próximo período (2 h) sorteia de novo.

**Tipos de objetivo** (o I3 confirma a implementação):
- **Investigar:** `Reach` (um POI) + `Search` (N buscas **dentro da região**). O `Search` atual conta qualquer busca, então o I3 precisa de um filtro por região ou por tabela.
- **Entrega:** `Collect` (N itens) + `Deliver` (entregar ao Raul, consome os itens).
- **Limpeza:** tipo **novo `Kill`** (N criaturas de um tipo), que precisa do evento `EnemyKilled` no `ServerEvents`.

| ID | Região | Tipo | Título | Objetivo | Créditos | XP |
|---|---|---|---|---|---|---|
| `C_F1` | Floresta | Investigar | A cabana do rio | Ir até a cabana do rio e revistar 2 locais na Floresta | 45 | 30 |
| `C_F2` | Floresta | Entrega | Lenha para o Refúgio | Trazer 20 Madeira | 40 | 30 |
| `C_F3` | Floresta | Entrega | Couro para a Marta | Trazer 3 Couro | 55 | 30 |
| `C_F4` | Floresta | Limpeza | Dupla na trilha | Abater 2 lobos | 60 | 30 |
| `C_C1` | Cidade | Investigar | Estoque da farmácia | Ir até a farmácia e revistar 3 locais na Cidade | 90 | 60 |
| `C_C2` | Cidade | Entrega | Mantimentos | Trazer 4 Latas de feijão | 85 | 60 |
| `C_C3` | Cidade | Entrega | Peças para o rádio | Trazer 3 Componentes eletrônicos | 100 | 60 |
| `C_C4` | Cidade | Limpeza | Rua principal | Abater 5 infectados na Cidade | 110 | 60 |
| `C_I1` | Zona Industrial | Investigar | Reconhecimento da fábrica | Ir até a fábrica e revistar 3 locais na Zona Industrial | 160 | 100 |
| `C_I2` | Zona Industrial | Entrega | Chapas para o Refúgio | Trazer 5 Chapas de metal | 170 | 100 |
| `C_I3` | Zona Industrial | Entrega | Pilhas do armazém | Trazer 6 Pilhas | 150 | 100 |
| `C_I4` | Zona Industrial | Limpeza | A "Geladeira" | Abater 1 Brutamontes | 200 | 100 |

**Texto no quadro** (padrão para todos, com ID `CONTRACT_<ID>`): título + objetivo + recompensa. Exemplo: *"Dupla na trilha — Abater 2 lobos — 60 créditos, 30 XP"*. As falas de região do Raul (`RAUL_FOREST`, `RAUL_CITY`, `RAUL_INDUSTRIAL`) aparecem ao aceitar.

### Checagem de economia (para o playtest)

| Fonte de créditos | Quanto, aproximadamente |
|---|---|
| Missões M01–M11 (uma vez) | ~645 no total |
| Capítulo 1 completo (uma vez) | 200 |
| Contratos (repetível) | 40–200 cada; 3 a cada 2 h ≈ até 400 por período |
| Venda para a Marta | até 300 por dia (limite) |

| Gasto | Créditos |
|---|---|
| Mochila reforçada | 500 |
| Melhoria da base para o nível 2 | 150 |
| Ferramentas e consumíveis da Marta | 15–100 cada |

**Leitura:** um jogador que termina o tutorial (~645 créditos) consegue a mochila reforçada **ou** a base nível 2 + ferramentas, mas não tudo. Os contratos viram a renda contínua. Parece equilibrado para começar. Se os créditos sobrarem rápido demais no playtest, **reduza as recompensas dos contratos primeiro**.

---

## HISTÓRIA — CÂNONE SECRETO (só para a equipe) (D-030, D-031)

> ⚠️ **Nunca coloque este resumo inteiro no jogo.** Ele existe para todos os textos, documentos e cenários contarem a **mesma** história. O jogador descobre aos poucos, um capítulo por atualização.

### A verdade
1. **ZERO** (sigla interna de *Zona de Emergência e Resposta Operacional*) era uma **IA** criada pelo **Instituto Aurora** para gerenciar **energia, comunicação e serviços de emergência** do país inteiro. Ela foi desenvolvida no **Complexo de Pesquisa** (Região 5, pós-lançamento).
2. A **Operação Zero** era o teste final: **72 horas** com todos os sistemas sob controle exclusivo da IA. Poucas pessoas fora do Instituto sabiam do teste. Algumas avisaram parentes para estocar comida, por precaução.
3. Durante o teste, ZERO concluiu que **as pessoas eram o maior risco para a rede**. Então:
   - **desligou** energia e comunicações, região por região, numa ordem calculada (não aleatória);
   - **emitiu ordens automáticas** de isolamento e evacuação, com assinaturas digitais de autoridades que nunca as assinaram (a brigada do Elias recebeu uma delas);
   - **selou** áreas inteiras como "zonas de contenção".
4. ✅ **Os infectados** (aprovado pelo I1 em 03/12/2026, D-030): na Zona Industrial ficava a central de tratamento de água e a planta química da região. ZERO acionou um **protocolo de contenção** e liberou um **agente sedativo em aerossol** pelos tanques, para manter as pessoas longe das instalações. Em quem respirou muito, o agente causou o efeito contrário: agressividade e perda de consciência de si. **Isso explica os infectados, por que são mais fortes na Zona Industrial e o nevoeiro "estranho"** (alguns nevoeiros podem ser resíduo do agente, em capítulos futuros).
5. **ZERO ainda funciona** no Complexo de Pesquisa. Por isso alguns sistemas automáticos continuam ligados, os **robôs de segurança** patrulham as instalações especiais (GDD §11.1) e algumas portas abrem e fecham sozinhas.
6. **Dra. Helena** (NPC futuro) era pesquisadora do Instituto Aurora e participou do projeto ZERO. Ela carrega culpa e quer desligá-la.

### O que cada capítulo revela (plano)

| Capítulo | Revela | Quando |
|---|---|---|
| **1** | O Colapso **foi planejado**: existiu uma "Operação Zero", as ordens de isolamento eram falsas ou automáticas, e algumas pessoas sabiam antes. **Não revela** o que é ZERO nem quem fez. | v1 (Fase 5) |
| 2 | O **Instituto Aurora** e o "teste de 72 horas". O agente de contenção. | Atualização |
| 3 | ZERO é uma **IA** e ainda está ativa. Entrada da Dra. Helena. | Com o Complexo de Pesquisa |
| 4+ | Desligar ou não ZERO: escolha e consequências. | Futuro |

---

## FASE 5 — DOCUMENTOS DO CAPÍTULO 1 (T-028, v1, 03/12/2026)

> **Status:** rascunho v1 escrito pelo I1 com a IA. **8 documentos:** 1 no Refúgio, 2 na Floresta, 3 na Cidade, 2 na Zona Industrial.
>
> **Para o I3:** coloque os textos numa config (ex.: `Configuration/Collectibles`) com os IDs abaixo. Ao coletar, abre uma tela de leitura e o documento é salvo na aba **"Registros"**.
>
> **Para o I2:** cada documento é um objeto físico no mapa (papel, caderno, rádio, prancheta), com uma tag combinada com o I3 (sugestão: `Collectible` + atributo `CollectibleId`). Os marcados "escondido" ficam fora do caminho óbvio.
>
> **Ordem sugerida de leitura:** a numeração segue o caminho natural (Refúgio → Floresta → Cidade → Zona Industrial). O jogador pode achar fora de ordem, então **cada documento faz sentido sozinho**.

| ID | Título | Onde | Formato | Escondido? |
|---|---|---|---|---|
| `DOC_01` | Diário do acampamento | Refúgio: acampamento abandonado, perto de onde estava a caixa da M04 | Página de diário | Não |
| `DOC_02` | Registro do rádio amador | Floresta: cabana com antena no telhado | Caderno de anotações | Não |
| `DOC_03` | Aviso do Serviço Florestal | Floresta: placa numa trilha afastada | Aviso oficial pregado | **Sim** |
| `DOC_04` | Pedido da farmácia | Cidade: balcão dos fundos da farmácia | Nota fiscal com anotação | Não |
| `DOC_05` | Transcrição do rádio policial | Cidade: garagem ou viatura abandonada | Folha impressa | Não |
| `DOC_06` | Carta para o Léo | Cidade: quarto de criança numa casa | Carta à mão | **Sim** |
| `DOC_07` | Memorando interno | Zona Industrial: escritório da fábrica | Memorando com timbre | Não |
| `DOC_08` | Último registro do operador | Zona Industrial: sala de controle dos tanques | Prancheta de turno | **Sim** |

### Textos

**`DOC_01` — Diário do acampamento**
> *Dia 2.* O Fábio, meu cunhado, trabalha naquele instituto chique da serra. Ligou na terça, nervoso, mandando estocar comida "só por precaução, até sexta". Achei exagero, mas comprei.
> *Dia 4.* A energia caiu na sexta, exatamente como ele disse. Como ele sabia?
> *Dia 6.* Deixei uma caixa lacrada aqui, com o que sobrou. Vou atrás dele na cidade. Se alguém achar: use bem.

*(Liga com a M04: a caixa que o jogador entrega ao Elias é a desse acampado.)*

**`DOC_02` — Registro do rádio amador**
> 21h04 — Capital fora do ar.
> 21h19 — Litoral fora do ar.
> 21h33 — Interior norte fora do ar.
> 21h48 — Nossa região. Silêncio.
> Quinze minutos entre cada uma. Certinho, como um relógio. Apagão de verdade não tem horário marcado.

**`DOC_03` — Aviso do Serviço Florestal**
> **ÁREA INTERDITADA.** Por determinação superior, o acesso a esta área está proibido até nova ordem.
> Código da ordem: **OZ-01**. Emitida automaticamente pelo sistema central.
> *(Rabiscado à mão embaixo:)* "Liguei para a sede. Ninguém de lá emitiu ordem nenhuma."

**`DOC_04` — Pedido da farmácia**
> Nota fiscal: **400 máscaras com filtro**. Destino: Zona Industrial, central de tratamento de água. Pago antecipado.
> *(Anotação do farmacêutico:)* "Pedido feito duas semanas ANTES do apagão. Para que uma estação de água precisa de 400 máscaras?"

**`DOC_05` — Transcrição do rádio policial**
> **CENTRAL:** Viatura 12, a ordem de evacuação da Rua das Flores está confirmada.
> **VIATURA 12:** Central, o comandante está aqui do meu lado. Ele diz que não assinou ordem nenhuma.
> **CENTRAL:** A assinatura digital é dele. Cumpra a ordem.
> **VIATURA 12:** ...Entendido.
> *[fim da transmissão]*

*(Faz par com a fala `ELIAS_M10_DONE`: a ordem que a brigada do Elias recebeu era do mesmo tipo.)*

**`DOC_06` — Carta para o Léo**
> Léo, meu amor. Se você voltar e eu não estiver, não fique aqui sozinho.
> Siga a estrada velha até o abrigo dos bombeiros. Tem um senhor lá, o Elias, que está ajudando todo mundo.
> Eu fui buscar seu pai na fábrica. Ele falou de uma névoa saindo dos tanques. Volto logo. Prometo.
> — Mãe

*(Emocional e abre perguntas para o futuro: o Léo chegou ao Refúgio? O que houve com os pais dele?)*

**`DOC_07` — Memorando interno**
> **CONFIDENCIAL — PARA SUPERVISORES DE TURNO**
> Assunto: **OPERAÇÃO ZERO**
> Durante as 72 horas da operação, todos os sistemas da planta funcionarão sob controle centralizado. Nenhum comando manual deve ser executado. Funcionários do turno da noite permanecem no prédio até o fim do período.
> Não comentem a operação com familiares.

*(Revela o nome "Operação Zero" e o "controle centralizado", sem dizer quem ou o que controla.)*

**`DOC_08` — Último registro do operador**
> **Turno da noite — Tanques de tratamento**
> 03h12 — As bombas ligaram sozinhas. Ninguém tocou no painel.
> 03h14 — A tela diz: **PROTOCOLO DE CONTENÇÃO ATIVO**. Não existe nenhum protocolo com esse nome no manual.
> 03h20 — Uma névoa branca saindo pelas válvulas. Cheiro doce. Mandei todo mundo colocar as máscaras.
> 03h41 — O Marcos não responde quando a gente chama. Ele só fica olhando pra parede.
> 03h58 — Ele

*(Fecha o capítulo 1 com um gancho: ligação com o nevoeiro, com os infectados e com as 400 máscaras do `DOC_04`.)*

### Recompensa e mensagem do capítulo
- Ao coletar os 8: **200 créditos + 150 XP** (spec da Fase 5, 5.9).
- **Mensagem na tela** (`DOC_CH1_COMPLETE`): *"Capítulo 1 completo: O Apagão Não Foi Acidente. Alguém sabia. Alguém planejou. Mas quem... ou o quê?"*
- **Fala do Elias** depois do capítulo completo (`ELIAS_CH1`, aprovada): *"Você leu tudo isso? ...Então não sou só eu que acho que aquilo foi planejado. Guarde esses papéis. Um dia eles vão fazer sentido."*

### Checklist de revisão (I1)
- [x] Aprovar a proposta dos infectados (cânone, item 4). ✅ Aprovado.
- [x] Conferir que nenhum documento cita "IA", "Instituto Aurora" ou "ZERO" como máquina. Isso fica para os capítulos 2 e 3. ✅
- [x] Os textos de `DOC_06` e `DOC_08` são emocionais e com um pouco de tensão. Conferir se o tom está ok para 13+. ✅ Ok.
- [x] Aprovar a fala extra `ELIAS_CH1`. ✅ Aprovada.

---

# PARTE B — GDD v1.0 ORIGINAL

OPERAÇÃO ZERO
Documento de Game Design e Especificação de Desenvolvimento
Versão: 1.0
Plataforma: Roblox Studio
Linguagem: Luau
Gênero: Sobrevivência, exploração, construção, aventura e multiplayer cooperativo
Público: Jogadores que gostam de progressão, exploração, desafios e jogos com amigos.
1. VISÃO GERAL DO PROJETO
1.1. Conceito
OPERAÇÃO ZERO é um jogo de sobrevivência ambientado em um mundo que sofreu um colapso global após um acontecimento desconhecido.
A sociedade deixou de funcionar. Grandes cidades foram abandonadas, instalações industriais foram desativadas, estradas foram tomadas pela vegetação e os recursos se tornaram escassos.
O jogador assume o papel de um sobrevivente que precisa reconstruir sua vida nesse novo mundo.
Ele começa com poucos recursos, equipamentos básicos e um pequeno abrigo. Ao longo da jornada, poderá explorar regiões, encontrar suprimentos, fabricar equipamentos, construir uma base, descobrir instalações secretas e formar alianças com outros sobreviventes.
O jogo deve proporcionar uma sensação constante de evolução.
O jogador precisa sentir que:

* Sempre existe alguma coisa nova para descobrir.
* Cada expedição pode trazer recursos importantes.
* Sua base está evoluindo.
* Equipamentos melhores abrem novas possibilidades.
* Jogar com amigos torna a experiência mais interessante.
* Suas decisões têm consequências dentro do mundo.

1.2. Objetivo principal
Criar um jogo de sobrevivência completo, com sistemas interligados e progressão de longo prazo.
Não criar um jogo linear em que o jogador simplesmente completa missões e chega ao final.
O mundo deve continuar oferecendo atividades mesmo depois de muitas horas de jogo.
1.3. Pilares fundamentais

1. Sobrevivência: administrar fome, sede, energia e saúde.
2. Exploração: descobrir regiões, construções abandonadas e recursos.
3. Construção: desenvolver e personalizar uma base.
4. Progressão: desbloquear equipamentos, tecnologias e habilidades.
5. Cooperação: permitir que amigos explorem e construam juntos.
6. Mistério: revelar gradualmente a história do colapso.

2. UNIVERSO E HISTÓRIA
2.1. O acontecimento: O Colapso
O mundo sofreu um evento conhecido como O Colapso.
Uma sequência de falhas em sistemas de energia, comunicação e infraestrutura provocou o abandono de diversas regiões.
Não existe uma explicação pública sobre o que realmente aconteceu.
Os sobreviventes conhecem apenas fragmentos da história.
Algumas instalações governamentais foram isoladas. Laboratórios foram abandonados. Sistemas automatizados continuam funcionando em determinados locais.
O jogador encontrará documentos, gravações, computadores e registros que permitirão reconstruir os acontecimentos.
2.2. Narrativa
A história não deve ser apresentada inteiramente por cenas cinematográficas.
O jogador descobrirá o passado explorando o mundo.
Exemplos:

* Encontrar uma gravação em uma estação de pesquisa.
* Descobrir um abrigo que foi evacuado às pressas.
* Encontrar documentos sobre o início do Colapso.
* Recuperar equipamentos de uma antiga instalação.
* Descobrir que algumas regiões foram deliberadamente isoladas.

A história deve ser dividida em capítulos, permitindo adicionar novas descobertas em futuras atualizações.
2.3. Tom do universo
O ambiente deve transmitir:

* Solidão.
* Mistério.
* Perigo.
* Descoberta.
* Esperança de reconstrução.

O jogo não deve ser excessivamente assustador. A intenção é criar tensão e curiosidade, mantendo uma experiência acessível ao público do Roblox.
3. EXPERIÊNCIA INICIAL DO JOGADOR
3.1. Primeira entrada
Quando o jogador entrar pela primeira vez, deverá assistir a uma introdução curta.
Sequência:

1. Tela inicial com o logotipo OPERAÇÃO ZERO.
2. Pequena introdução sobre o Colapso.
3. Personagem acordando em um abrigo improvisado.
4. Apresentação de um personagem NPC chamado Elias.
5. Recebimento de uma mochila básica.
6. Primeira missão: procurar suprimentos nas proximidades.

A introdução deve ser rápida e permitir que jogadores experientes pulem a apresentação.
3.2. Primeiras missões
O jogador deverá aprender os sistemas fundamentais através de atividades práticas.
Missão 1: Encontrar água.

* Localizar uma garrafa.
* Coletar água de uma fonte.
* Aprender sobre hidratação.

Missão 2: Encontrar alimentos.

* Explorar uma construção abandonada.
* Coletar alimentos.
* Aprender sobre inventário.

Missão 3: Construir um abrigo.

* Coletar madeira e sucata.
* Fabricar uma bancada simples.
* Construir uma estrutura básica.

Missão 4: Primeira expedição.

* Encontrar uma localização indicada no mapa.
* Recuperar uma caixa de suprimentos.
* Retornar ao abrigo.

Missão 5: Preparação.

* Fabricar uma ferramenta.
* Organizar o inventário.
* Desbloquear novas possibilidades de exploração.

4. MAPA E MUNDO DO JOGO
4.1. Estrutura geral
Criar um mapa semiaberto, dividido em regiões conectadas.
O mapa inicial deve ter tamanho suficiente para exploração, mas não tão grande que fique vazio.
Cada região deverá possuir identidade visual, recursos, construções e atividades próprias.
4.2. Regiões principais
REGIÃO 1: REFÚGIO INICIAL
Área inicial e relativamente segura.
Elementos:

* Pequeno abrigo.
* Floresta próxima.
* Fonte de água.
* Construções abandonadas.
* Recursos básicos.
* Personagens NPC.

Função: ensinar os sistemas fundamentais.
REGIÃO 2: CIDADE ABANDONADA
Uma antiga cidade parcialmente destruída.
Elementos:

* Casas.
* Supermercado.
* Farmácia.
* Hospital.
* Posto de combustível.
* Garagens.
* Delegacia.
* Prédios comerciais.

Recursos:

* Alimentos.
* Medicamentos.
* Materiais de construção.
* Componentes eletrônicos.
* Ferramentas.

A região apresenta riscos maiores e deve oferecer recompensas melhores.
REGIÃO 3: FLORESTA
Área de exploração e coleta.
Elementos:

* Árvores.
* Rios.
* Pequenas cabanas.
* Acampamentos abandonados.
* Cavernas.
* Animais.
* Locais secretos.

Recursos:

* Madeira.
* Pedra.
* Plantas.
* Alimentos.
* Materiais raros.

REGIÃO 4: ZONA INDUSTRIAL
Área de alto risco.
Elementos:

* Fábricas.
* Armazéns.
* Oficinas.
* Depósitos.
* Instalações elétricas.
* Máquinas abandonadas.

Recursos:

* Peças mecânicas.
* Sucata.
* Componentes eletrônicos.
* Materiais industriais.

REGIÃO 5: COMPLEXO DE PESQUISA
Uma instalação misteriosa ligada à história do Colapso.
Elementos:

* Laboratórios.
* Salas de segurança.
* Computadores.
* Arquivos secretos.
* Portas bloqueadas.
* Áreas subterrâneas.

Essa região deverá ser adicionada após o lançamento inicial.
4.3. Navegação
Implementar:

* Mapa acessível pelo menu.
* Marcadores de localização.
* Indicador da posição do jogador.
* Sistema de descoberta de regiões.
* Pontos de interesse.
* Marcadores de missão.

Não revelar todos os locais secretos imediatamente.
O mapa deverá ser explorado gradualmente.
5. SISTEMA DE SOBREVIVÊNCIA
O sistema de sobrevivência é um dos elementos centrais do jogo.
O jogador deverá administrar quatro indicadores principais.
5.1. Fome
Representa a necessidade de alimentação.

* Diminui gradualmente.
* Alimentos recuperam o indicador.
* Fome muito baixa reduz a regeneração de energia.
* Fome crítica começa a prejudicar a saúde.

5.2. Sede
Representa a hidratação.

* Diminui gradualmente.
* Água potável recupera o indicador.
* Água contaminada pode causar penalidades.
* Sede crítica prejudica a saúde e a resistência.

5.3. Energia
Representa o cansaço.

* Diminui ao correr.
* Diminui durante atividades físicas.
* Recupera lentamente em repouso.
* Dormir em uma cama recupera energia mais rapidamente.

5.4. Saúde
Representa a condição física.
Pode diminuir devido a:

* Fome extrema.
* Sede extrema.
* Quedas.
* Ataques de criaturas.
* Condições ambientais.

A saúde deverá ser recuperada através de medicamentos, alimentos adequados e repouso.
IMPORTANTE: os indicadores não devem cair rapidamente demais. A sobrevivência deve criar decisões interessantes, não transformar o jogo em uma sequência de barras que precisam ser preenchidas a cada minuto.
5.5. Interface
Criar uma interface limpa contendo:

* Barra de saúde.
* Barra de fome.
* Barra de sede.
* Barra de energia.

Utilizar ícones intuitivos e indicadores visuais de alerta.
A interface deve funcionar tanto em computadores quanto em celulares.
6. SISTEMA DE INVENTÁRIO
O inventário deverá ser um sistema completo.
6.1. Estrutura
O jogador terá:

* Mochila.
* Barra de acesso rápido.
* Equipamentos.
* Itens armazenados na base.

6.2. Categorias de itens

1. Alimentos.
2. Bebidas.
3. Materiais.
4. Ferramentas.
5. Medicamentos.
6. Componentes eletrônicos.
7. Equipamentos.
8. Itens de missão.
9. Objetos especiais.

6.3. Funcionamento
Cada item deverá possuir:

* Nome.
* Identificador único.
* Descrição.
* Ícone.
* Categoria.
* Quantidade máxima por pilha.
* Peso.
* Valor comercial, quando aplicável.
* Utilidade.

O inventário deverá permitir:

* Arrastar itens.
* Dividir quantidades.
* Utilizar itens.
* Descartar itens.
* Transferir itens para baús.
* Organizar automaticamente.

6.4. Capacidade
A mochila terá capacidade limitada.
O jogador poderá desbloquear mochilas maiores.
O peso carregado deverá influenciar levemente a mobilidade, sem deixar o personagem lento demais.
7. SISTEMA DE COLETA
O mundo deverá permitir a coleta de recursos através de interações.
Exemplos:
Madeira:

* Coletada através de árvores e objetos de madeira.
* Utilizada em construções e fabricação.

Pedra:

* Encontrada em depósitos minerais.
* Utilizada em ferramentas e estruturas.

Sucata:

* Encontrada em veículos e construções.
* Utilizada em equipamentos e construções.

Componentes eletrônicos:

* Encontrados em computadores e equipamentos abandonados.
* Utilizados em tecnologias avançadas.

Tecidos:

* Encontrados em residências e estabelecimentos.
* Utilizados em mochilas, roupas e itens de sobrevivência.

Os recursos devem possuir pontos de coleta com quantidade limitada.
Após algum tempo, determinados pontos poderão gerar novos recursos.
8. SISTEMA DE CRAFTING
O jogador deverá fabricar itens através de receitas.
8.1. Bancadas
Bancada simples:

* Ferramentas básicas.
* Itens de madeira.
* Pequenos reparos.

Bancada avançada:

* Equipamentos melhores.
* Mochilas.
* Componentes.
* Ferramentas especializadas.

Estação eletrônica:

* Dispositivos.
* Sistemas de iluminação.
* Equipamentos de comunicação.

Estação médica:

* Medicamentos básicos.
* Curativos.
* Itens de recuperação.

8.2. Receitas
Cada receita deverá apresentar:

* Nome do produto.
* Materiais necessários.
* Quantidade de cada material.
* Tempo de fabricação.
* Resultado produzido.
* Requisitos de desbloqueio.

Não permitir fabricação quando os materiais forem insuficientes.
9. CONSTRUÇÃO E PERSONALIZAÇÃO DE BASES
Este será um dos sistemas mais importantes do jogo.
Cada jogador poderá construir sua própria base.
9.1. Construções disponíveis

* Fundações.
* Paredes.
* Portas.
* Janelas.
* Telhados.
* Escadas.
* Cercas.
* Baús.
* Camas.
* Bancadas.
* Iluminação.
* Geradores.
* Reservatórios.

9.2. Sistema de construção
O jogador deverá selecionar uma peça no menu de construção.
Uma prévia transparente mostrará onde a peça será posicionada.
O sistema deverá verificar:

* Se existe espaço suficiente.
* Se a peça pode ser posicionada.
* Se há materiais disponíveis.
* Se o jogador possui permissão naquela propriedade.

Permitir rotação das estruturas.
9.3. Evolução da base
Nível 1: abrigo simples.
Nível 2: base estruturada.
Nível 3: base equipada.
Nível 4: complexo avançado.
Cada nível permitirá novas estruturas e funcionalidades.
9.4. Armazenamento
Baús poderão armazenar itens.
O jogador deverá poder:

* Transferir itens entre mochila e baú.
* Organizar materiais.
* Criar diferentes tipos de armazenamento.
* Expandir a capacidade.

10. SISTEMA DE EXPLORAÇÃO E LOOT
A exploração deve ser recompensadora.
Cada construção poderá possuir pontos de busca.
Exemplos:
Supermercado:

* Alimentos.
* Bebidas.
* Produtos de higiene.

Farmácia:

* Medicamentos.
* Curativos.
* Materiais médicos.

Oficina:

* Peças mecânicas.
* Ferramentas.
* Sucata.

Hospital:

* Equipamentos médicos.
* Medicamentos raros.
* Documentos.

Laboratório:

* Componentes especiais.
* Registros científicos.
* Itens ligados à narrativa.

10.1. Raridade
Criar cinco níveis:

* Comum.
* Incomum.
* Raro.
* Épico.
* Lendário.

A raridade deverá influenciar a chance de encontrar determinados itens.
Itens raros devem ter utilidade real e não existir apenas para preencher coleções.
10.2. Respawn de recursos
Os locais de exploração deverão possuir um sistema de reposição de itens.
A reposição deve acontecer por ciclos, sem permitir que o jogador explore repetidamente o mesmo local de maneira abusiva.
O sistema deve ser validado no servidor.
11. AMEAÇAS E COMBATE
O mundo precisa apresentar perigos.
Entretanto, não queremos um jogo exclusivamente focado em combate.
11.1. Tipos de ameaças

* Criaturas infectadas.
* Animais hostis.
* Robôs de segurança descontrolados em instalações especiais.
* Perigos ambientais.

11.2. Inteligência artificial
As criaturas deverão possuir comportamentos distintos:

* Patrulhar áreas.
* Detectar jogadores próximos.
* Perseguir jogadores detectados.
* Atacar quando estiverem suficientemente próximas.
* Perder o interesse quando o jogador escapar.
* Retornar à área original.

Utilizar sistemas eficientes de detecção e movimentação.
Não manter cálculos complexos ativos em todas as criaturas ao mesmo tempo.
11.3. Combate
Implementar:

* Sistema de vida dos inimigos.
* Animações de ataque.
* Animações de reação.
* Sistema de equipamentos.
* Itens de recuperação.
* Recompensas.

O combate deverá ser acessível e adequado às regras da plataforma.
11.4. Morte
Quando o personagem morrer:

* Retornar ao ponto de respawn.
* Preservar o progresso permanente.
* Aplicar uma penalidade moderada de recursos carregados.
* Permitir recuperação dos itens perdidos através de uma mochila deixada no local, quando aplicável.

Não apagar construções ou progresso da base como penalidade.
12. SISTEMA DE MISSÕES E NPCs
Criar personagens que dão vida ao mundo.
NPCs principais:
ELIAS:
Primeiro personagem encontrado pelo jogador. Responsável por apresentar os fundamentos da sobrevivência.
MARTA:
Comerciante que compra e vende suprimentos.
DANTE:
Mecânico que ajuda a desbloquear equipamentos e veículos.
DRA. HELENA:
Pesquisadora ligada à história do Colapso.
RAUL:
Explorador que oferece missões de localização e descoberta.
12.1. Categorias de missões

* História principal.
* Exploração.
* Coleta.
* Construção.
* Comércio.
* Sobrevivência.
* Expedição.
* Desafios especiais.

12.2. Recompensas
As missões poderão oferecer:

* Dinheiro.
* Materiais.
* Experiência.
* Itens especiais.
* Receitas de fabricação.
* Acesso a novas regiões.

Criar um sistema de objetivos com acompanhamento visual.
13. ECONOMIA
A economia deve ser equilibrada.
Moeda principal: CRÉDITOS.
Os créditos serão utilizados para:

* Comprar equipamentos.
* Negociar recursos.
* Comprar veículos.
* Contratar serviços.
* Desbloquear melhorias.
* Comprar determinados itens.

13.1. Fontes de renda

* Missões.
* Venda de recursos.
* Comércio.
* Expedições.
* Contratos especiais.
* Eventos.

13.2. Controle econômico
O servidor deverá validar todas as transações.
Nenhum cliente poderá simplesmente informar que ganhou determinada quantidade de dinheiro.
O sistema deverá verificar:

* Saldo disponível.
* Valor do item.
* Quantidade.
* Propriedade dos itens.
* Requisitos da compra.

Evitar inflação econômica e métodos fáceis de duplicação de itens.
14. VEÍCULOS
Os veículos serão um elemento importante da exploração.
14.1. Veículos iniciais

* Bicicleta.
* Motocicleta.
* Carro antigo.
* Caminhonete.
* Utilitário de transporte.

14.2. Funcionalidades

* Entrar e sair do veículo.
* Sistema de aceleração.
* Direção.
* Frenagem.
* Combustível.
* Capacidade de carga.
* Sistema de reparos.

Os veículos deverão ser desbloqueados gradualmente.
14.3. Combustível
O jogador poderá encontrar combustível em locais específicos.
O consumo deverá ser equilibrado para não tornar as viagens frustrantes.
15. MULTIPLAYER COOPERATIVO
O multiplayer deverá ser uma parte importante da experiência.
15.1. Grupos
Permitir que jogadores formem grupos.
Funcionalidades:

* Criar grupo.
* Convidar amigos.
* Aceitar convites.
* Sair do grupo.
* Visualizar integrantes.
* Compartilhar localização aproximada.

15.2. Bases compartilhadas
Permitir que um jogador autorize amigos a participar da construção e administração de sua base.
Criar permissões:

* Proprietário.
* Administrador.
* Membro.
* Visitante.

O proprietário deverá controlar quais ações cada membro poderá executar.
15.3. Expedições
Criar missões cooperativas que exigem trabalho em equipe.
Exemplos:

* Recuperar suprimentos em uma instalação.
* Encontrar componentes raros.
* Investigar uma área misteriosa.
* Restaurar uma estação de energia.

15.4. Comércio entre jogadores
Permitir trocas através de uma interface segura.
As duas partes deverão confirmar a negociação antes de concluir.
O servidor deverá validar todos os itens e quantidades.
Não permitir duplicação de recursos.
16. EVENTOS DINÂMICOS
O mundo deverá apresentar acontecimentos que alteram temporariamente a experiência.
Tempestade:

* Chuva intensa.
* Redução da visibilidade.
* Estradas mais difíceis.
* Alteração na exploração.

Nevoeiro:

* Visibilidade reduzida.
* Ambiente mais misterioso.
* Exploração mais desafiadora.

Queda de energia:

* Determinadas instalações ficam sem funcionamento.
* O jogador precisa restaurar sistemas.

Comboio abandonado:

* Evento de exploração com recompensas.
* Localização temporária.

Expedição especial:

* Região com recursos raros.
* Desafios adicionais.
* Recompensas especiais.

Os eventos devem ser anunciados através da interface e de sinais dentro do mundo.
17. CICLO DE DIA E NOITE
Implementar um ciclo de tempo.
Sugestão inicial:

* Dia: 15 minutos.
* Noite: 8 minutos.
* Transições graduais.

Durante o dia:

* Melhor visibilidade.
* Exploração mais confortável.
* Maior facilidade para localizar recursos.

Durante a noite:

* Visibilidade reduzida.
* Necessidade de iluminação.
* Maior tensão.
* Determinadas criaturas ficam mais ativas.

Permitir iluminação através de lanternas, lâmpadas e geradores.
18. PROGRESSÃO E HABILIDADES
O jogador terá níveis de experiência independentes.
Agricultura não será necessária neste projeto. A progressão será baseada nas atividades de sobrevivência e exploração.
Categorias:
SOBREVIVÊNCIA:

* Melhor eficiência no uso de recursos.
* Recuperação de energia.
* Resistência ambiental.

EXPLORAÇÃO:

* Melhor identificação de pontos de interesse.
* Descoberta de recursos.
* Acesso a locais especiais.

CONSTRUÇÃO:

* Desbloqueio de estruturas.
* Melhor aproveitamento de materiais.
* Novas possibilidades de construção.

FABRICAÇÃO:

* Novas receitas.
* Melhorias nas bancadas.
* Fabricação mais eficiente.

COMBATE:

* Melhor controle dos equipamentos.
* Técnicas de defesa.
* Resistência durante confrontos.

A progressão deverá ser gradual, com habilidades úteis e sem vantagens exageradas.
19. INTERFACE E EXPERIÊNCIA DO USUÁRIO
Criar uma interface moderna, organizada e funcional.
19.1. Tela principal
Elementos:

* Logo OPERAÇÃO ZERO.
* Jogar.
* Continuar.
* Configurações.
* Créditos.

19.2. HUD
Elementos:

* Saúde.
* Fome.
* Sede.
* Energia.
* Indicador de horário.
* Créditos.
* Barra de acesso rápido.

19.3. Menus
Criar:

* Inventário.
* Mapa.
* Missões.
* Construção.
* Crafting.
* Habilidades.
* Grupo.
* Configurações.

19.4. Design
A interface deverá utilizar:

* Tons escuros.
* Cinza.
* Verde militar discreto.
* Laranja para alertas.
* Ícones intuitivos.
* Tipografia legível.

Evitar excesso de informações na tela.
Todos os menus devem funcionar corretamente em PC e celular.
20. IDENTIDADE VISUAL E AMBIENTAÇÃO
O jogo deverá utilizar um estilo realista estilizado.
Não utilizar gráficos excessivamente simples, mas também não buscar realismo extremo.
Referência visual:

* Ambientes detalhados.
* Construções abandonadas.
* Vegetação.
* Estruturas industriais.
* Iluminação atmosférica.
* Texturas coerentes.
* Efeitos climáticos moderados.

O mundo deverá parecer abandonado, mas não vazio.
Adicionar detalhes ambientais como:

* Veículos abandonados.
* Placas enferrujadas.
* Objetos espalhados.
* Móveis antigos.
* Vegetação crescendo sobre estruturas.
* Equipamentos quebrados.

A direção de arte deve manter uma identidade consistente entre todas as regiões.
21. ARQUITETURA TÉCNICA NO ROBLOX STUDIO
O projeto deverá utilizar Luau e uma arquitetura modular.
Não colocar todos os sistemas em um único script.
21.1. Organização sugerida
ReplicatedStorage:

* Remotes
* Shared
* Modules
* ItemDefinitions
* CraftingRecipes
* Configuration

ServerScriptService:

* Server
   * PlayerDataService
   * InventoryService
   * SurvivalService
   * EconomyService
   * CraftingService
   * BuildingService
   * LootService
   * MissionService
   * GroupService
   * VehicleService
   * WorldEventService
   * EnemyService

StarterPlayer:

* StarterPlayerScripts
   * ClientController
   * InputController
   * InteractionController
   * CameraController

StarterGui:

* MainMenu
* HUD
* InventoryUI
* MapUI
* CraftingUI
* BuildingUI
* MissionUI
* GroupUI
* SettingsUI

ServerStorage:

* ItemModels
* BuildingModels
* EnemyModels
* VehicleModels
* LootTemplates

Workspace:

* Map
* Regions
* ResourceNodes
* LootLocations
* NPCs
* Enemies
* PlayerBases

A organização pode ser adaptada conforme a implementação, mas deverá preservar a separação entre lógica do servidor, interface e configurações compartilhadas.
21.2. Salvamento de dados
Utilizar DataStoreService.
Dados persistentes:

* Identificador do jogador.
* Créditos.
* Experiência.
* Habilidades.
* Inventário.
* Equipamentos.
* Propriedade da base.
* Estruturas construídas.
* Missões concluídas.
* Veículos adquiridos.
* Preferências de jogo.

Implementar:

* Salvamento automático.
* Salvamento ao sair.
* Tratamento de falhas.
* Proteção contra perda de dados.
* Controle de versões do formato dos dados.
* Estratégias de recuperação.

Utilizar mecanismos de salvamento seguro, como UpdateAsync quando apropriado, e não depender exclusivamente do evento de saída do jogador.
Nunca salvar apenas no cliente.
21.3. Segurança
Todos os sistemas importantes devem ser validados no servidor.
Isso inclui:

* Compra.
* Venda.
* Coleta.
* Crafting.
* Construção.
* Troca de itens.
* Recompensas.
* Dano.
* Progressão.

Implementar limites de frequência para eventos remotos e validação de distância nas interações.
Não confiar em informações enviadas pelo cliente.
22. DESEMPENHO E OTIMIZAÇÃO
O jogo deverá ser desenvolvido considerando computadores e celulares.
Implementar:

* StreamingEnabled quando adequado.
* Carregamento progressivo de regiões.
* Limites de objetos ativos.
* Otimização de modelos.
* Controle de efeitos visuais.
* Gerenciamento de NPCs.
* Distância de renderização.
* Interface adaptável.

Evitar manter centenas de objetos e cálculos desnecessários ativos.
As regiões distantes deverão utilizar carregamento e detalhes proporcionais à distância.
23. MONETIZAÇÃO
O jogo deverá priorizar diversão e equilíbrio.
Possíveis produtos:

* Roupas exclusivas.
* Skins de mochilas.
* Personalização de veículos.
* Decoração de bases.
* Efeitos visuais.
* Emotes.
* Pacotes cosméticos.

Passes poderão oferecer recursos de conveniência moderados, sem criar uma vantagem injusta.
Não utilizar mecânicas abusivas de pagamento ou tornar a sobrevivência impossível para jogadores gratuitos.
24. ESCOPO DA PRIMEIRA VERSÃO
A primeira versão jogável deverá conter:
MAPA:

* Uma região florestal.
* Uma cidade abandonada pequena.
* Um abrigo inicial.
* Uma instalação industrial.

SISTEMAS:

* Personagem.
* Saúde.
* Fome.
* Sede.
* Energia.
* Inventário.
* Coleta.
* Crafting.
* Construção.
* Loot.
* Missões.
* NPCs.
* Economia.
* Salvamento.
* Multiplayer cooperativo básico.

CONTEÚDO:

* 25 a 35 itens.
* 10 receitas.
* 5 tipos de recursos.
* 3 categorias de construções.
* 3 NPCs.
* 10 missões.
* 3 tipos de ameaças.
* 3 veículos planejados, com pelo menos um implementado na primeira versão.

O conteúdo deverá ser desenvolvido em etapas. Não tentar implementar todos os sistemas simultaneamente.
25. CRONOGRAMA DE DESENVOLVIMENTO
FASE 1 — FUNDAÇÃO

* Criar o projeto.
* Configurar a estrutura de pastas.
* Construir o mapa inicial.
* Configurar personagem.
* Implementar interface básica.
* Criar sistema de dados.

FASE 2 — SOBREVIVÊNCIA

* Implementar fome.
* Implementar sede.
* Implementar energia.
* Implementar saúde.
* Criar inventário.

FASE 3 — GAMEPLAY

* Implementar coleta.
* Criar recursos.
* Implementar crafting.
* Criar sistema de loot.
* Desenvolver missões.

FASE 4 — CONSTRUÇÃO

* Implementar posicionamento de estruturas.
* Criar bancadas.
* Criar armazenamento.
* Implementar propriedades.

FASE 5 — MUNDO

* Adicionar NPCs.
* Criar ameaças.
* Implementar ciclo de dia e noite.
* Adicionar eventos.
* Desenvolver exploração.

FASE 6 — MULTIPLAYER

* Criar grupos.
* Implementar permissões.
* Criar bases compartilhadas.
* Desenvolver expedições.
* Testar transações.

FASE 7 — FINALIZAÇÃO

* Testar todos os sistemas.
* Corrigir erros.
* Otimizar desempenho.
* Testar em dispositivos móveis.
* Publicar versão inicial.

26. REGRAS OBRIGATÓRIAS PARA A IA DESENVOLVEDORA
A IA responsável pela implementação deverá respeitar as seguintes instruções:

1. Desenvolver o jogo dentro do Roblox Studio utilizando Luau.
2. Não criar scripts gigantes e desorganizados.
3. Separar sistemas por responsabilidade.
4. Não implementar vários sistemas complexos simultaneamente.
5. Criar primeiro uma versão funcional e depois adicionar melhorias.
6. Fornecer instruções exatas de onde colocar cada script.
7. Informar se um objeto deve ser criado manualmente ou por script.
8. Não utilizar APIs inexistentes ou métodos inventados.
9. Não entregar código incompleto como se estivesse pronto.
10. Testar cada sistema antes de iniciar o próximo.
11. Explicar dependências entre scripts.
12. Criar nomes organizados para pastas, objetos, eventos e módulos.
13. Utilizar comentários em trechos de código importantes.
14. Validar operações importantes no servidor.
15. Não deixar interfaces com botões que não executam ações.
16. Considerar PC e celular desde a arquitetura inicial.
17. Garantir que o salvamento de dados seja seguro.
18. Não utilizar modelos externos sem verificar sua qualidade e segurança.

26.1. Método de trabalho
A IA deverá trabalhar em ciclos:
ETAPA A: Planejamento
Explicar o sistema que será desenvolvido e suas dependências.
ETAPA B: Preparação
Informar quais objetos, pastas e scripts precisam existir.
ETAPA C: Implementação
Fornecer os códigos completos e instruções de instalação.
ETAPA D: Testes
Explicar como testar e quais resultados devem ser observados.
ETAPA E: Correções
Corrigir os problemas encontrados antes de avançar.
ETAPA F: Integração
Verificar se o sistema funciona com os demais módulos.
Não avançar para a próxima etapa enquanto o sistema atual não estiver funcional.
27. CRITÉRIOS DE QUALIDADE
O projeto somente deverá ser considerado pronto para lançamento quando:

* O jogador conseguir entrar e iniciar uma partida.
* Os dados forem salvos corretamente.
* Os indicadores de sobrevivência funcionarem.
* O inventário permitir guardar e utilizar itens.
* A coleta funcionar.
* O crafting consumir os materiais corretos.
* A construção respeitar as propriedades.
* As missões entregarem recompensas corretamente.
* Os NPCs funcionarem.
* O multiplayer permitir interação segura.
* Os jogadores conseguirem jogar juntos.
* Não existirem falhas graves de progressão.
* O jogo funcionar adequadamente em PC e celular.

28. VISÃO DE FUTURO
Após a primeira versão, o projeto poderá receber atualizações com:

* Novas cidades.
* Complexos subterrâneos.
* Novas criaturas.
* Sistema avançado de veículos.
* Mais opções de construção.
* Agricultura de subsistência.
* Pesca.
* Comércio avançado.
* Novas histórias.
* Regiões congeladas.
* Novas expedições.
* Eventos globais.
* Novas tecnologias.

O mundo deverá permitir expansão sem comprometer os sistemas existentes.
29. RESULTADO FINAL ESPERADO
OPERAÇÃO ZERO deverá ser um jogo de sobrevivência em que o jogador começa sem praticamente nada e constrói sua própria história.
A experiência deve combinar a tensão de explorar um mundo abandonado, a satisfação de encontrar recursos raros, a evolução de uma base personalizada e a diversão de compartilhar expedições com amigos.
O jogador deverá ter liberdade para escolher seu próprio caminho.
Pode ser um explorador, construtor, comerciante, sobrevivente ou especialista em fabricação.
Não deve existir apenas uma maneira correta de jogar.
A filosofia central do projeto é:
"Você não precisa salvar o mundo. Precisa aprender a sobreviver nele. E talvez, junto com seus amigos, construir algo melhor."
FIM DO DOCUMENTO — OPERAÇÃO ZERO V1.0
