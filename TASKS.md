# TASKS — OPERAÇÃO ZERO

**Status possíveis:** A fazer · Em andamento · Bloqueada (diz por quê) · Em revisão · Concluída

**Como usar:**
- Cada integrante atualiza o status das **próprias** tarefas.
- Só o I1 cria tarefas novas ou muda o responsável.
- Ao concluir, envie o relatório (Guia, Seção 8.4) no grupo.

## Ciclo 1 — Fechar a Fase 3 e preparar a Fase 4

| ID | Tarefa | Resp. | Status | Depende de |
|----|--------|-------|--------|------------|
| T-001 | Decidir as pendências urgentes (divisão de papéis, versão, documentos, NPCs) | I1 | Concluída (D-001 a D-004) | — |
| T-002 | Adicionar I2 e I3 como colaboradores no Team Create do place | I1 | A fazer | — |
| T-003 | Repositório GitHub dos documentos (henriquewtk/operacao-zero) e convite para I2 e I3 | I1 | Em andamento (repositório criado e documentos enviados; falta confirmar os convites) | — |
| T-020 | Perguntar a disponibilidade (horas/semana) de cada integrante e montar o cronograma | I1 | A fazer | — |
| T-021 | Decidir as pendências restantes (retenção, monetização, vida, places, público) | I1 | Concluída (D-013 a D-021) | — |
| T-004 | Escrever a spec da Fase 4 (Construção) no `GDD.md` | I1 | Concluída (D-005 a D-012) | — |
| T-005 | Testar as missões M05–M10 jogando até o fim | I3 | A fazer | T-002 |
| T-006 | Testar com 2 jogadores ao mesmo tempo (Test → 2 Players) | I3 | A fazer | T-002 |
| T-007 | Testar o layout no celular (emulador do Studio) e o arrastar por toque | I3 | A fazer | T-002 |
| T-008 | Refazer o visual do Refúgio Inicial mantendo as tags e atributos (Guia, 4.6) | I2 | A fazer | T-002 |
| T-009 | Escrever o `ARCHITECTURE.md` a partir do place real (serviços, remotes, tags, save) | I3 | Em revisão | T-002 |

## Ciclo 2 — Fase 4 (Construção)

| ID | Tarefa | Resp. | Status | Depende de |
|----|--------|-------|--------|------------|
| T-010 | Modelar as 11 peças + a bandeira em `ServerStorage/BuildingModels` (GDD Fase 4, 4.4 e 4.9) | I2 | A fazer | — |
| T-011 | BuildingConfig + BuildingService: bandeira, lote, prévia, grade, rotação, validação, remoção (peças `_TEMP`) | I3 | A fazer | T-005 a T-007 |
| T-012 | StorageService: baús (mochila ↔ baú) | I3 | A fazer | T-011 |
| T-013 | Salvamento da base (sai e volta, modo "guardada") + níveis 1–2 | I3 | A fazer | T-011 |
| T-018 | Missão M11 "Meu canto" + objetivo `Build` + eventos `BaseClaimed`/`Built` | I3 | A fazer | T-011 |
| T-019 | Cama (renascimento + descanso), porta e portão só para o dono | I3 | A fazer | T-011 |
| T-014 | Visual do menu de construção (BuildingUI) | I2 | Bloqueada | T-011 (nomes dos elementos) |
| T-015 | Começar a Cidade Abandonada pequena | I2 | A fazer | — |
| T-016 | Trocar as peças `_TEMP` pelos modelos do I2 | I3 | Bloqueada | T-010, T-011 |
| T-017 | Playtest da construção e aprovação da Fase 4 | I1 | Bloqueada | T-016 |
