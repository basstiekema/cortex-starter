# Gids: rondleiding door de kern

Deze gids loopt door de vier modules die in deze starter zitten. Per module: **wat het is**,
**waarom het werkt** en **hoe je het van jezelf maakt**. Het is de leeslaag onder de eerste
afleveringen van de serie "Bouw je eigen Cortex". Wat er nog bijkomt staat in [`ROADMAP.md`](ROADMAP.md).

De rode draad: een AI-assistent wordt pas krachtig als hij je context kent en je manier van werken
volgt. Dat begint bij één markdown-bestand en groeit van daaruit.

---

## 1. CLAUDE.md - het fundament

**Wat het is.** `CLAUDE.md` is het bestand dat Claude Code automatisch laadt zodra je een sessie
in deze map opent. Het is je systeemprompt, maar dan in versiebeheer en door jou geschreven.
Cortex gebruikt twee lagen:

- **User-laag** (`~/.claude/CLAUDE.md`) - geldt in al je projecten. Wie je bent, taal, toon,
  machine-eigenaardigheden. Het voorbeeld staat in `user-CLAUDE.md.example`.
- **Project-laag** (`CLAUDE.md` in deze repo) - geldt alleen hier. Projectcontext en -regels.

**Waarom het werkt.** Zonder dit begint elke sessie bij nul en herhaal je jezelf eindeloos. Met
deze laag weet de assistent meteen wie je bent en hoe je wilt werken - elke sessie, zonder dat je
het opnieuw uitlegt. Twee lagen voorkomt dat je globale dingen in elk project overtypt.

**Hoe je het aanpast.** Kopieer `user-CLAUDE.md.example` naar `~/.claude/CLAUDE.md` en vul je
eigen gegevens in. Pas daarna `CLAUDE.md` in deze repo aan op jouw projecten. Houd beide kort:
diepe details horen in `context/` en in de skills, niet hier.

---

## 2. De context-laag - waarom gestructureerde context je output transformeert

**Wat het is.** De map `context/` bevat vier bestanden: `me.md` (wie je bent), `work.md` (je werk
en klanten), `current-priorities.md` (waar je nu op focust) en `goals.md` (je doelen). `CLAUDE.md`
verwijst ernaar zodat de assistent ze leest wanneer ze relevant zijn.

**Waarom het werkt.** Het verschil tussen een generiek antwoord en een bruikbaar antwoord is
context. Als de assistent weet dat je prioriteit deze week de NorthWind-demo is, kleurt dat elk
advies. `current-priorities.md` is het bestand met het hoogste signaal - houd het actueel.

**Hoe je het aanpast.** Vervang de inhoud over Sam de Vries door je eigen situatie. Wees concreet
maar kort. Werk `current-priorities.md` bij zodra je focus verschuift; dat is geen administratie,
het is wat de assistent scherp houdt.

---

## 3. Je eerste skill + slash command

**Wat het is.** Een skill is een herbruikbare workflow in `.claude/skills/<naam>/SKILL.md` met
frontmatter (`name` + `description`). Deze starter heeft er twee: `notes` (een snelle notitie
vastleggen, `/note`) en `task-management`. De `description` bepaalt wanneer Claude Code de skill
oppakt.

**Waarom het werkt.** Een terugkerende taak die je nu elke keer uitlegt, wordt een knop. De skill
beschrijft één keer hoe iets moet, en daarna gebeurt het elke keer hetzelfde. Het verschuift werk
van "ik leg het steeds opnieuw uit" naar "het zit in het systeem".

**Hoe je het aanpast.** Kijk in `.claude/skills/notes/SKILL.md` hoe een skill eruitziet. Maak een
nieuwe map voor een taak die jij vaak herhaalt, schrijf een heldere `description` (daarop triggert
de skill), en beschrijf de stappen. Begin klein - één skill die je echt gebruikt is meer waard dan
tien die je verzint.

---

## 4. Takenbeheer + het `[ai]`-patroon

**Wat het is.** `tasks.md` is een platte takenlijst met een vast format (`- [ ] [priority] ...`).
De `task-management`-skill leest, voegt toe, prioriteert en sluit taken af. Eén taak in de starter
draagt een `[ai]`-tag.

**Waarom het werkt.** Een vast format betekent dat de assistent je lijst betrouwbaar kan lezen en
bijwerken, en dat taken niet wegvallen tussen projectlijsten. Het `[ai]`-patroon is de brug naar
later: een taak die je markeert als `[ai]` kan een autonome agent straks zelf oppakken - op een
branch, met een pull request die jij reviewt.

**Hoe je het aanpast.** Vervang de voorbeeldtaken door je eigen werk. Gebruik `[ai]` voorlopig
alleen mentaal als "dit zou een agent later kunnen doen"; de echte autonomie-loop met guardrails
komt verderop in de serie (zie [`ROADMAP.md`](ROADMAP.md)).

---

## Hoe het verder groeit

Dit zijn de vier kern-modules. Daarna komen de onderscheidende lagen: een queryable knowledge
graph, routines die zichzelf draaien, externe tools via MCP, een loop die zelf skills voorstelt,
en guardrails voor autonomie. Elke aflevering van de serie voegt er een toe als een echte commit
in deze repo, zodat je de groei stap voor stap kunt volgen. Verder lezen: [`ROADMAP.md`](ROADMAP.md).
