# Hydra Mesh prompts

Herbruikbare opdrachten voor coding agents. Open Codex in de repository die je wilt laten testen en plak de startprompt hieronder.

**[Library-review](library-review/README.md)** — test de library als gebruiker, onderzoek fouten en prestaties, beoordeel de architectuur en lever geverifieerde verbeteringen op.

[Alle testmethodes](library-review/README.md#testmethodes) · [Load, spike, stress en soak testing](library-review/README.md#belastingproeven)

## Startprompt

```text
Voer de volledige library-review uit op de huidige repository volgens https://github.com/hydra-mesh/prompts/blob/main/library-review/README.md. Verdeel het werk waar mogelijk over subagents. Onderzoek eerdere bugfixes en kies per risico de passende tests uit de opdracht. Test ook foutafhandeling, timing, herstel, belasting en relevant browsergedrag. Herstel fouten, werk de documentatie bij en commit en push rechtstreeks naar main zonder pull request. Deel de commit, testresultaten en bijbehorende GitHub Actions-run.
```
