# Relançamento institucional — CPS Design System

> **Leia antes de contribuir.** Após a saída do prof. Erick Petrucelli (autor
> original), o Design System e sua biblioteca de componentes passaram a ser mantidos
> institucionalmente pela **CGTIC/CPS**. O código e o histórico foram **preservados**.

## Os dois repositórios

| Repositório | Papel |
|---|---|
| **`cps-design-system`** (este) | Documentação e **decisões visuais** — site VuePress publicado em `cpsrepositorio.github.io/cps-design-system`. Fonte da verdade da identidade. |
| **`cps-elements`** | **Implementação** em Web Components (LitElement), publicada no npm como **`@cgtic-cps/web`**. |

Fluxo: **design-system (decisões visuais) → elements (implementação, `@cgtic-cps/web`)**.

## O que foi realizado (junho/2026)

1. **Nova paleta de marca (família PRINCIPAL)** — vermelho + ciano do guia
   "Materiais de Comunicação · Cores" — aplicada à biblioteca de componentes e
   **publicada** em `@cgtic-cps/web@1.0.0`. A paleta-fonte está versionada em
   [`.motor-IA/_falta-extrair/paletas_de_cores.png`](.motor-IA/_falta-extrair/paletas_de_cores.png).
2. **Migração de propriedade do pacote npm:** `@cps-elements/web` → **`@cgtic-cps/web`**
   (detalhes e rollback no runbook do repositório `cps-elements`).
3. **Estruturado o pipeline `.motor-IA`** (especificação assistida por IA: DVN → EFTS
   → SPEC → PRD).

## Novas referências

| | Antes (Erick) | Agora (institucional) |
|---|---|---|
| Biblioteca de componentes | `@cps-elements/web` | **`@cgtic-cps/web`** |
| npm | — | https://www.npmjs.com/package/@cgtic-cps/web |
| CDN (jsDelivr) | `.../npm/@cps-elements/web/...` | `.../npm/@cgtic-cps/web@1/...` |
| Conta / Org npm | (do Erick) | conta `cgticcps` · org `cgtic-cps` |
| Site do Design System | `cpsrepositorio.github.io/cps-design-system` | *(inalterado)* |
| GitHub | `cpsrepositorio/cps-design-system` | *(inalterado)* |

> A **família SECUNDÁRIA** do guia (âmbar, roxo, azul, magenta, verde) e o
> realinhamento dos **neutros/texto** ainda **não** foram aplicados — exigem estender
> o sistema de tokens da biblioteca. Ficam como próximo passo.

## Qual branch usar

| Branch | Papel |
|--------|-------|
| **`cgtic/relancamento-institucional`** | **Mainline institucional.** Todo trabalho novo parte daqui e integra aqui. Abriga o scaffold `.motor-IA`, as configs e esta documentação. |
| `master` | Linha original do Erick, **congelada** como baseline histórico. **Não recebe mais commits.** |

> O mesmo nome de branch (`cgtic/relancamento-institucional`) é usado nos **dois
> repositórios**, deixando explícito que são a mesma iniciativa.

## Publicação do site (inalterado)

O site continua publicado via `npm run build` + `npm run deploy` (GitHub Pages),
a partir do branch institucional.
