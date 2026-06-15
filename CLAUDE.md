# GeoDefense — Olimpo
## Briefing para Claude Code

Este arquivo é lido automaticamente pelo Claude Code ao abrir o projeto.
Ele contém tudo que você precisa saber para continuar o desenvolvimento
sem depender de contexto de conversas anteriores.

---

## O Projeto

Tower defense geométrico com tema de mitologia grega. Desenvolvido
iterativamente como exercício de aprendizado com Claude. Roda como
arquivo HTML5 standalone no Safari/Chrome — sem frameworks, sem build,
sem dependências externas.

**Plataforma atual:** HTML5 Canvas (Mac, Safari)
**Plataforma futura:** iOS nativo via Xcode/Swift (em planejamento)
**Stack:** HTML + CSS + JavaScript puro. Canvas 2D API. Nenhuma biblioteca.

---

## Convenções do Projeto

### Nomes de arquivo
- `game/tower-defense.html` → **sempre a versão atual**
- `game/versions/tower-defense_vN.html` → versões arquivadas
- Antes de sobrescrever, sempre arquivar a versão atual como `_vN`
- O N é sequencial — verificar qual o próximo antes de arquivar

### Workflow de desenvolvimento
1. Arquivar versão atual → `game/versions/tower-defense_vN.html`
2. Editar `game/tower-defense.html`
3. Usuário testa no Safari (reload simples)
4. Atualizar `CHANGELOG.md` com as alterações

### Código
- Tudo em arquivo único (HTML + CSS + JS inline)
- Sem minificação — código legível com comentários em seções
- Seções marcadas com `// ─── NOME ───` para navegação
- Variáveis de estado globais no topo do `<script>`
- Constantes de balanceamento claramente separadas e comentadas

---

## Universo Mitológico

A identidade do jogo é grega. Cada elemento tem nome mitológico.
**Regra:** heróis = torres | monstros = inimigos | deuses = poderes especiais

### Torres (Heróis) — implementadas
| ID | Nome | Epíteto | Descrição |
|---|---|---|---|
| `cannon` | **Ájax** | o Colosso | Dano alto (~40), cadência lenta, alcance amplo (110px) |
| `gun` | **Aquiles** | o Veloz | Dano baixo (~12), cadência rápida, alcance médio (80px) |
| `hunter` | **Atalante** | a Caçadora | Dano baixo (~7), congela inimigos por 0.75s, mira no primeiro NÃO congelado |

### Inimigos (Monstros) — implementados
| Tipo | Nome | Forma | Cor | Característica |
|---|---|---|---|---|
| `basic` | **Ciclope** | Círculo | Vermelho | Equilibrado, perigoso em bando |
| `basic2` | **Cíclope Ancestral** | Círculo | Vermelho escuro | Regenera 0.3 HP/frame fora do slow; ondas 3, 7 e 11 |
| `fast` | **Hárpia** | Triângulo | Amarelo | Veloz, fraca |
| `fast2` | **Hárpia Sombria** | Triângulo | Âmbar escuro | Esquiva projéteis (35–45%) fora do slow; ondas 6, 10 e 11 |
| `heavy` | **Minotauro** | Pentágono | Marrom | Lento, muito resistente; ondas 9 e 11 |
| `trojan` | **Cavalo de Troia** | Pentágono | Marrom claro | Armadura 28, imune a slow. Pára no meio do percurso e libera 16 Dórios + 1 Ciclope com intervalos irregulares. Ondas 4 e 10 |
| `dorian` | **Dório** | Quadrado | Âmbar | Soldado liberado pelo Cavalo. HP 25, vel 1.32 |
| `midas` | **Midas** | Hexágono | Dinâmico (ouro) | Boss final (onda 12): armadura = floor(ouro×15%), invulnerável durante recálculo |
| `miniboss` | **Minos** | Diamante+coroa | Roxo claro | Mini-chefe (onda 8): destrói torres por proximidade (5%+1%/dano) |

### Sacrifícios (Deuses) — sistema em construção
| Deus | Poder | Descrição |
|---|---|---|
| **Glaukopis** | Visão de alcance | Anel pontilhado ao posicionar torre (azul = ouro suficiente, vermelho = sem ouro) |
| **Poseidon** | Tsunami | Botão no painel inferior. Disponível na onda 3. Cooldown 40s; custo em ouro decresce com o cooldown (0 ouro quando pronto). Grátis no Zeus mode |
| **Zeus** | Modo dev | Aba no painel lateral: torres e Poseidon gratuitos, sem perda de vidas, pula para qualquer onda |
| **Hermes** | Celeridade | (planejado) Acelera cadência de todas as torres temporariamente |
| **Hefesto** | Forja | (planejado) Upgrade temporário de dano |

