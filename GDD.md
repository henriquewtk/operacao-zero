# GDD — OPERAÇÃO ZERO

**Dono:** Integrante 1 (Coordenação e Game Design)

**Este arquivo tem duas partes:**
- **Parte A — Especificações por fase:** detalhes decididos para cada fase, prontos para o I2 e o I3 executarem.
- **Parte B — GDD v1.0 original:** a visão completa do jogo, sem alterações.

Quando uma spec da Parte A contradiz a Parte B, **vale a Parte A**, que é mais recente. Cada mudança está registrada no `DECISIONS.md`.

---

# PARTE A — ESPECIFICAÇÕES POR FASE

## FASE 4 — CONSTRUÇÃO (spec v1, 03/12/2026)

> **Status:** aprovada pelo I1. Pronta para o I2 e o I3.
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
| 1 | Craft | Fabrique uma Bandeira de base | Na bancada |
| 2 | **Build** (novo tipo) | Finque a bandeira num lugar livre | Evento `BaseClaimed` |
| 3 | Build | Construa 2 fundações | Evento `Built`, peça `Foundation` |
| 4 | Build | Construa 3 paredes (qualquer tipo de parede) | `Wall`, `DoorWall` ou `WindowWall` |
| 5 | Build | Construa um baú | `Chest` |

**Recompensa:** 120 créditos + 120 XP + 4 Tábua.

> Para o I3: são necessários os tipos de objetivo `Build` e os eventos `BaseClaimed` e `Built` no `ServerEvents`, no mesmo padrão dos eventos atuais.

### 4.8 Dados salvos

Decisão técnica do I3. Requisitos do design:
- Salvar: bandeira (posição e rotação no mundo), nível da base, cada peça (ID, posição e rotação **relativas à bandeira**, hora da colocação para a regra dos 60 s), conteúdo dos baús e lista de permissões (vazia).
- **Recomendação:** guardar as bases fora do perfil do jogador (store ou chave separada), para não estourar o limite por chave. Registrar em `DECISIONS.md` quando decidido.
- Nenhuma perda de base em queda de servidor: salvar a base no autosave e ao sair, com a mesma proteção do `PlayerDataService`.

### 4.9 Divisão do trabalho

| Quem | O quê |
|---|---|
| **I2** | Modelos das 11 peças + bandeira em `ServerStorage/BuildingModels`, com os nomes de ID da tabela 4.4. Cada modelo com `PrimaryPart` e tamanho exato da grade. **Sem scripts dentro.** Visual do menu de construção (D-001). |
| **I3** | `BuildingConfig` (com os números desta spec), BuildingService, StorageService (baús), salvamento da base, BuildingController, prévia, controles, M11 e os tipos de objetivo novos. Começa com peças `_TEMP` (blocos simples) para não esperar o I2. |
| **I1** | Ajustar os números no `BuildingConfig` depois do playtest e aprovar a fase (T-017). |

### 4.10 Critérios de conclusão da Fase 4

- [ ] Fabricar a bandeira e fincar num lugar válido. Em lugar inválido aparece o motivo.
- [ ] Construir as 11 peças com prévia verde ou vermelha, rotação e custo correto.
- [ ] O servidor rejeita: peça fora do lote, sem material, sobreposta, acima do limite, nível insuficiente.
- [ ] Remover devolve 100% antes de 60 s e 50% depois. Baú cheio e fundação com peças em cima não saem.
- [ ] O baú guarda itens e eles continuam lá depois de sair e voltar.
- [ ] A cama vira ponto de renascimento e acelera a energia.
- [ ] Porta e portão: o dono passa, outro jogador não.
- [ ] Outro jogador não constrói, remove nem abre baú no seu lote (teste com 2 jogadores).
- [ ] A base some ao sair, volta ao entrar e vai para o modo "guardada" quando o espaço está ocupado.
- [ ] A melhoria para o nível 2 cobra o custo, aumenta o lote e o limite.
- [ ] M11 completa de ponta a ponta com recompensa.
- [ ] Funciona no celular (botões Girar, Colocar e Cancelar).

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
