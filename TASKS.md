# TASKS — OPERAÇÃO ZERO

> ## 📌 O acompanhamento diário agora é no GitHub (D-034)
> - **Quadro:** https://github.com/users/JJJret/projects/1, com as colunas A fazer · Em andamento · Em revisão · Concluída.
> - **Issues:** https://github.com/henriquewtk/operacao-zero/issues. Cada tarefa é uma issue `T-0XX` com responsável e etiquetas (`I1-design`, `I2-mundo`, `I3-codigo`, `fase-N`, `bloqueada`, `adiantavel`).
> - **Este arquivo é só o resumo e o histórico.** Na dúvida, **vale o quadro**.

**Como usar o quadro:**
- Cada integrante **move os próprios cartões**: começou → *Em andamento*; terminou → *Em revisão* + relatório (Guia, Seção 8.4) **como comentário na issue**.
- Só o I1 cria tarefas, muda o responsável e move para *Concluída* (depois de revisar).
- Ao concluir uma tarefa, tire a etiqueta `bloqueada` das que dependiam dela.
- **Tarefas concluídas antes do quadro** (T-001, T-004, T-021, T-022, T-029) ficam só neste arquivo.

**Mapa tarefa → issue:**
T-002 #1 · T-003 #2 · T-005 #3 · T-006 #4 · T-007 #5 · T-008 #6 · T-009 #7 · T-010 #8 · T-011 #9 · T-012 #10 · T-013 #11 · T-014 #12 · T-015 #13 · T-016 #14 · T-017 #15 · T-018 #16 · T-019 #17 · T-020 #18 · T-023 #19 · T-024 #20 · T-025 #21 · T-026 #22 · T-027 #23 · T-028 #24 · T-030 #25 · T-031 #26 · T-032 #27 · T-033 #28 · T-034 #29 · T-035 #30 · T-036 #31 · T-037 #32 · T-038 #33 · T-039 #34 · T-040 #35 · T-041 #36 · T-043 #37 · T-044 #38 · T-045 #39 · T-046 #40 · T-047 #41 · T-048 #42 · T-049 #43 · T-050 #44

## Ciclo 1 — Fechar a Fase 3 e preparar a Fase 4

