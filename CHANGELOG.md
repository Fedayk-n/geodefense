# GeoDefense — Olimpo · Changelog

Projeto iniciado como exercício iterativo de desenvolvimento com Claude.
Objetivo: construir um tower defense geométrico e colorido, evoluindo
funcionalidade a funcionalidade, para aprender a trabalhar com IA e
simplesmente pelo prazer de desenvolver.

Plataforma alvo: HTML5/Safari no Mac → iOS futuramente via Xcode/Swift.

---

## v12.5 — atual (`tower-defense.html`)

### Visual — Fundo preto, sem pontinhos
- Canvas agora é fundo preto puro (`#000000`) em vez de azul-marinho
- Tiles de caminho mantêm leve diferenciação escura (`#0a1208`) com overlay dourado
- Pontinhos verdes nos tiles disponíveis removidos completamente
- Grid lines mais sutis (`#0c1620`)

### Mechânica — Trojan libera Dórios mesmo se destruído antes dos 50%
- Se o Cavalo de Troia for morto antes de atingir 50% do percurso, os 16 Dórios + 1 Ciclope são liberados imediatamente a partir do ponto de morte
- Funciona também se morto durante a animação de abertura (90 frames)
- Stat `trojansOpened` contabilizado normalmente

### Balanceamento — Intervalo de spawn dos Dórios alargado
- Intervalo entre cada Dório: 5–25f → **5–50f** (mais variação, saída mais imprevisível)

---

## v12.4 (`game/versions/tower-defense_v12.4.html`)

### Balanceamento — Dórios reforçados
- Quantidade: 8 → **16** por abertura de Cavalo
- HP: 22 → **25** (+15%)
- Velocidade: 1.65 → **1.32** (-20%)
- Intervalo de spawn: 5–15f → **5–25f** (mais variado, saída mais caótica)

---

## v12.3 (`game/versions/tower-defense_v12.3.html`)

### Layout — Poseidon no painel inferior
Botão de Sacrifício a Poseidon movido para o painel de torres (entre o card de detalhes e os botões Pausar/Próxima Onda). Canvas volta a ser direto no main-row sem wrapper de coluna. Msg de status vira linha pequena abaixo do botão Poseidon.

### Zeus — botão HUD removido, toggle interno na aba
Botão "⚡ Zeus" sumiu da barra superior. A aba "⚡ Zeus" no painel lateral agora tem um botão toggle em largura total que indica o estado (inativo → fundo transparente; ativo → fundo âmbar, texto escuro).

### Poseidon — tiles mais opacos
Alpha das tiles do caminho aumentado de 0.55 para 0.78.

### Dórios — spawn irregular
Intervalo entre cada Dório varia aleatoriamente entre 5 e 15 frames (antes era fixo 10). Saída mais orgânica e caótica.

---

## v12.2 (`game/versions/tower-defense_v12.2.html`)

### Dórios — spawn escalonado + visual quadrado + som de multidão
Os 8 Dórios saem um a cada 10 frames (≈6/s) enquanto o Cavalo continua marchando, em vez de todos sobrepostos de uma vez. Visual alterado para quadradinhos marrons com detalhe de escudo horizontal — categoria visual distinta dos Ciclopes. Som de multidão ao abrir: 6 vozes sawtooth sobrepostas com pitch aleatório.

### Trojan — armadura alta em vez de invulnerabilidade
Armadura fixa de 28 (≈70% do dano base de Ájax) desde o spawn. Imune a slow/gelo (é de madeira). Ao abrir e liberar os filhos, perde a armadura (armor → 0) mas mantém imunidade ao slow. Visual: apenas glow dourado durante a abertura; sem mais borda azul.

### Layout — Poseidon abaixo do canvas
Sacrifício a Poseidon movido para baixo do mapa (coluna canvas), fora do painel inferior de torres. Resolve o deslocamento do HUD causado pelo crescimento do painel lateral.

