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