| ID | Tarefa | Resp. | Status | Depende de |
|----|--------|-------|--------|------------|
| T-001 | Decidir as pendências urgentes (divisão de papéis, versão, documentos, NPCs) | I1 | Concluída (D-001 a D-004) | — |
| T-002 | Adicionar I2 e I3 como colaboradores no Team Create do place | I1 | Concluída (Meliodas9930 e gdlevelzin com permissão Editar) | — |
| T-003 | Repositório GitHub dos documentos (henriquewtk/operacao-zero) e convite para I2 e I3 | I1 | Concluída (I2 = Felipe, `Felipex-7`, e I3 = `henriquewtk` são colaboradores; tarefas do I2 atribuídas) | — |
| T-020 | Perguntar a disponibilidade (horas/semana) de cada integrante e montar o cronograma | I1 | Concluída (fechada pelo I1 em 08/12/2026) | — |
| T-021 | Decidir as pendências restantes (retenção, monetização, vida, places, público) | I1 | Concluída (D-013 a D-021) | — |
| T-004 | Escrever a spec da Fase 4 (Construção) no `GDD.md` | I1 | Concluída (D-005 a D-012) | — |
| T-005 | Testar as missões M05–M10 jogando até o fim | I3 | Concluída (aprovado pelo I1; M01–M10 passam; dano de queda corrigido; achados viraram D-037 e T-039) | T-002 |
| T-039 | Corrigir M05–M07 e objetivo "ter na mochila" (D-037) | I3 | Concluída (aprovado pelo I1; Collect conta a mochila; M05, M06, M07 e M10 ajustadas; place v19; o teste completo com perfil novo fica para a T-017) | — |
| T-006 | Testar com 2 jogadores ao mesmo tempo (Test → 2 Players) | I3 | Concluída (aprovado pelo I1; 5 testes passam: missões e saque separados por jogador, recurso dividido, fabricação simultânea, largar/pegar entre jogadores; sem erros no servidor) | T-002 |
| T-007 | Testar o layout no celular (emulador do Studio) e o arrastar por toque | I3 | Concluída (aprovado pelo I1; paisagem travada e versão 0.3.0 no place v18; pendências viraram T-037 e T-038) | T-002 |
| T-037 | Testar o arrastar por toque num celular real | I1 | Concluída (09/12: arrasto funcionando no iPhone com o place v111; registro desligado no place v112. 06/12: iPhone 13 Pro Max no gráfico Ultra sem travar no mapa novo; o arrasto deixava ícones presos na tela, 1ª correção no place v82 não bastou; reforçada no place v83 (versão 0.4.1 no rodapé da mochila), mas a v83 tinha um erro meu (`cancelDrag` usada antes de ser definida), corrigido pelo I3 no place v101. 08/12: o I1 ainda viu ícones presos; como a v83 e a v101 mostravam a mesma "0.4.1", a versão passou para 0.4.2 no place v107. Com a v107 publicada, não ficou mais ícone preso, mas o item não ia para o espaço vazio: no iPhone o botão recebe InputEnded quando o dedo sai dele e a seleção pulava de espaço em espaço. Place v110 (versão 0.4.3): o arrasto por toque usa TouchMoved/TouchEnded e corrige também a vírgula que eu tinha tirado do WorldConfig na v105 (dia e noite, combate e lobos não carregavam); 09/12: a v110 ainda falhou no iPhone. Place v111 (versão 0.4.4): `GameConfig.DebugDrag = true` mostra na mochila um registro dos toques que o jogo recebe, para descobrir onde o arrasto se perde; com o mouse, o arrasto funciona. `DebugDrag` voltou para false na v112) | — |
| T-038 | Aumentar os alvos de toque pequenos no celular | I3 | Concluída (aprovado pelo I1; botões com 52 de altura, `ScreenScale` no WindowManager; place v56; o teste no celular de verdade fica na T-037) | — |
| T-008 | Refazer o visual do Refúgio Inicial mantendo as tags e atributos (Guia, 4.6) | I1 | Concluída (aprovada pelo I1; place v47: 120 árvores viraram pinheiros, clareira aberta, carro e móveis com malhas, casas com reboco, lâmpadas acesas, varal e horta da D-041; tags conferidas) | T-002 |
| T-009 | Escrever o `ARCHITECTURE.md` a partir do place real (serviços, remotes, tags, save) | I3 | Concluída (aprovado pelo I1; D-036) | T-002 |

## Ciclo 2 — Fase 4 (Construção)

