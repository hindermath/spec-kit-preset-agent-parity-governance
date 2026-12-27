Before continuing, apply the Agent Parity Governance preset:

- add explicit tasks to update every maintained agent surface in the
  same change
- add tasks to propagate shared rules into project templates and the
  local constitution mirror
- add a parity-verification task using the agent-parity checklist

## Befehlsgleichheit nach Installation / Generated command parity

DE: Prüfe nach Installation und Aktualisierung je aktiviertem Agenten den tatsächlich aufgelösten Befehl, Rollen, Vorlagen und Hilfe gegen die freigegebene Quelle. Erfasse fehlende Einträge und veraltete Inhalte getrennt vom Bedarf zur Neugenerierung. Sichere lokale Ergänzungen, prüfe die Vorschau und vergleiche nach genehmigter Neugenerierung erneut. Fehlende Beiträge, nicht ersetzte Platzhalter oder ein ungültiger Skriptpfad im erzeugten Befehl blockieren die Freigabe. Prüfe bei mehreren Quellen die vollständige Zusammensetzung. Erzeuge betroffene Ausgaben aus dieser geprüften Fassung neu.

EN: After installation and update, compare each enabled agent’s resolved command, roles, templates and help with the approved source. Record missing and stale content separately from required regeneration. Preserve local overrides, preview changes and compare again after authorized regeneration. Missing contributions, unresolved placeholders or an invalid script path in a generated command block acceptance. For multiple sources verify the full composition. Regenerate affected outputs from that verified composition.

<!-- documentation-review:start -->
## Dokumentation bei jeder Änderung prüfen / Review documentation on every change

DE: Prüfe bei der Planung und erneut am endgültigen Diff alle betroffenen Leserwege
vom Einstieg bis zu Anleitungen, Beispielen, Vorlagen und Sprachfassungen.
Aktualisiere und prüfe betroffene Dokumente im selben Änderungssatz. Alle
gepflegten Agentenflächen müssen diese Pflicht erhalten. Belege je Änderung
genau eine Entscheidung im gemeinsamen Nachweis. Fehlende oder veraltete
Anweisungen blockieren den Abschluss.

EN: At planning and again against the final diff, trace affected reader paths
from entry points to guides, examples, templates and language partners.
Update and verify affected documents in the same change. Every maintained
agent surface must carry this obligation. Record exactly one decision per
change in the shared evidence. Missing or stale instructions block closeout.

- `schemaVersion` 1.2 · sortierte Pfade / sorted paths `changedPaths` · `changeSetSha256`
- Je / per `changeId` — `UpdateRequired` | `NoUpdateRequired` | `GeneratedUpdate` | `FollowUp`
- Nachweise / evidence — `planningReview`, `finalReview`, `affectedDocuments`,
  `reviewedDocuments`, `validationResults`, `exampleVerification`, `languageParity`
<!-- documentation-review:end -->

DE: Prüfe das vollständige Projektinventar mit dem lesenden Paketwerkzeug
`scripts/check-documentation-parity.py` und dem Pfad zu `surfaces.json`.
Belege Ergebnis und fachliche Prüfung. Fehlende Dateien, ungeklärte Unterschiede
oder fehlerhafte Ausgaben bleiben offen. Erhalte lokale Ergänzungen.

EN: Check the full project inventory using the package's read-only
`scripts/check-documentation-parity.py` with the path to `surfaces.json`.
Record the result and content review. Missing files, unexplained differences
or incorrect outputs remain open. Preserve local extensions.

DE: Plane die abschließende Prüfung aller deklarierten Dateien und erzeugten Befehle gegen ihre Vorlagen und genehmigten Ausgaben.

EN: Schedule the final check of all declared files and generated commands against their templates and approved outputs.

{CORE_TEMPLATE}

Audit-ready evidence requirement:

- Ensure this tasks wrapper requires concrete Markdown evidence/checklist updates for every applicable checkpoint.
- If a checkpoint does not apply in the current Spec-Kit run, require `N/A` with a short rationale instead of omitting it.
- If a checkpoint is undecided, require `Open` with owner, follow-up, and re-evaluation trigger.

## Nutzungshilfe / Reader help

DE: Gemeinsame Regeln auf tatsächlich gepflegten Agentenflächen inhaltlich gleich halten. Diese Command-Erklärung ändert keine Berechtigungen oder Voraussetzungen.
Die bestehenden technischen Feldnamen und Statuswerte nicht übersetzen oder
nur zum Bestehen eines Tests verändern. Einführung, Begriffe, Beispiel,
Ergebnis und Fehlerhilfe stehen im [deutschen Leserpfad](https://github.com/hindermath/spec-kit-preset-agent-parity-governance/blob/main/docs/user-guide.md).

EN: Keep shared rules semantically equivalent across actually maintained agent surfaces. This command explanation changes no authority or prerequisites.
Keep technical field names and states unchanged; never alter them just to pass.
See the [English reader path](https://github.com/hindermath/spec-kit-preset-agent-parity-governance/blob/main/docs/user-guide.EN.md)
for introduction, terms, example, result and troubleshooting.