### Roadmap — dois itens adicionados
Fundo preto sem pontinhos e labirinto mais longo adicionados ao backlog no CLAUDE.md.

---

## v12.1 (`game/versions/tower-defense_v12.1.html`)

### Cavalo de Troia — invulnerabilidade pré-abertura
Trojan é imune a projéteis enquanto não atingir 50% do percurso e durante o período de abertura (openTimer). Visual: borda branco-azulada pulsante no estado de marcha; borda dourada durante abertura. Balas deflectidas geram partículas marrons. Garante que os Dórios sempre sejam liberados.

### Side panel — 3 abas no topo
Reestruturado: barra de abas no topo do painel com "Onda", "Estatísticas" e "⚡ Zeus". Cada aba ocupa toda a área abaixo da barra. A aba "Onda" reúne onda atual + invasores + próxima onda em sequência vertical.

### Modo Zeus — movido para aba
Controle de Zeus saiu do topo do painel e virou terceira aba. Campo de edição de ouro removido (torres e Poseidon já são gratuitos automaticamente). Botão "Ir para esta Onda" em largura completa, select de onda com espaço suficiente. Ativar Zeus via botão HUD abre a aba automaticamente.

### Poseidon — cores invertidas
Frente da onda agora é a mais clara (`#80c8f8` espuma), seguida de azul médio, com a parte traseira mais escura (`#102060`). Antes estava ao contrário.

### Poseidon — gratuito no Zeus mode
`activateTsunami()` ignora custo e verificação de ouro quando `zeusMode=true`. Botão mostra "Gratuito (Zeus ⚡)".

---

## v12 (`game/versions/tower-defense_v12.html`)

### Sistema de Estatísticas
Objeto `stats` rastreia ao longo de toda a partida: abates e dano por herói, ouro ganho/gasto, vidas perdidas, Poseidon invocado, Cavalos abertos. Exibido no painel lateral (aba "Estatísticas") e na tela de fim de jogo.

### Cavalo de Troia + Dórios (novos inimigos)
- **Trojan** (`type:'trojan'`): pentágono marrom (`#8B5E3C`). Para ao atingir 50% do percurso, aguarda 90 frames (animação pulsante dourada) e libera 8 Dórios + 1 Ciclope via `spawnTrojanChildren`.
- **Dorian** (`type:'dorian'`): círculo pequeno (`#c87840`), velocidade 1.65 (mais rápido de todos).
- Aparece nas ondas 4 e 10.

### 12 Ondas
WAVE_DEFS reescrito com 12 ondas e pool embaralhado (Fisher-Yates) para mistura orgânica. Monstros mistos (`mixed:[]`) são embaralhados com os principais; mini-chefe aparece ao final com gap de spawn.

### Poseidon — Visual Aprimorado
- `pathCellDist` (Map cell→distância ao longo do caminho) calculado em `setActivePath`.
- Tsunami coloriza tiles do caminho em gradiente azul (3 faixas: `#1040a0 → #2060d0 → #60a8f0`) conforme avança.
- Substituídas constantes antigas por `TSUNAMI_PUSH_PER_TILE=50`, `TSUNAMI_TILE_WIDTH=40`, `TSUNAMI_NUM_TILES=3`.
- `tsunami.hitZone` agora é array de 3 Sets independentes (uma por tile de onda).

### Poseidon — UI com Cooldown e Custo
- Cooldown de 2400 frames (~40s) após cada uso.
- Custo em ouro proporcional ao cooldown restante (100→0 ouro conforme cooldown decai).
- Botão mostra estado: "Disponível na onda 3" / "⏱ Xs | 💰N ouro" / "Gratuito".

### UI de Torres Redesenhada
- Botões verticais (50×50 ícone + custo embaixo) em fileira horizontal.
- Card de detalhe lateral com nome, epíteto e 3 barras relativas (Dano / Alcance / Cadência).
- Dados do card definidos em `TOWER_CARD_DATA`.

