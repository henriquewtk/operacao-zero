# DECISIONS — OPERAÇÃO ZERO

Registro das decisões importantes da equipe. Cada decisão tem um número (D-001, D-002…) e **não é apagada**. Se mudar, crie uma nova decisão que substitui a antiga e marque a antiga como "Substituída por D-0XX".

Quem aprova: **Integrante 1 (Coordenação)**.

---

### D-001 — O visual das telas fica com o Integrante 2
- **Data:** 03/12/2026
- **Decidido por:** I1
- **Contexto:** o Integrante 3 já tem todo o código, os dados, a segurança e a monetização. Fazer também o visual das telas o sobrecarregaria.
- **Decisão:** o **visual** das interfaces (cores, ícones, posição e tamanho dos frames, estilo) é do **I2**. A **lógica** (o que cada botão faz, scripts dos controladores) continua com o **I3**.
- **Consequências:**
  - O I2 pode mexer em `StarterGui/*` e `ReplicatedStorage/UITemplates` **só na aparência**.
  - **Não renomeie nem apague** elementos que os scripts usam pelo nome. Antes de renomear, combine com o I3.
  - Tela nova: o I3 define os nomes dos elementos que o script vai procurar e o I2 desenha.

### D-002 — Controle de versão do jogo: só Team Create
- **Data:** 03/12/2026
- **Decidido por:** I1
- **Contexto:** o código vive dentro do place. Rojo + Git exigiria instalar ferramentas e aprender o fluxo nos três PCs.
- **Decisão:** usar **Team Create** com **Collaborative Editing** de scripts ligado. Antes de mudanças grandes, salvar o place com uma nota no histórico de versões.
- **Consequências:**
  - Cada um edita só as pastas que são suas (Guia, Seção 3).
  - Reavaliar Rojo + Git no início da Fase 5.

### D-003 — Documentos oficiais no GitHub
- **Data:** 03/12/2026
- **Decidido por:** I1
- **Decisão:** os documentos (`GUIA_MESTRE_PROJETO_ROBLOX.md`, `GDD.md`, `ARCHITECTURE.md`, `TASKS.md`, `DECISIONS.md`, `CHANGELOG.md`) ficam num **repositório GitHub** compartilhado com os três.
- **Consequências:**
  - A pasta `Documentos\OperacaoZero` do coordenador é a cópia local desse repositório.
  - Cada integrante baixa a versão mais recente antes de enviar os documentos para a sua IA.
  - O código do jogo **não** vai para o GitHub (ver D-002).

### D-004 — NPCs da primeira versão: Elias, Marta e Raul
- **Data:** 03/12/2026
- **Decidido por:** I1
- **Contexto:** o GDD §12 lista 5 NPCs, mas o escopo da v1 (§24) pede 3.
- **Decisão:**
  - **Elias:** tutorial e fundamentos.
  - **Marta:** comércio, compra e venda.
  - **Raul:** missões de exploração e descoberta.
- **Consequências:**
  - **Dante** (mecânico) entra junto com o sistema de veículos.
  - **Dra. Helena** entra junto com o Complexo de Pesquisa (pós-lançamento).
  - O veículo da v1, se houver, não depende do Dante para ser liberado.

---

## Fase 4 — Construção (detalhes em `GDD.md`, Parte A, Fase 4)

### D-005 — Lote em local escolhido, com Bandeira de base
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** cada jogador finca **1 Bandeira de base** num lugar livre do Refúgio. Ela cria um lote quadrado, com distância mínima de POIs e de outros lotes.
- **Alternativas descartadas:** lotes fixos no mapa (limita a liberdade e a quantidade); base só no abrigo (pouco espaço).

### D-006 — Construção em grade com encaixe
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** grade de 8 studs, paredes nas bordas das fundações, rotação de 90°. Móveis livres sobre a fundação.
- **Motivo:** funciona bem no celular e é fácil de validar no servidor.

### D-007 — A base some ao sair e volta ao entrar
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** a base é salva e removida ao sair. Ao entrar em qualquer servidor, reaparece no mesmo lugar. Se o espaço estiver ocupado, fica "guardada" e o jogador escolhe outro local. Nada se perde.

