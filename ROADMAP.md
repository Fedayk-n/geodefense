# GeoDefense — Olimpo · Roadmap

Ideias e funcionalidades adiadas para versões futuras.
Marcadas com [Marlo] (ideia do usuário) ou [Claude] (sugestão).
Versão-alvo indicada como `→ vN` quando definida.

**Regra de nomenclatura:** heróis = torres | deuses = poderes especiais | monstros = inimigos

---

## Torres (Heróis)

### [Marlo] Hércules — o Colossal
Dano muito alto, cadência alta, **chance de crítico** (dano ×2).
O herói grego por excelência — força bruta e imprevisível.
- Custo: ~120 ouro (caro por ser superior)
- Dano base: ~60, crítico: ~120 (chance ~15%)
- Mecânica nova: `rollCrit()` — verificação por disparo, partícula dourada no crítico

### [Claude] Meleagro — o Flamejante
Torre de **fogo com DoT** (damage over time). Inspirada em Prometeu, que roubou o
fogo dos deuses, mas como Prometeu é Titã e não herói, o nome vai para Meleagro —
herói cuja vida estava ligada a um tronco em chamas (mito das Moiras).
- Mecânica nova no engine: `burnDuration` e `burnDps` no objeto inimigo
- A cada frame com `burnDuration > 0`: aplica dano e decrementa contador
- Múltiplas torres podem refresco o burn (reset do timer)
- Visual: partículas laranja/vermelhas acima do inimigo enquanto queima

### [Marlo+Claude] Diomedes — o Trespassador (pierce)
Torre de **projétil perfurante**: atravessa até 3 inimigos em linha, com dano
decrescente (100% → 70% → 40%). Inspiração direta — Diomedes é o maior lanceiro
da Ilíada depois de Aquiles, o único herói que feriu dois deuses (Ares e Afrodite)
com a lança. "Trespassar o intransponível" é exatamente a identidade dele.
- Custo: ~100 ouro
- Dano base: ~30 (médio — valor está na penetração múltipla)
- Mecânica nova: bala com `pierceLeft: 3`, `pierceDmgMult: 1.0` (reduz 0.3 por impacto)
- Bullet não é destruída ao acertar — continua até `pierceLeft === 0`
- Visual: projétil mais longo/pontiagudo para indicar lance

**Nota sobre upgrades:** a ideia da *Lança de Pélion* (dada por Quíron a Peleu,
depois a Aquiles) como equipamento que daria pierce para uma torre existente é
muito boa — mas depende do sistema de upgrades/equipamentos ser implementado
primeiro. Anotar aqui para revisitar quando o sistema de upgrades existir.

### [Claude] Herói a nomear — o Caçador (slow/lentidão)
Inspirado em Ártemis (deusa da caça), mas com nome de herói.
Sugestão: **Atalante** (heroína, caçadora excepcional, associada a Ártemis).
- Projéteis imobilizam o inimigo por ~30 frames (0.5s)
- Dano baixo — valor está na desaceleração para outras torres aproveitarem
- Visual: inimigo fica translúcido/cinza durante o slow

---

## Inimigos (Novos Tipos)

### [Marlo] Hárpia Sombria (fast2) `→ v11`
Variante da Hárpia com **esquiva**: anula projéteis de dano baixo se não estiver sob slow.
Objetivo: tornar Aquiles menos dominante em ondas rápidas; Atalante é o contador natural.
- Cor: `#b06820` (âmbar escuro, distinta da Hárpia dourada)
- `dodgeChance`: probabilidade de anular cada projétil quando não congelada
- Posicionamento: onda 6 (metade), onda 9 (maioria)

### [Marlo] Cíclope Ancestral (basic2) `→ v11`
Variante do Cíclope com **regeneração de HP**: recupera vida fora do slow, forçando cobertura densa de torres ou uso de Atalante entre zonas de alcance.
- Cor: `#c03060` (vermelho mais escuro)
- `regenRate: 0.3` HP/frame (18 HP/s), pausa se `slowTimer > 0`
- Visual: partículas verdes sutis a cada 30 frames
- Posicionamento: onda 3 (2–3 misturados), onda 7 (maioria)

---

## Poderes Especiais (Deuses)

> Sistema completo de sacrifícios com custo em ouro — pendente de v futura.

### Poseidon — Tsunami *(já implementado)*
Custo em ouro pendente. Botão está gratuito por ora.

### [Marlo] Bençãos de Atena v2 — Oráculo
Ao posicionar torre, colorir o anel de alcance (Glaukopis) com gradiente verde→vermelho baseado em quantos waypoints do caminho estão dentro do alcance (`calcExposureScore`). Label mostra `✦ Glaukopis  N%`.
- `score = waypointsNoAlcance / totalWaypoints`
- Fill do círculo: verde (score alto) → amarelo → vermelho
- Nome da bênção: "Oráculo de Atena" — visão estratégica além do alcance visual

### [Claude] Zeus — Raio
Acerta **todos os inimigos na tela** simultaneamente com dano fixo.
Visual épico: raios em zigzag de cima para cada inimigo.

### [Claude] Hermes — Celeridade
Acelera a cadência de **todas as torres** em ~50% por 10 segundos.
Custo alto — reservado para ondas difíceis.