### Modo Zeus Reestruturado
- Painel Zeus movido para o topo do side-panel (visível só quando ativo).
- Controles: campo ouro, select de onda (com descrição dinâmica), botão ▶.
- Zeus ativo: vidas mostram `∞`, sem game over, sem dedução de ouro/vidas.

### Aba de Estatísticas no Side Panel
- Tabs "Próxima Onda" e "Estatísticas" no rodapé do painel lateral.
- Aba de stats atualiza a cada 10 frames.

### Tela de Fim com Stats
- `showOverlay` aceita parâmetro `withStats` (padrão `false`).
- Vitória e derrota exibem o resumo completo da partida no overlay.

---

## v11 (`game/versions/tower-defense_v11.html`)

### Atalante — slow parcial (rework)
Paralisia total substituída por lentidão: inimigo reduzido a **25% da velocidade** durante o slow.
- Duração aumentada: 45 → **65 frames** (efeito líquido similar, mas inimigo se move visivelmente)
- Anel de gelo giratório com opacidade reduzida (`0.4 + 0.2×sin`) para combinar com o movimento

### Hárpia Sombria — nova inimiga (fast2) `→ ondas 6 e 9`
Variante âmbar escuro da Hárpia com mecânica de **esquiva**: anula projéteis com 35–45% de chance enquanto não estiver sob slow. Atalante é o counter natural.
- Onda 6: 6 Hárpias normais + 6 Sombrias intercaladas
- Onda 9: 5 Hárpias normais + 13 Sombrias (maioria)
- Visual: triângulo âmbar (`#b06820`) com asa animada; partícula dourada na esquiva

### Cíclope Ancestral — novo inimigo (basic2) `→ ondas 3 e 7`
Variante vermelho-escuro do Cíclope com **regeneração de HP**: recupera 0.3 HP/frame (~18 HP/s) enquanto não estiver sob slow. Obriga cobertura densa de torres ou uso de Atalante.
- Onda 3: 10 Ciclopes + 2 Ancestrais misturados
- Onda 7: 7 Ciclopes + 8 Ancestrais (maioria)
- Visual: círculo `#c03060`, olho único (igual ao Ciclope), partículas verdes a cada 30 frames

### Painel lateral — ondas mistas
"Invasores desta onda" agora exibe um bloco por tipo quando a onda tem inimigos misturados, com ícone, stats e badge de habilidade especial ("Esquiva projéteis" / "Regenera HP").
Preview da próxima onda também lista os tipos adicionais.

### Sistema de spawn — ondas mistas
`WAVE_DEFS` suporta campo `mixed`: array de grupos adicionais intercalados aleatoriamente (Fisher-Yates) com o grupo principal.

---

## v10 — (`tower-defense_10.html`)

### Atalante, a Caçadora — nova torre de suporte
Torre de lentidão. Projéteis congelam o inimigo por **0.75s** (45 frames).
- **Alvo:** primeiro inimigo da fila (mais avançado no caminho) que **não** esteja já congelado — comportamento de suporte, distribui o slow entre vários inimigos
- **Cadência:** 30 frames (0.5s) — ligeiramente mais rápida que a duração do slow
- **Dano:** ~7 (baixo — o valor está no slow, não no dano)
- **Alcance:** 100px | **Custo:** 65 ouro
- **Visual:** corpo hexagonal azul-gelo (`#40d0e8`), cano em seta/agulha
- **Inimigo congelado:** anel de gelo pontilhado rotacionando ao redor do inimigo

### Sem barras de recarga
Removidas as faixas de cooldown sob as torres (experimento de versão).
O recuo visual dos canhões já comunica o ritmo de disparo.

---

## v9 — (`tower-defense_9.html`)

### Polimento visual e mecânico

**Indicador de versão:** mais visível no HUD (azul + negrito).

**Minotauro:** cor alterada de roxo para marrom/couro (`#7a4018`). Imagens do painel lateral atualizadas: chifres, asa da Hárpia e olho grande do Ciclope.