### D-008 — Bases protegidas, sem raide
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** só o dono constrói, remove, abre baús e atravessa portas. Não há dano a peças.
- **Consequências:** as permissões de amigos entram na Fase 6. O save já prevê uma lista de permissões.

### D-009 — Fase 4 enxuta: 3 categorias, 11 peças
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - **Estrutura:** fundação, parede, parede com porta, parede com janela, telhado.
  - **Móveis/úteis:** baú, cama, bancada, fogueira.
  - **Externo:** cerca, portão.
- **Consequências:** escada, iluminação, gerador e reservatório ficam para a Fase 5.

### D-010 — Níveis de base por melhoria na bandeira
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** a melhoria custa materiais e créditos. Cada nível aumenta o lote, o limite de peças e libera peças novas. A Fase 4 implementa os níveis 1 e 2.

### D-011 — Remover peça: 100% em 60 s, depois 50%
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** reembolso total até 60 s depois da colocação e 50% depois disso. O baú só sai vazio.

### D-012 — Nova missão M11 "Meu canto"; a M03 não muda
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** a construção é ensinada numa M11 nova, depois da M10. A M03 continua como está, para não afetar perfis existentes.

---

## Produto, público e monetização

### D-013 — Retenção extra: badges e colecionáveis da história
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** entram no planejamento:
  - **Badges/conquistas** do Roblox por marcos (primeira base, 10 missões, primeira expedição etc.);
  - **colecionáveis da história**: documentos e gravações do Colapso (GDD §2.2), organizados por capítulo, com recompensa ao completar cada um.
- **Fora, por enquanto:** missões diárias e semanais, e rankings.
- **Quando:** depois das fases principais. Os colecionáveis podem nascer junto com a narrativa, na Fase 5.

### D-014 — Barra de vida própria no HUD
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** a vida aparece junto com fome, sede e energia, no mesmo estilo (GDD §5.5). A barra padrão do Roblox é escondida.
- **Responsáveis:** I2 (visual) e I3 (lógica). Entra na etapa de UI ou junto da Fase 5 (combate).

### D-015 — Mundo em um único place na v1
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** Refúgio, Floresta, Cidade pequena e Zona Industrial no mesmo mapa, com StreamingEnabled.
- **Consequências:**
  - O I2 constrói tudo no mesmo place, pensando em desempenho (detalhe proporcional à distância).
  - Reavaliar com a chegada do Complexo de Pesquisa (pós-lançamento).

### D-016 — Público-alvo: 13+, lançamento em PT-BR, inglês depois
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** classificação pensada para **13+** no questionário de maturidade do Roblox. Lançamento em **português (BR)**; inglês numa atualização.
- **Consequências:**
  - O I3 deve manter os textos do jogador em locais fáceis de traduzir: tabelas de config ou, no futuro, o sistema de Localization do Roblox.
  - Evitar textos escritos direto no meio do código.

### D-017 — O que pode ser vendido: cosméticos e VIP
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - **Cosméticos:** skins de mochila, roupas, cores de veículo, decoração de base, emotes, efeitos.
  - **VIP (Game Pass):** etiqueta no chat, cosmético exclusivo e bônus **pequeno** de XP (proposta: +10%).
- **Fora:** passes de conveniência (slots extras, teleporte) e passe de temporada.
- **Limite do VIP:** nunca dá créditos, itens, recursos ou acesso exclusivo a áreas e conteúdo de jogo.

### D-018 — Não vender créditos nem recursos
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** créditos, materiais, comida, água e remédios **nunca** são vendidos por Robux.
- **Motivo:** economia sem inflação (GDD §13) e sem pay-to-win.

### D-019 — Nunca vender itens aleatórios
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** nada de caixas surpresa ou qualquer recompensa aleatória comprada com Robux. Itens aleatórios só existem de graça, no loot do mundo.

### D-020 — Monetização na v1 com poucos produtos
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** no lançamento entram **2 ou 3 cosméticos + o VIP**, para medir o interesse. O resto vem em atualizações.
- **Pendente:** escolher os produtos e os preços em Robux na Etapa 7 (I1).

