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
| `fast` | **Hárpia** | Triângulo | Amarelo | Veloz, fraca |
| `heavy` | **Minotauro** | Pentágono | Roxo | Lento, muito resistente |
| `midas` | **Midas** | Hexágono | Dinâmico (ouro) | Boss final (onda 10): armadura = floor(ouro×15%), invulnerável durante recálculo |
| `miniboss` | **Minos** | Diamante+coroa | Roxo claro | Mini-chefe (onda 5): destrói torres por proximidade (5%+1%/dano) |

### Sacrifícios (Deuses) — sistema em construção
| Deus | Poder | Descrição |
|---|---|---|
| **Glaukopis** | Visão de alcance | Já implementado (anel pontilhado de Atena) |
| **Poseidon** | Tsunami | Botão "Sacrifício a Poseidon" implementado; custo em ouro pendente |
| **Zeus** | Raio | Atinge todos os inimigos na tela |
| **Hermes** | Celeridade | Acelera cadência de todas as torres temporariamente |
| **Hefesto** | Forja | Upgrade temporário de dano |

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
- Ativado com tecla [T] (modo de teste)
- Viaja do FIM para o INÍCIO do labirinto (~12s)
- Empurra cada inimigo para trás uma vez por tsunami
- A ser conectado a botão/sistema de poderes futuramente

### Sistema de Ondas
- 10 ondas com dificuldade crescente
- Spawn com intervalo fixo por onda (sem rush de início)
- Onda 5: Ciclopes + Minos como mini-chefe ao final
- Onda 10: Midas sozinho (boss final)
- Entre ondas: painel lateral mostra stats e preview da próxima

---

## Balanceamento Atual

### Torres
| Torre | Custo | Dano base | Spread | Alcance | Cadência (frames) | Efeito |
|---|---|---|---|---|---|---|
| Ájax | 80 | 40 | ±20% | 110px | 90 | — |
| Aquiles | 50 | 12 | ±20% | 80px | 22 | — |
| Atalante | 65 | 7 | ±20% | 100px | 30 | Slow 45f (0.75s) |

### Ondas
| Onda | Tipo | Qtd | HP | Vel | Armadura | Intervalo |
|---|---|---|---|---|---|---|
| 1 | Ciclope | 8 | 60 | 1.0 | 0 | 80f |
| 2 | Ciclope | 10 | 80 | 1.1 | 0 | 75f |
| 3 | Ciclope | 12 | 100 | 1.0 | 2 | 72f |
| 4 | Hárpia | 10 | 120 | 1.4 | 0 | 60f |
| 5 | Ciclope+Minos | 14+1 | 180/1000 | 0.88/0.58 | 2/4 | 68f |
| 6 | Hárpia | 12 | 200 | 1.3 | 1 | 58f |
| 7 | Ciclope | 15 | 240 | 1.0 | 4 | 65f |
| 8 | Minotauro | 10 | 400 | 0.9 | 6 | 90f |
| 9 | Hárpia | 18 | 260 | 1.4 | 2 | 50f |
| 10 | Midas | 1 | 3600 | 0.45 | dyn (ouro×15%) | — |

---

## Próximas Evoluções (Backlog Informal)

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
        ├── tower-defense_v1.html
        ├── tower-defense_v2.html
        └── tower-defense_v3.html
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
| **Total** | | **~300k+** | Versões v8-v9 rastreadas via Claude Code |

> **Instrução:** ao final de cada sessão de desenvolvimento, atualizar esta tabela
> com a versão entregue, data, tokens aproximados (via `/context`) e uma nota curta.