**Midas (boss final):** recálculo a cada 10s (600 frames), pausa de 3s de invulnerabilidade, pulsa 3× durante a pausa. Speed -15% (0.38) e HP +5% (3780).

**Minos — mecânica revisada:** chance base aumentada para 20%, diminuindo 5% por cada torre já destruída naquela passagem (após 4 torres: base = 0%). Minos para 1 segundo antes de destruir (dá tempo de ver o que está acontecendo). Torre alvo pisca vermelho durante a pausa. Torre destruída realiza fade-out de 3s.

**Poseidon — arrasto proporcional à onda:** velocidade do drag limitada à velocidade real da frente da onda (`TOTAL_PATH_LEN/TSUNAMI_DURATION` ≈ 2–3px/frame). Inimigos não se deslocam mais rápido que a onda os leva.

**Recuo dos canhões:** visual de recuo do cano ao disparar, retornando ao longo de ~33% do tempo de recarga. Aquiles alterna entre o cano esquerdo e direito a cada disparo (projétil sai do cano correto).

---

## v8 — (`tower-defense_8.html`)

### Wave swap: Minos → onda 5, Midas → onda 10 (boss final)
- Minos agora aparece como mini-chefe na onda 5 (HP 1000, reduzido para ser viável
  nessa fase). Midas sobe para a onda 10 como boss definitivo (HP 3600, speed 0.45).

### Midas: nova fórmula de armadura (15% do ouro)
- Antes: `floor(ouro/10)`. Agora: `floor(ouro × 0.15)`.
  Com 300 de ouro: armadura 45. Com 1000: armadura 150. Punição maior por acúmulo.
- Escala de cor: Midas fica cinza (< 100 ouro) ou dourado (≥ 1000 ouro), interpolando
  pelo ouro atual do jogador. Atualizada a cada recálculo.

### Midas: pausa de recálculo com invulnerabilidade
- A cada 300 frames (5s), Midas para completamente por 60 frames (1s).
  Durante a pausa: invulnerável (balas ricocheteiam), aura pulsante branca.
  Ao retomar: armadura e cor atualizadas, partículas douradas.

### Minos: nova mecânica de destruição por proximidade
- Mecânica anterior (burst counter) substituída. Nova: quando Minos entra em
  80px de uma torre, calcula uma vez: chance = 5% base + 1% por cada ponto de
  dano que AQUELA torre causou a Minos. Quanto mais a torre atacou, mais risco.
  Som sintetizado + partículas cinzas/vermelhas ao destruir.

### Poseidon: arrasto gradual (sem teleporte)
- Inimigos atingidos pelo tsunami agora deslizam para trás ~8px/frame durante
  ~16 frames (~0.27s). Antes: teleporte instantâneo. Agora: arrastados visivelmente.

### Dev panel: editor de ouro + modo Zeus
- Campo numérico para definir ouro diretamente + botão "💰 Set".
- Botão "⚡ Zeus": modo onde torres são colocadas sem custo de ouro.
  Botão fica dourado quando ativo.

### Visual — Minotauro, Midas, Minos
- **Minotauro**: dois chifres curvos nos pontos superiores do pentágono.
- **Midas**: aura dourada permanente (shadowBlur 16); branca e pulsante durante recálculo.
- **Minos**: aura vermelha pulsante (shadowBlur 18–26).

### Mapa aleatório: qualidade mínima garantida
- `generateRandomPath()` agora retenta até 20 vezes se o caminho gerado tiver
  menos de 36 tiles. Elimina mapas curtos demais.

### ROADMAP.md criado
- Arquivo `ROADMAP.md` lista todas as funcionalidades adiadas, marcadas por autor
  ([Marlo] ou [Claude]) e organizadas por categoria.

---

## v7 — (`tower-defense_7.html`)