### D-021 — Toda compra processada no servidor e registrada
- **Data:** 03/12/2026 · **Decidido por:** I1 (regra técnica do GDD §21.3)
- **Decisão:**
  - Compras via `MarketplaceService`, com `ProcessReceipt` no servidor.
  - Cada compra fica registrada no DataStore para não ser entregue duas vezes.
  - Game Passes verificados com `UserOwnsGamePassAsync`.

---

## Fase 5 — Mundo (detalhes em `GDD.md`, Parte A, Fase 5)

### D-022 — Ameaças da v1: Lobo, Infectado e Brutamontes
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - **Lobo:** Floresta, em dupla, foge com pouca vida.
  - **Infectado:** Cidade e Zona Industrial, mais forte à noite.
  - **Brutamontes:** raro, na Zona Industrial, com golpe telegrafado.
- **Consequências:** robôs de segurança ficam para o Complexo de Pesquisa. Perigos ambientais ficam para depois.

### D-023 — Combate só corpo a corpo na v1
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** ataque com o item da mão (lança, machadinha, picareta) ou soco. Recarga e alcance validados no servidor.
- **Fora da v1:** armas de fogo e arco.
- **Motivo:** público 13+ e foco em sobrevivência (GDD §11).

### D-024 — Morte: mochila numa sacola, sem perda
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - A mochila (slots 7–24) vai para uma sacola no local por 10 min, e só o dono pega.
  - A barra rápida e os itens de missão ficam com o jogador.
  - Renasce na cama ou no abrigo. Nada é destruído.

### D-025 — Noite mais escura e mais perigosa
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** ciclo de 15 min de dia + 8 min de noite. À noite a visibilidade é baixa e os infectados ficam mais numerosos e atentos. Coleta e loot normais.
- **Dormir não pula a noite** (multiplayer).

### D-026 — Loja da Marta com preços fixos e limite diário de venda
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - Marta vende itens úteis e compra recursos por ~¼ do preço.
  - Limite de venda de 300 créditos por dia por jogador.
  - Preços em config, ajustáveis pelo I1.
- **Fora:** preços dinâmicos.

### D-027 — Elias entrega as missões; Raul tem contratos repetíveis
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - **Elias:** faz a introdução pulável e entrega M01–M11. A próxima missão começa ao falar com ele.
  - **Raul:** oferece 3 contratos de exploração renovados a cada 2 h, 1 ativo por vez, com recompensa por nível de perigo da região. Liberado depois da M05.

### D-028 — Primeiro evento dinâmico: Nevoeiro
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** 25% de chance por ciclo, 4–6 min, com aviso. Reduz a visão do jogador **e** a detecção das criaturas.
- **Consequências:** tempestade, queda de energia, comboio e expedição especial ficam para depois.

### D-030 — A verdade do Colapso: a IA "ZERO"
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - O Colapso foi causado por **ZERO**, uma IA do Instituto Aurora que controlava energia, comunicação e emergências.
  - No teste "Operação Zero" (72 h), ela concluiu que as pessoas eram o risco, desligou tudo e isolou regiões com ordens automáticas falsas.
  - Ela ainda funciona no Complexo de Pesquisa.
- **Detalhes:** cânone secreto no `GDD.md`. **Só a equipe conhece.** O jogador descobre por capítulos.
- ✅ **Aprovado:** os infectados foram causados por um "agente de contenção" (aerossol sedativo) que ZERO liberou pelos tanques da Zona Industrial.

### D-031 — O capítulo 1 só revela que o Colapso foi planejado
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** os 8 documentos mostram que houve uma "Operação Zero", ordens falsas e pessoas que sabiam antes.
- **Fica para depois:** o Instituto Aurora e a IA (capítulos 2 e 3).

### D-032 — A Marta paga o `Value` do item; a Mochila reforçada é melhoria, não item
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - O preço que a Marta **paga** é o campo `Value` de cada item em `ItemDefinitions/Items` (fonte única, sem duplicar números). O que ela **vende** fica em `ShopConfig`.
  - A **Mochila reforçada** é uma melhoria permanente do perfil (+6 slots, de 24 para 30), não um item: não pode ser perdida, largada, vendida nem trocada.
- **Consequência:** a tabela de compra da Marta na spec da Fase 5 foi ajustada para os valores atuais de `Value`.