### [Claude] Hefesto — Forja
Dano de todas as torres aumentado em +50% temporariamente (15s).
Ou: bomba de área que explode no ponto onde o jogador clicar.

---

## Design

### [Marlo] Cada torre com papel insubstituível
Design goal: cada torre deve ser necessária em alguma situação, sem substituto.
- Ájax: dano alto em alvos lentos/tanques
- Aquiles: DPS em alvos normais
- Atalante: counter de Hárpia Sombria (esquiva) e Cíclope Ancestral (regen)
- Hércules futuro: críticos para boss; Diomedes: linhas densas
Orientar design de novos inimigos para reforçar este papel.

### [Claude] Overkill visível
Mostrar dano desperdiçado em inimigo que morre com excesso de dano (indicador de eficiência de posicionamento). Ex: número em cinza com seta ↑ indicando overkill.

---

## Mecânicas

### [Claude] Upgrade de torres (nível 2 / 3)
Clicar em uma torre existente + gastar ouro: aumenta dano/alcance/cadência.
Indicador visual de nível (estrela ou badge acima da torre).

### [Marlo] Modo 2× acelerado
Botão para dobrar a velocidade do jogo. Útil para ondas fáceis.

### [Claude] Inimigos com habilidades especiais
- Cura: Medusa ou Hidra (regenera HP enquanto se move)
- Escudo: inimigo com escudo absorve N de dano antes de ser vulnerável
- Spawn de minions: ao morrer, libera 2-3 inimigos menores

### [Claude] Sistema de fase (Act 1 / Act 2 / Act 3)
Após vencer as 10 ondas, o jogo continua com dificuldade escalonada.
Novo cenário visual, inimigos mais fortes, novos bosses.

---

## Plataforma

### [Marlo] Estatísticas de partida `→ v11`
Registrar e exibir dados por partida para análise de balanceamento:
- Torres construídas (tipo, quantidade, posição)
- Ouro acumulado e gasto por onda
- Vidas perdidas por onda e por tipo de inimigo
- Dano total por torre (quem foi mais efetivo)
- Ondas completadas vs falhou em qual onda
- Tela de fim de partida com resumo das stats
- Exportar ou exibir histórico das últimas N partidas

---

## Chefes — Evoluções Futuras

### [Marlo] Midas v2 — o Dom Envenenado
Em fases avançadas, Midas **doa ouro ao jogador** imediatamente antes de recalcular a armadura.
O jogador instintivamente gasta o ouro comprando torres — e Minos entra junto para destruí-las.
Tensão entre ganância e prudência; punição emergente sem regra explícita.

### [Marlo] Confronto final — Midas + Minos simultâneos
Fase avançada: Midas e Minos entram juntos no labirinto.
- Midas doa ouro → jogador compra torres → Minos destrói as torres recém-compradas
- Jogador fica com menos torres E Midas com armadura mais baixa (gastou o ouro)
- Dinâmica perversa: a "solução" cria o problema

---

## Plataforma

### [Marlo] Mobile — Phase 1 (CSS scale)
Abordagem rápida (~2h): CSS transform scale no `#game-wrapper` baseado em `window.innerWidth`.
- Landscape obrigatório
- `if(window.innerWidth < 800) scale = innerWidth/1040`
- Sem mudança de layout ou lógica de jogo

### [Marlo] Mobile — Phase 2 (layout responsivo, v12+)
Layout responsivo completo: canvas full-width, side panel abaixo, botões 44px touch targets, dev panel oculto em mobile.

### [Marlo] Publicar no itch.io
Criar página de jogo no itch.io após publicação no GitHub Pages.
Interface de vitrine: capa, descrição, botão de play embutido no browser.
Ideal para compartilhar com amigos de forma apresentável.

### [Marlo] iOS — Xcode / Swift + SpriteKit
Migração para app nativo iOS.
Controles: touch otimizado, haptic feedback.
Etapas: protótipo SpriteKit → paridade de funcionalidades → App Store.

---

## Áudio

### [Marlo] Efeitos sonoros completos
Sons via Web Audio API (sintético, sem arquivos externos — mesmo padrão do som de onda do Poseidon já implementado).
- **Tiros:** Ájax com som grave de canhão; Aquiles com rajada rápida e leve
- **Entrada de monstros:** som de alerta/fanfarra ao spawnar a onda
- **Morte de monstro:** impacto curto, variado por tipo (Ciclope, Hárpia, Minotauro)
- **Perda de vida:** som de dano crítico, urgente
- **Passagem de onda:** fanfarra de vitória curta
- **Poderes especiais dos chefes:** Minos destruindo torre (já tem som sintético), Midas recalculando armadura com som metálico
- **Game over / vitória:** trilha sintética de derrota ou triunfo

---

## Qualidade de Jogo

### [Claude] Múltiplos caminhos / escolha de mapa
Seleção de mapa antes de iniciar a partida.
Dificuldades diferentes: curto (easy), longo (hard), ramificado (expert).

### [Marlo] Modo NG+ (New Game Plus)
Após vencer, o jogo reinicia com HP/velocidade dos inimigos escalados.
Desbloqueio de conteúdo: novos bosses, novos tipos de inimigo.