---

## Mecânicas Implementadas

### Dano
- Dano é **randômico ±20%** do valor base (`dmgSpread: 0.2`)
- Função `rollDmg(def)` aplica o fator aleatório
- Números flutuantes mostram dano real acima do inimigo
- Cor: vermelho (alto) / amarelo (médio) / verde (baixo) / cinza▼ (bloqueado)

### Armadura
- Cada ponto reduz 1 de dano (mínimo 1 de dano sempre)
- Visual: anel tracejado azul ao redor do inimigo + badge `🛡N`
- Midas: armadura dinâmica calculada no momento do spawn

### Minos — mecânica de destruição por proximidade
- Quando entra em 80px de uma torre, calcula chance de destruí-la: `5% + 1% × dano_acumulado_daquela_torre`
- Cálculo feito uma vez por torre (Set `minosCheckedTowers` evita recálculo)
- Dano por torre rastreado em `minosDmgByTower: Map<tower, totalDmg>`
- Visual: aura vermelha pulsante | som sintético de colapso ao destruir

### Glaukopis
- Anel pontilhado animado ao posicionar torre
- Azul = tem ouro | Vermelho = sem ouro
- Será transformado em poder comprável no futuro

### Poseidon Tsunami
- Ativado pelo botão no painel inferior (tecla [T] também funciona)
- Viaja do FIM para o INÍCIO do labirinto (~12s / 720 frames)
- Tiles do caminho ganham gradiente azul (espuma clara na frente, escuro atrás)
- Empurra inimigos para trás em 3 faixas (TSUNAMI_PUSH_PER_TILE = 50 dist/tile)
- Cooldown: 2400 frames (~40s). Custo em ouro proporcional ao cooldown restante
- Disponível somente a partir da onda 3

### Sistema de Ondas
- **12 ondas** com dificuldade crescente
- Pool de inimigos por onda embaralhado (Fisher-Yates) — monstros mistos aparecem em ordem aleatória
- Onda 4: Ciclopes + Cavalo de Troia (primeiro Trojan)
- Onda 8: Ciclopes + Minos como mini-chefe ao final
- Onda 10: Hárpias + segundo Cavalo de Troia
- Onda 12: Midas sozinho (boss final)
- Entre ondas: painel lateral (aba Onda) mostra onda atual + invasores + preview da próxima

### Sistema de Estatísticas
- `stats` rastreia ao longo da partida: abates/dano por herói, ouro ganho/gasto, vidas perdidas, Poseidon usado, Cavalos abertos
- Visível na aba "Estatísticas" do painel lateral
- Exibido na tela de fim (vitória e derrota)

---

## Balanceamento Atual

### Torres
| Torre | Custo | Dano base | Spread | Alcance | Cadência (frames) | Efeito |
|---|---|---|---|---|---|---|
| Ájax | 80 | 40 | ±20% | 110px | 90 | — |
| Aquiles | 50 | 12 | ±20% | 80px | 22 | — |
| Atalante | 65 | 7 | ±20% | 100px | 30 | Slow 65f @ 25% vel |

### Ondas
| Onda | Composição | HP principal | Vel | Arm | Intervalo |
|---|---|---|---|---|---|
| 1 | 8× Ciclope | 60 | 0.8 | 0 | 80f |
| 2 | 10× Ciclope | 85 | 1.0 | 0 | 75f |
| 3 | 10× Ciclope + 2× Cíclope Ancestral | 100/140 | 0.8 | 2 | 72f |
| 4 | 6× Ciclope + 1× Cavalo de Troia | 80/280 | 0.9/0.48 | 0/5+28 | 75f |
| 5 | 10× Hárpia | 120 | 1.4 | 0 | 60f |
| 6 | 6× Hárpia + 6× Hárpia Sombria | 130/145 | 1.4/1.3 | 0/1 | 58f |
| 7 | 8× Ciclope + 5× Cíclope Ancestral | 200/220 | 0.85 | 3 | 68f |
| 8 | 10× Ciclope + **Minos** (mini-chefe) | 180/1000 | 0.88/0.58 | 2/4 | 68f |
| 9 | 10× Minotauro | 400 | 0.9 | 6 | 90f |
| 10 | 10× Hárpia Sombria + 2× Cavalo de Troia | 220/300 | 1.3/0.48 | 1/5+28 | 55f |
| 11 | 5× Minotauro + 4× Cíclope Ancestral + 5× Hárpia Sombria | 500/280/260 | 0.85/0.85/1.4 | 7/4/2 | 80f |
| 12 | 1× **Midas** (boss) | 4200 | 0.42 | dyn (ouro×15%) | — |