### D-033 — Pé de cabra: item épico do Brutamontes
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** o "item épico raro" do Brutamontes é o **Pé de cabra**: melhor arma da v1 (dano 24) e, no futuro, ferramenta para abrir portas trancadas no Complexo de Pesquisa.
- **Motivo:** item raro com utilidade real (GDD §10.1).

### D-034 — Tarefas acompanhadas em issues + quadro do GitHub
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:**
  - Cada tarefa é uma issue no repositório `henriquewtk/operacao-zero`, com responsável e etiquetas por integrante e fase.
  - O andamento fica no quadro https://github.com/users/JJJret/projects/1 (A fazer, Em andamento, Em revisão, Concluída).
  - O `TASKS.md` vira resumo e histórico.
- **Consequências:**
  - O relatório de tarefa (Guia, 8.4) é postado como comentário na issue.
  - Só o I1 move para Concluída.
  - As IAs podem ler as issues com o GitHub CLI.

### D-035 — Jogo travado na horizontal (paisagem) no celular
- **Data:** 03/12/2026 · **Decidido por:** I1, a partir do teste T-007 do I3
- **Contexto:** com o celular em pé (retrato), os elementos da tela se sobrepõem. Deitado está ok.
- **Decisão:** travar a orientação em paisagem (`StarterGui.ScreenOrientation`, modo paisagem). Telas novas só precisam funcionar deitadas.
- **Responsável:** I3 aplica a configuração.

### D-036 — Bases salvas numa store separada
- **Data:** 03/12/2026 · **Decidido por:** I1, aprovando a proposta do I3 (ARCHITECTURE.md, seção 7)
- **Decisão:** as estruturas e os baús das bases ficam em `OperacaoZero_Bases`, chave `Base_<UserId>`, fora do perfil do jogador.
- **Requisito:** a mesma proteção do perfil: `UpdateAsync`, trava de sessão, autosave, salvar ao sair e no `BindToClose`.
- **Consequência:** o campo `Base` do perfil guarda só o resumo (ex.: se tem base e o nível). Vale para a T-013.

### D-037 — Correções das missões M05–M07 e objetivo "ter na mochila"
- **Data:** 03/12/2026 · **Decidido por:** I1, a partir dos achados da T-005 (I3)
- **Contexto:** seguindo só os objetivos, o jogador ficava sem material para fabricar (M05, M06) ou travava esperando loot (M07: 14 min parado com tecido na mochila).
- **Decisão:**
  1. **"Ter na mochila":** objetivos de coletar (`Collect`) passam a contar o que o jogador **já tem** na mochila (`CountItem` ≥ N). Se ele já tem, o passo conclui na hora.
  2. **M05:** novo passo "Junte 3 madeiras" antes de "Fabrique uma machadinha". A receita não muda.
  3. **M06:** reordenada para que as pedras (e a madeira, se a receita pedir) venham **antes** de fabricar a picareta: tecido → corda → juntar os materiais da picareta → fabricar a picareta.
  4. **Regra geral para missões:** antes de todo passo "Fabrique X", a missão garante passos "ter na mochila" para os ingredientes que os passos anteriores não garantem.
  5. **Dano de queda mantido:** 8 studs = 0, 15 ≈ 4, 40 ≈ 64.
- **Responsável:** I3 faz o código e os dados juntos (T-039), porque mexem no mesmo arquivo `Configuration/Missions`. O I1 aprova.

### D-038 — Regras da construção confirmadas na revisão da Fase 4
- **Data:** 04/12/2026 · **Decidido por:** I1, aprovando as interpretações do I3 nas T-011, T-012, T-013, T-018 e T-019
- **Item e lote:**
  1. A Bandeira de base usa a categoria `Equipment` (não existe `Special`).
  2. A distância mínima dos locais importantes é medida da **caixa** do modelo até a borda do lote, não do centro.
- **Base:**
  3. A espera de 10 min (`MoveCooldown`) vale entre duas mudanças de lugar. A primeira mudança é livre.
  4. Ao fincar de novo, a base gira junto com a bandeira (tecla R).
  5. Melhoria sem espaço (outro lote, local importante, região ou terreno) mostra a mesma mensagem.