| ID | Tarefa | Resp. | Status | Depende de |
|----|--------|-------|--------|------------|
| T-010 | Modelar as 11 peças + a bandeira em `ServerStorage/BuildingModels` (GDD Fase 4, 4.4 e 4.9) | I3 | Concluída (aprovado pelo I1; 12 modelos com a colisão igual à BuildingConfig; place v52) | — |
| T-011 | BuildingConfig + BuildingService: bandeira, lote, prévia, grade, rotação, validação, remoção (peças `_TEMP`) | I3 | Concluída (aprovado pelo I1, D-038; place v23; nomes da interface para a T-014 no ARCHITECTURE.md, seção 12) | T-005 a T-007 |
| T-012 | StorageService: baús (mochila ↔ baú) | I3 | Concluída (aprovado pelo I1, D-038; place v28; 12 espaços, só o dono abre, clique/arrasto/metade/guardar tudo, salvo no documento da base) | T-011 |
| T-013 | Salvamento da base (sai e volta, modo "guardada") + níveis 1–2 | I3 | Concluída (aprovado pelo I1, D-038; place v26; base salva em `OperacaoZero_Bases`, mudar de lugar e nível 2 na bandeira) | T-011 |
| T-018 | Missão M11 "Meu canto" + objetivo `Build` + eventos `BaseClaimed`/`Built` | I3 | Concluída (aprovado pelo I1, D-038; place v29; M11 com 3 passos "ter na mochila" antes da bandeira, pela D-037) | T-011 |
| T-019 | Cama (renascimento + descanso), porta e portão só para o dono | I3 | Concluída (aprovado pelo I1, D-038; place v30; porta e portão abrem só no cliente do dono; cama com Seat, energia 3× e renascimento) | T-011 |
| T-040 | M11: pular os passos da bandeira para quem já tem base (D-038) | I3 | Concluída (aprovado pelo I1; `skipToFlag` no MissionService; place v58) | — |
| T-014 | Visual do menu de construção (BuildingUI) e do painel do baú (`ChestPanel`) | I3 | Concluída (aprovado pelo I1; place v49; o botão da mochila no HUD ainda usa Gotham; estilo no ARCHITECTURE.md, seção 12) | — |
| T-015 | Começar a Cidade Abandonada pequena | I1 | Concluída (place v37, feita dentro da T-025) | — |
| T-016 | Trocar as peças `_TEMP` pelos modelos da T-010 | I3 | Concluída (aprovado pelo I1; `cloneModel` sem peças `_TEMP`; place v59; volta ao jogo e foto da bandeira ficam para a T-017) | T-010, T-011 |
| T-017 | Playtest da construção e aprovação da Fase 4 | I1 | Concluída (**Fase 4 aprovada**, 05/12/2026; 10 de 12 critérios do GDD 4.10 testados no Studio; o teste com 2 jogadores fica para a T-031 e o celular de verdade para a T-037; o achado virou a T-043) | T-016 |
| T-043 | Ao mudar a base de lugar, conferir as peças contra árvores, rochas e objetos do mapa (hoje uma árvore pode atravessar a base) | I3 | Concluída (place v101; `Rules.CheckPieces` ao entrar e ao fincar, com prévia vermelha; revisada pelo I1 em 07/12/2026: 57 de 58 árvores recusadas, a outra era um arbusto sem colisão, lugares livres aceitos, servidor e cliente iguais, 0,18 ms com 90 peças) | — |
| T-022 | Escrever a spec da Fase 5 (Mundo) no `GDD.md` | I1 | Concluída (D-022 a D-029) | — |

## Ciclo 3 — Fase 5 (Mundo), começa depois da T-017. Itens marcados "adiantável" podem começar antes.