### Mapa aleatório por partida
- Removida a troca de mapa no meio do jogo (destruía torres). Agora um mapa
  procedural é gerado ao iniciar cada partida: segmentos horizontais e verticais
  alternados, começa na esquerda, sai pelo fundo. Cada partida tem layout único.

### Midas: armadura recalculada a cada 5 segundos
- A cada 300 frames, a armadura do Midas é recalculada como `floor(ouro/10)`.
  Se o jogador gastou ouro, a armadura cai; se ganhou ouro com outros monstros,
  a armadura sobe. Flash dourado de partículas indica o recálculo.

### Poseidon: push individual ao ser atingido pela onda
- Cada inimigo é empurrado no momento em que a frente da onda o alcança
  (comportamento restaurado da v5). Distância randômica individual: 91–169px.
  O efeito de tempestade (slowdown) permanece durante toda a duração.

### Som de onda ao ativar Poseidon
- Som sintetizado via Web Audio API: ruído branco filtrado com envelope de volume,
  simula som de onda oceânica. Gerado em tempo real, sem arquivo externo.

### Botão de Pausa + atalho Espaço
- Botão "⏸ Pausar" no painel inferior. Tecla Espaço como atalho.
  Quando pausado: updates congelam, overlay "PAUSADO" aparece no canvas.

### Visual — Hárpia e Ciclope
- Hárpia: **uma asa** só (lado esquerdo/traseiro), mais aerodinâmica.
- Ciclope: olhos **50% maiores** (radius ×0.34 vs ×0.22 anterior).

### UI — versão e seletor de onda (dev)
- `v7` discreto no canto do HUD.
- Painel dev abaixo do painel principal: select de onda 1–10 + botão "▶ Ir"
  para saltar direto a qualquer onda sem jogar as anteriores. Mantém torres e ouro.

---

## v6 (`tower-defense_6.html`)

### Segundo mapa (ondas 6–10)
- Novo caminho entra pela esquerda (row 5), sobe até o topo, percorre toda a largura
  da tela para a direita, desce, volta para a esquerda pelo meio, e sai pela base (col 5).
  Cria zonas de fogo completamente diferentes do mapa 1.
- Troca ocorre automaticamente ao terminar a onda 5. Torres sobre o novo
  caminho são removidas com **100% de reembolso** do ouro.
- Anúncio visual: "⚡ Novo Território — Ondas 6-10" por 6s.

### Countdown automático entre ondas
- Após cada onda, contador de 5s aparece no canvas com barra de progresso.
- Ao zerar, a próxima onda é enviada automaticamente.
- Botão "Próxima Onda" ainda antecipa se o jogador quiser.

### Armadura Midas = ouro ÷ 10
- Antes: `floor(ouro/100)`. Agora: `floor(ouro/10)`.
- Com 300 de ouro ao spawnar Midas → armadura 30. Mais agressivo.

### Visual dos inimigos
- **Ciclope:** olho único que mira na torre mais próxima — pupila se desloca
  na direção da ameaça. Pisca a cada ~80 frames.
- **Hárpia:** asas animadas (triângulos batendo com `sin(Date.now/100)`)
  nas laterais do corpo triangular. Cor amarela semitransparente.
- **Demais tipos:** olhos removidos — menos ruído visual.

### Poseidon — rework completo
- **Mecânica:** enquanto a onda percorre o caminho, cria uma tempestade gradual.
  Intensidade 0→80%→0 ao longo do trajeto (ramp 0–40%, plateau 40–60%, ramp 60–100%).
- **Efeito:** velocidade dos inimigos e cadência das torres reduzidas em até 80%.
- **Ao terminar:** todos os inimigos vivos são empurrados para trás uma distância
  aleatória de 91–169px (130px ±30%).
- **Visual:** overlay escuro pulsante, texto "⛈ Tempestade de Poseidon", relâmpagos
  em zigzag aleatórios quando intensidade > 40%.