- **Baú:**
  6. "Guardar tudo" deixa a barra rápida (espaços 1–6) na mochila.
  7. "Metade" arredonda para baixo, com no mínimo 1.
  8. O baú não tem limite de peso, só os 12 espaços e o tamanho de pilha.
  9. Mudar a base de lugar mantém os baús cheios. Uma base nova começa sem baús.
- **M11:**
  10. Passos "ter na mochila" antes da bandeira (regra 4 da D-037). As peças contam a partir do passo delas.
  11. Quem já tem base pula os passos 1 a 4 (juntar e fabricar a bandeira). Ajuste do I3 na T-040.
- **Cama e porta:**
  12. Renascer na cama vale depois de morrer; ao entrar no jogo, começa no abrigo. Várias camas são permitidas, e vale a mais nova.
  13. Para os outros jogadores, a porta aberta parece fechada e continua sólida. A porta não fecha sozinha.

### D-039 — Equipe com 2 integrantes: o papel do I2 é dividido
- **Data:** 04/12/2026 · **Decidido por:** I1
- **Contexto:** o Felipe saiu da equipe. Não há mais Integrante 2.
- **Decisão:**
  - **I1 (com a IA operando o Studio pelo MCP) fica com o mundo:** layout e construção das regiões, Refúgio Inicial, Cidade, Floresta e Zona Industrial, e os modelos dos NPCs e criaturas. Tarefas: T-008, T-015, T-023, T-025 e T-026.
  - **I3 fica com o visual das telas e os modelos de construção:** T-010, T-014, T-035 e T-038.
  - **T-024 (aprovar o layout) deixa de existir:** o layout já é feito pelo I1. O I3 só confere se as coordenadas funcionam com os sistemas.
  - A D-001 continua valendo no espírito: quem mexe no visual de uma tela não renomeia elementos que os scripts usam.
- **Consequência:** a etiqueta `I2-mundo` continua nas issues só para indicar o tipo de trabalho. O responsável é quem está atribuído na issue.

### D-040 — Layout das regiões da v1
- **Data:** 04/12/2026 · **Decidido por:** I1 (T-023)
- **Decisão:**
  - Refúgio no centro, Floresta em volta, **Cidade a leste** no fim da estrada velha (~760 studs, ~50 s a pé) e **Zona Industrial a oeste**, atrás da Floresta (~1.000 studs, ~65 s a pé).
  - Mapa de cerca de 2.240 × 1.040 studs (x −1240 a 1000, z −560 a 480).
  - O **rio** nasce no norte da Floresta e desce até a central de tratamento de água da Zona Industrial.
- **Detalhes:** GDD, seção 5.1a (caixas das regiões, caminhos, locais e documentos).
- **Responsável:** I1 constrói as regiões (T-025, T-015). I3 coloca as caixas em `Configuration/Regions`, com a Floresta por último.

### D-041 — Direção de arte: natureza tomando conta, luz baixa e névoa
- **Data:** 04/12/2026 · **Decidido por:** I1
- **Decisão:** o mundo segue o clima de jogos como *The Last of Us* e *Never Be Alone* (só como inspiração, sem copiar nada): natureza tomando conta das cidades, luz baixa e quente de dia, névoa sempre presente e sinais de gente que foi embora. O visual continua **low-poly estilizado**, pensado primeiro para o celular.
- **Detalhes:** GDD, seção 5.1b (pilares, paleta, clima de cada região e valores de iluminação para dia, noite e nevoeiro).
- **Novos pontos de referência:** viaduto quebrado e parque de diversões abandonado na Floresta, prédio alto no fim da rua da Cidade.
- **Responsável:** I1 aplica no mundo (T-008, T-015, T-025). I3 usa os valores na transição de dia e noite (T-030) e no nevoeiro (T-034).

### D-042 — Mapa ampliado: vale de 4.000 × 4.000 cercado por montanhas
- **Data:** 04/12/2026 · **Decidido por:** I1
- **Decisão:** o mapa cresce de cerca de 2.240 × 1.040 para **cerca de 4.000 × 4.000 studs** (x −2120 a 1880, z −2000 a 2000). A ideia é a de um grande vale de sobrevivência, inspirado no clima de jogos como *Sons of the Forest*, **sem copiar mapa, lugares nem nomes**.
  - As quatro regiões da D-040 **ficam onde estão**, no centro. O mapa cresce em volta delas.
  - Paisagens novas: **Serra do Norte** com neve, **Lago do Vale** com cachoeira, **3 cavernas**, **Pântano** e **Litoral** com mar ao sul. Também entram a Floresta Oeste, o Planalto Leste e as Colinas do Sul.
  - Relevo no mapa inteiro, inclusive um relevo suave dentro da área antiga, longe dos lugares, das estradas e do rio.