| ID | Tarefa | Resp. | Status | Depende de |
|----|--------|-------|--------|------------|
| T-023 | Esboço do layout das regiões (vista de cima, com distâncias) | I1 | Concluída (D-040; GDD 5.1a) | — |
| T-024 | Aprovar o layout das regiões | I1 | Cancelada (D-039: o layout já é do I1) | — |
| T-025 | Construir Floresta, Cidade pequena e Zona Industrial com as tags do contrato | I1 | Concluída (primeira versão, place v39: terreno do mapa inteiro, iluminação D-041, rio; Floresta com 10 baús e DOC_02–03; Cidade com 19 baús e DOC_04–06; Zona Industrial com 9 baús e DOC_07–08; 10 tabelas de loot. Os modelos ainda são feitos de blocos: o acabamento fica na T-041) | — |
| T-041 | Acabamento dos modelos do mundo (carros, móveis, roda-gigante, tanques, fachadas) com malhas e texturas, mantendo nomes, tags e atributos | I1 | Concluída (aprovada pelo I1; place v46: carros, bombas do posto, tambores, gôndolas, armários, mesas, prateleiras do mercado, bancadas e tanques trocados por malhas; fachadas com materiais desgastados; e o Refúgio no place v47, junto com a T-008) | T-025 |
| T-042 | Mapa ampliado (D-042): relevo, regiões novas, cavernas e lugares para explorar (GDD 5.1c) | I1 | Concluída (aprovada pelo I1 em 05/12; place v73: todos os lugares prontos. Novos no v73: posto militar, estação no pico, torre de rádio, abrigo de montanhista, pedreira, torre de vigia, vilarejo com igreja, palafitas e estradas, com 31 baús novos. Antes, no v62: terreno 4.000 × 4.000, Serra do Norte, Lago do Vale com cachoeira, gruta, cais, casa do guarda e canoa, Mina São Bento, Gruta do Oeste, Pântano, Litoral com vila de pescadores, farol e navio encalhado, fazenda no Planalto Leste, pinheiros e rochas; 21 baús novos. ) | — |
| T-044 | **Bloco 1 do mundo:** Refúgio (acabamento, saque, perigos, som, luz e história; GDD 5.1d) | I1 | A fazer | T-042 |
| T-045 | **Bloco 2 do mundo:** Floresta + Lago do Vale | I1 | Em andamento | T-042 |
| T-046 | **Bloco 3 do mundo:** Cidade + Colinas do Sul | I1 | A fazer | T-042 |
| T-047 | **Bloco 4 do mundo:** Zona Industrial + Pântano + Floresta Oeste | I1 | A fazer | T-042 |
| T-048 | **Bloco 5 do mundo:** Serra do Norte e cavernas | I1 | A fazer | T-042 |
| T-049 | **Bloco 6 do mundo:** Litoral | I1 | A fazer | T-042 |
| T-050 | **Bloco 7 do mundo:** Planalto Leste | I1 | A fazer | T-042 |
| T-026 | Modelos + animações: Elias, Marta, Raul, Lobo, Infectado, Brutamontes | I1 | A fazer (adiantável) | — |
| T-027 | Escrever as falas: intro, Elias (M01–M11), Marta, Raul | I1 | Concluída (revisada: versões neutras, telas curtas, M05/M06 de acordo com a D-037; o teste da caixa no celular fica para a T-033) | — |
| T-028 | Escrever os 8 documentos do capítulo 1 + cânone secreto | I1 | Concluída (revisada: infectados aprovados, sem spoiler da IA, tom 13+ ok, `ELIAS_CH1` aprovada) | — |
| T-029 | Itens novos (Bandeira, Couro, Carnes, Pé de cabra) + tabelas de loot novas + modelos de contrato do Raul | I1 | Concluída (`GDD.md`, D-032 e D-033; valores para ajustar no playtest) | — |
| T-030 | **Bloco 5A:** dia e noite, barra de vida, combate, Lobo, morte com sacola, zona segura | I3 | Concluída (place v101; ARCHITECTURE seção 14; revisada pelo I1 em 07/12/2026: lobo, golpe, morte e sacola testados no Studio; decisões de design pendentes com o I1 na #25) | T-017 |
| T-031 | Playtest e aprovação do Bloco 5A (incluir o teste de construção com 2 jogadores que ficou da T-017) | I1 | A fazer | T-030 |
| T-032 | **Bloco 5B:** NPCs + diálogo, introdução, Elias entregando missões, loja da Marta, contratos do Raul | I3 | Bloqueada | T-031, T-027 |
| T-033 | Playtest e aprovação do Bloco 5B | I1 | Bloqueada | T-032 |
| T-034 | **Bloco 5C:** Infectado, Brutamontes, mapa e descoberta, nevoeiro, colecionáveis, integração das regiões | I3 | Bloqueada | T-033, T-025, T-028 |
| T-035 | Visual: noite, nevoeiro, caixa de diálogo, loja, mapa, barra de vida | I3 | Concluída (revisada pelo I1 em 07/12/2026; ajuste de 05/12 feito no place v101: "Continuar »" sem o quadradinho; place v68: `WorldConfig` com dia, noite e nevoeiro; `DialogueUI`, `ShopUI` e `MapUI` só com o visual; barra de vida nova no HUD; ARCHITECTURE seção 13) | — |
| T-036 | Playtest final da Fase 5 com 3 jogadores e aprovação | I1 | Bloqueada | T-034 |
