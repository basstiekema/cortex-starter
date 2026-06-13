# Roadmap: hoe deze starter doorgroeit

Deze repo is de **kern**. De serie "Bouw je eigen Cortex" voegt per aflevering een module toe als
een echte commit, zodat je de groei stap voor stap kunt volgen en clonen. Hieronder wat er
aankomt - inclusief waarom elke laag het systeem sterker maakt.

De starter (afleveringen 1-4) staat al in deze repo: zie [`GIDS.md`](GIDS.md).

## Wat er nog bijkomt

| # | Module | Kernidee | Komt als |
|---|---|---|---|
| 5 | **Wiki-layer** | Van "zoek in bestanden" naar een queryable knowledge graph. Entiteiten en concepten met frontmatter en onderlinge links, plus een lint-script dat de wiki gezond houdt. Het meest onderscheidende stuk. | `wiki/` + schema + `wiki_lint.py` (template met dummy-config) |
| 6 | **Routines / cron** | Een ochtendbriefing die zichzelf schrijft: een geplande Claude-routine die je context leest en een samenvatting pusht. De eerste stap richting een systeem dat werk doet terwijl jij er niet bent. | `routines/` template, cron/secrets eruit |
| 7 | **MCP-integraties** | Je agenda en externe tools aan de assistent koppelen via het Model Context Protocol. Voorbeeld: Google Calendar. | generieke setup-instructie, zonder eigen keys |
| 8 | **Skill-distillation** | Een loop die je recente werk leest en zelf nieuwe skills voorstelt uit terugkerende patronen. De assistent helpt zijn eigen systeem uitbreiden. | patroon-uitleg + voorbeeld-suggestie |
| 9 | **Guardrails voor autonomie** | Hoe je een agent zelfstandig laat werken zonder ongelukken: branch + pull request only, een pad-whitelist, geen secrets, een tijdslimiet. Dit maakt het `[ai]`-patroon uit aflevering 4 echt veilig. | guardrail-structuur (pre-flight checks, whitelist/blacklist) |
| 10 | **Het geheel** | Overzicht van het werkende systeem en waar het naartoe gaat: de autonomie-roadmap, van "assistent die helpt" naar "agent die werk oppakt". | overzichtsdocument |

## De grote lijn

Elke laag bouwt op de vorige:

1. **Context** (1-2) maakt de assistent relevant.
2. **Skills + taken** (3-4) maken terugkerend werk herbruikbaar.
3. **Wiki** (5) maakt je kennis bevraagbaar in plaats van doorzoekbaar.
4. **Routines + MCP** (6-7) laten het systeem zelfstandig draaien en naar buiten reiken.
5. **Distillation + guardrails** (8-9) laten het systeem zichzelf uitbreiden en veilig autonoom werken.

Het doel is niet "een slimmere chatbot", maar een persoonlijk besturingssysteem dat met je
meegroeit - en op termijn werk uit handen neemt.

## Op de hoogte blijven

Nieuwe afleveringen + repo-updates volgen via [stiekema.dev/cortex](https://stiekema.dev/cortex)
en op LinkedIn.