### Rebalanceamento (monstros comuns apenas, não chefes)
- Ciclopes e Minotauros: HP ×1.2, velocidade ×0.8. Hárpias, Midas e Minos: sem alteração.

---

## v5 (`tower-defense_5.html`)

### Balanceamento — chefes
- **Midas (mini-chefe, onda 5):** HP triplicado (300 → 900), velocidade reduzida
  em 30% (0.9 → 0.63). Era fácil demais de matar antes que chegasse perto.
- **Minos (chefão final, onda 10):** HP triplicado (1200 → 3600), velocidade
  reduzida em 30% (0.7 → 0.49). Deve ser uma ameaça épica e lenta, não
  algo que morre antes de cruzar metade do mapa.
- Barra de HP do painel lateral ajustada (MAX_HP 1200 → 3600).

### Sistema de Sacrifícios
- Poderes especiais passam a se chamar **Sacrifícios** — thematicamente mais
  coerente com a mitologia grega (oferendas aos deuses em troca de favores).
- **Sacrifício a Poseidon:** botão adicionado ao painel inferior. Invoca o
  tsunami que viaja do fim ao início do labirinto empurrando inimigos.
  Custo: gratuito por enquanto (fase de testes). Custo em ouro será adicionado
  em versão futura junto ao sistema completo de sacrifícios.
- Tecla [T] mantida como atalho de desenvolvimento.

---

## v4 (`tower-defense_4.html`)

### Correção de nomenclatura
- Reorganização dos arquivos: `tower-defense_4.html` (que era a versão
  atual) renomeado para `tower-defense.html`; `tower-defense.html` em
  `versions/` renomeado para `tower-defense_0.html` (era a v0).

---

## v3 (`tower-defense_3.html`)


### Adições
- **Armadura:** inimigos com armadura reduzem o dano recebido ponto a ponto
  (1 de armadura = −1 de dano, mínimo 1). Visualmente representada por
  um anel tracejado ao redor do inimigo com indicador `🛡N`.
- **Midas (mini-chefe, onda 5):** aparece após todos os inimigos da onda.
  Sua armadura é dinâmica: `floor(ouro_do_jogador / 100)`. Objetivo: punir
  acúmulo excessivo de ouro e forçar o jogador a gastar entre ondas.
  Forma: hexágono dourado.
- **Minos (chefão final, onda 10):** rei do labirinto. Mecânica especial:
  se acumular mais de 200 de dano em burst de uma torre, para em frente
  a ela por ~0.5s e a destrói. Força o jogador a distribuir o dano entre
  múltiplas torres. Forma: diamante com coroa.
- **Dano randômico:** torres não causam mais dano fixo. O valor oscila ±20%
  em torno do base. Motivo: adicionar tensão e imprevisibilidade ao combate.
- **Números de dano flutuantes:** cada acerto exibe o dano causado acima
  do inimigo. Dano bloqueado pela armadura aparece acinzentado com seta ▼.
  Dano alto em vermelho, médio em amarelo, baixo em verde.

### Correções
- **Poseidon ainda mais lento:** duração aumentada de 420 para 720 frames
  (~12s). O tsunami deve ser uma onda épica e lenta, não um flash.
- **Nomenclatura de arquivos:** `tower-defense.html` é sempre a versão
  atual; versões anteriores arquivadas como `tower-defense_vN.html`.

---

## v2 (`tower-defense_v2.html`)

### Adições
- **Glaukopis (olhos de Atena):** ao posicionar o mouse em célula
  disponível com torre selecionada, exibe círculo pontilhado animado
  mostrando o alcance da torre. Azul = ouro suficiente; vermelho = sem
  ouro. Label "✦ Glaukopis" acima do anel. Concebido como poder padrão
  agora, a ser transformado em poder comprável futuramente.
