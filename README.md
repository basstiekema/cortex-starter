# Cortex Starter

> Een persoonlijk AI-besturingssysteem op [Claude Code](https://docs.claude.com/en/docs/claude-code/overview). Clone het, maak het van jezelf, en laat je AI-assistent meewerken in plaats van losse antwoorden geven.

Dit is de starter-versie van **Cortex**: het systeem waarmee ik mijn data/AI-freelancewerk
draai. Geen guru-tips, maar een echt werkend skelet dat je vandaag kunt clonen en aanpassen.
Alle inhoud hier is fictief (een verzonnen freelancer, "Sam de Vries") zodat je precies ziet
hoe het in elkaar zit en het meteen door je eigen situatie kunt vervangen.

Deze repo hoort bij de NL-serie **"Bouw je eigen Cortex"**. Elke aflevering bouwt een module
erbij; deze starter is de kern waar je mee begint.

## Wat is dit?

De meeste mensen gebruiken een AI-assistent als een slimme zoekmachine: elke vraag begint bij
nul. Cortex draait dat om. Je legt je context, taken, beslissingen en terugkerende workflows
vast in markdown, en Claude Code leest die elke sessie. De assistent kent je werk, je klanten en
je manier van werken - en wordt slimmer naarmate je systeem groeit.

Het idee leunt op het patroon "een assistent die je context kent begint met één markdown-bestand".
Vanuit dat ene bestand groeit het uit naar context-lagen, herbruikbare skills, een beslislog en
(in latere afleveringen) een queryable knowledge graph en autonome routines.

## Voor wie?

- Freelancers en makers die Claude Code al gebruiken maar het gevoel hebben dat ze elke sessie
  opnieuw beginnen.
- Iedereen die nieuwsgierig is hoe je een AI-assistent van een chatvenster naar een echt
  systeem tilt.
- Je hoeft geen developer te zijn. Markdown lezen en aanpassen is genoeg om te starten.

## Quickstart

1. **Clone** deze repo en open de map in [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
2. **Lees `CLAUDE.md`** - dat is het instructiebestand dat Claude Code automatisch laadt. Het
   legt de twee-lagen-opzet uit en verwijst naar `context/`.
3. **Maak het van jezelf:** vervang de inhoud van `context/me.md`, `context/work.md`,
   `context/current-priorities.md` en `context/goals.md` door jouw eigen situatie. Pas
   `CLAUDE.md` aan op je eigen projecten.
4. **Stel een vraag** aan Claude Code, bijvoorbeeld _"Wat staat er op mijn lijstje?"_ - het leest
   `tasks.md` en geeft een overzicht.
5. **Bouw je eerste skill:** kijk in `.claude/skills/notes/` hoe een skill eruitziet en maak er
   een voor een taak die jij vaak herhaalt.

Lees daarna [`GIDS.md`](GIDS.md) voor een rondleiding door elke module, en [`ROADMAP.md`](ROADMAP.md)
voor wat er in de serie nog bijkomt.

## Wat zit erin (de kern)

| Onderdeel | Wat het doet |
|---|---|
| `CLAUDE.md` | Het instructiebestand dat Claude Code elke sessie laadt (project-laag). |
| `user-CLAUDE.md.example` | Voorbeeld van de user-laag (hoort normaal in `~/.claude/CLAUDE.md`). |
| `context/` | Wie je bent, wat je doet, je prioriteiten en doelen - de context die je output transformeert. |
| `.claude/skills/` | Herbruikbare skills + slash commands. Terugkerende taak wordt een knop. |
| `tasks.md` | Takenbeheer met een simpel prioriteitsformat en het `[ai]`-patroon. |
| `decisions/log.md` | Append-only beslislog: waarom je iets koos, niet alleen wat. |

## Wat komt er nog (de serie)

Wiki-layer (queryable knowledge graph), routines (een ochtendbriefing die zichzelf schrijft),
MCP-integraties (agenda en tools koppelen), skill-distillation (de AI stelt zelf skills voor) en
guardrails voor autonomie. Zie [`ROADMAP.md`](ROADMAP.md).

## Meedoen / op de hoogte blijven

De serie "Bouw je eigen Cortex" verschijnt op LinkedIn en op
[stiekema.dev](https://stiekema.dev). Wil je de afleveringen + updates van deze repo volgen?
Schrijf je in via `stiekema.dev/cortex`.

## Licentie

MIT - gebruik het, fork het, maak het van jezelf.