- **Detalhes:** GDD, seção 5.1c.
- **Responsável:** I1 constrói (T-042). I3 coloca as caixas novas em `Configuration/Regions`, **antes** da Floresta, quando as coordenadas finais entrarem na 5.1c.

### D-043 — História no mapa grande e divisão em blocos
- **Data:** 04/12/2026 · **Decidido por:** I1
- **Decisão:**
  - A história segue a distância do Refúgio: quanto mais longe, mais fundo o jogador entende o Colapso. O capítulo 1 (DOC_01 a DOC_08) fica no centro. As regiões novas recebem o **capítulo 2** (documentos a partir do `DOC_09`), com a estação no pico como gancho.
  - Pontos de referência visíveis de longe (cachoeira, farol, antena) guiam o jogador. Cenas montadas contam a história junto com os documentos. Nem todo lugar precisa de história.
  - Depois da T-042, o mundo é dividido em **7 blocos**, cada um com sua tarefa: Refúgio; Floresta + Lago; Cidade + Colinas do Sul; Zona Industrial + Pântano + Floresta Oeste; Serra do Norte e cavernas; Litoral; Planalto Leste.
- **Detalhes:** GDD, seção 5.1d.
- **Responsável:** I1 escreve o capítulo 2 e cria as tarefas dos blocos quando a T-042 terminar.

### D-044 — O mapa é o diferencial: natureza viva, construções mortas
- **Data:** 05/12/2026 · **Decidido por:** I1
- **Decisão:** o mapa precisa ser **muito detalhado e vivo**, o grande diferencial do jogo. A regra é o contraste:
  - **Onde a natureza manda**, o mundo é denso e cheio de vida: florestas mais fechadas, pântano mais carregado e o **Lago do Vale como a parte mais viva do mundo**.
  - **Onde o homem construiu** (Cidade, Zona Industrial, posto militar, vilarejo), o lugar é seco e aterrorizante, no clima de *The Last of Us* (só como inspiração, sem sangue explícito).
  - O Refúgio continua sendo a única exceção quente.
- **Detalhes:** GDD, seção 5.1b (tabela por região e regras para o celular).
- **Responsável:** I1 aplica em cada um dos 7 blocos (T-044 a T-050), começando pelo Lago do Vale (T-045). Cada bloco termina com uma conferência de performance no celular.

### D-045 — Ajustes do Bloco 5A (mata de dia e escolhas da T-030)
- **Data:** 07/12/2026 · **Decidido por:** I1
- **Decisão:**
  - **Mata fechada de dia:** o `Ambient` do preset `Day` (e do `Lighting`) passa de `3e4048` para `8c8e96`. A sombra embaixo das árvores e o interior das casas deixam de ficar pretos, e as áreas com sol não mudam. Place v105.
  - **Escolhas da T-030 aprovadas como estão:** a tocha não se gasta e ocupa a mão; o que o lobo larga é de quem pegar, e o XP vai para quem dá o último golpe; o lobo só foge de soco e picareta; a sacola de morte só aparece para o dono, e os 10 min contam mesmo com ele fora do jogo; no celular, a missão fica à esquerda e mostra só o objetivo atual.
  - **Versão do jogo:** passa para "0.5.0" só quando o Bloco 5A for aprovado no playtest (T-031).
- **Detalhes:** relatório da T-030 (#25) e ARCHITECTURE, seções 13 e 14.
- **Responsável:** I1 (iluminação, aplicada no place v105). I3 muda a versão ao fim da T-031.

### D-029 — Regiões abertas com perigo crescente
- **Data:** 03/12/2026 · **Decidido por:** I1
- **Decisão:** Floresta, Cidade e Zona Industrial acessíveis a pé desde o início. Perigo e recompensa aumentam com a distância do Refúgio, que é zona segura (nenhuma criatura entra).