---

## Próxima Sessão — Avaliação de Tecnologia

**Objetivo:** decidir se migra do HTML/Canvas para outra stack.

**Contexto da decisão:**
- Arquivo atual é um monólito de ~1400 linhas — principal causa de ineficiência de tokens
- Canvas 2D tem teto gráfico baixo (sem sprites, sem shaders, sem iluminação)
- iOS está no roadmap de longo prazo

**Prioridades (nesta ordem):**
1. **Eficiência de tokens** — estrutura de arquivos que permita editar módulos isolados
2. **Gráficos** — sprites, partículas, efeitos visuais melhores
3. **Portabilidade** — web agora, iOS no futuro

**Candidatos a avaliar:**
- **Godot** — favorito atual. GDScript simples, renderer 2D excelente, exporta para iOS/web, estrutura em scenes/nodes resolve o monólito
- **Phaser.js** — transição suave (ainda JS/browser), sprites e física reais, sem instalação
- **Outros** — manter aberto para explorar durante a sessão

**O que fazer na sessão:**
1. Listar todas as opções viáveis com prós/contras objetivos
2. Estimar esforço de migração para cada uma
3. Decidir e (se houver tempo) planejar a migração

**Decisão ainda não tomada** — Marlo tende ao Godot mas quer explorar antes de decidir.

---

## Próximas Evoluções (Backlog Informal)

- [ ] **Estética:** fundo preto sem pontinhos verdes no mapa — testar se fica mais limpo visualmente [Marlo]
- [ ] **Labirinto:** percurso um pouco mais longo (mais curvas/voltas) sem exagerar [Marlo]
- [ ] **Trojan destruído antes de abrir:** se o Cavalo morrer antes de atingir 50% do percurso, Dórios e Cíclope saem correndo mesmo assim a partir do ponto de morte [Marlo]
- [ ] Sistema de poderes comprável (Zeus, Hermes, Hefesto, Poseidon via UI)
- [ ] Lista de heróis para referência no painel (glossário mitológico)
- [ ] Novas torres: torre de gelo/lentidão, laser, bomba de área
- [ ] Upgrade de torres (nível 2/3 com custo)
- [ ] Múltiplos mapas / caminhos ramificados
- [ ] Modo acelerado (2×)
- [ ] Inimigos com habilidades especiais (cura, escudo)
- [ ] Migração iOS — Xcode/Swift com SpriteKit ou SwiftUI

---

## Arquivos do Projeto

```
GeoDefense/
├── CLAUDE.md               ← este arquivo
├── CHANGELOG.md            ← histórico detalhado de versões
└── game/
    ├── tower-defense.html  ← versão atual (sempre)
    └── versions/
        ├── tower-defense_v1.html … tower-defense_v11.html
        ├── tower-defense_v12.html
        ├── tower-defense_v12.1.html
        ├── tower-defense_v12.2.html
        ├── tower-defense_v12.3.html
        └── (próxima: tower-defense_v12.4.html ao iniciar v12.5+)
```

---

## Contexto de Desenvolvimento

Projeto iniciado em junho de 2026. Desenvolvido iterativamente em
sessões de chat com Claude (claude.ai) e continuado via Claude Code.
O CHANGELOG.md tem o histórico completo de cada versão com as decisões
de design e razões das mudanças — leia-o antes de propor alterações
de balanceamento.

---

## Acompanhamento de Investimento

Rastreamento de horas e tokens gastos no projeto, por versão/sessão.
Tokens aproximados — Claude Code não expõe o total exato por sessão.

| Versão | Data | Tokens aprox. | Notas |
|--------|------|--------------|-------|
| v1–v7  | Jun 2026 | — | Sessões via claude.ai (sem rastreamento) |
| v8     | 2026-06-12 | ~180k | Wave swap Minos/Midas, mecânicas novas, dev panel |
| v9     | 2026-06-12 | ~120k | Visuais, recoil, Midas 10s, Minos 20%, Poseidon drag |
| v10    | 2026-06-13 | —     | Atalante (hunter/slow), sem barras de recarga |
| v11    | 2026-06-13 | —     | Slow rework Atalante, Hárpia Sombria, Cíclope Ancestral, ondas mistas |
| v12–v12.4 | 2026-06-14 | ~111k | Stats, Trojan/Dórios, 12 ondas, Poseidon visual+UI, UI torres, Zeus aba, layout |
| **Total** | | **~411k+** | |

> **Instrução:** ao final de cada sessão de desenvolvimento, atualizar esta tabela
> com a versão entregue, data, tokens aproximados (via `/context`) e uma nota curta.