- **Nomes mitológicos completos:**
  - Torres: **Ájax, o Colosso** (canhão) e **Aquiles, o Veloz** (metralhadora).
    Nomes genéricos ("Canhão", "Metralhadora") removidos — o jogador
    aprende pelo jogo.
  - Inimigos: **Ciclope** (básico), **Hárpia** (veloz), **Minotauro**
    (tanque), **Hidra** (chefão). Nomes escolhidos por similaridade de
    características com o tipo.
  - Poderes futuros reservados aos deuses: Zeus (raio), Poseidon (tsunami),
    Hermes (velocidade), Hefesto (upgrade de dano).
  - Reserva: deuses para poderes especiais, heróis para torres.
- **Poseidon Tsunami:** viaja do FIM para o INÍCIO do labirinto (não do
  início para o fim como na v1). Empurra inimigos para trás no caminho.
  Lógica de "cada inimigo é empurrado apenas uma vez por tsunami".
  Ativado com tecla [T] para testes. Razão da direção: é um tsunami que
  empurra os inimigos de volta, como uma onda do mar que recua.
- **Barra de recarga sempre visível:** cheia e verde quando a torre está
  pronta, esvazia ao atirar, recarrega gradualmente. Pulso branco quando
  totalmente pronta.
- **Nome do herói no hover:** ao passar o mouse sobre uma torre existente,
  exibe o nome mitológico acima.

### Correções
- **Spawn constante:** o sistema antigo acumulava delays incorretamente,
  causando rush de inimigos no início da onda. Refatorado para ticker de
  intervalo fixo por onda (`SPAWN_INTERVAL` em frames).

---

## v1 (`tower-defense_v1.html`)

### Adições
- **Painel lateral (1/4 da largura):** exibe informações da onda atual
  e preview da próxima, com barras de HP, velocidade e quantidade.
  Valores numéricos reais expostos para facilitar o desenvolvimento
  e balanceamento iterativo.
- **Ícone miniatura do inimigo** no painel lateral, usando o mesmo
  estilo geométrico do jogo.
- **Barra de progresso da onda** (inimigos restantes).
- **Preview da próxima onda** com todos os stats.

### Correções
- **Bug de spawn:** sistema anterior usava `delay: i * 40` acumulado
  de forma incorreta, gerando rush no início e silêncio no fim.
  Novo sistema: contador global que dispara um inimigo a cada
  `SPAWN_INTERVAL` frames — fluxo constante durante toda a onda.
- **Balanceamento inicial:** HPs e intervalos ajustados para jogo mais
  desafiador e consistente.

---

## v0 — Versão inicial (não arquivada)

### Funcionalidades implementadas
- **Engine básica:** canvas HTML5, loop de jogo com requestAnimationFrame.
- **Mapa:** grid de tiles 40×40px, 780×480px. Caminho fixo em zigue-zague
  com marcadores START e END.
- **2 torres:**
  - Canhão (futuro Ájax): dano 40, alcance 110px, cadência lenta.
  - Metralhadora (futuro Aquiles): dano 12, alcance 80px, cadência rápida.
- **4 tipos de inimigo** com formas geométricas distintas:
  - Básico: círculo | Veloz: triângulo | Tanque: pentágono | Chefão: diamante.
- **Olhinhos que piscam** em todos os inimigos (detalhe de personalidade).
- **Projéteis com rastro de luz** que rastreiam o alvo (homing).
- **Sistema de ouro, vidas e score.**
- **10 ondas** com dificuldade crescente.
- **Partículas** em mortes e impactos.
- **Venda de torres** com recuperação de 50% do custo.
- **HUD** com ouro, vidas, onda e score.
- **Overlay** de início, vitória e derrota.
- **Suporte a touch** (base para iOS futuro).

### Decisões de design
- Estilo **geométrico colorido** sobre fundo escuro.
- Fundo escuro (#0a1520) com caminho em bege/areia e torres coloridas.
- Inimigos com cores por tipo: vermelho (básico), amarelo (veloz),
  roxo (tanque), vermelho escuro (chefão).
- Tema mitológico grego reservado desde o início como identidade do jogo.
