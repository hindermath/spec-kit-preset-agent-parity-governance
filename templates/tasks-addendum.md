## Agent Parity Tasks

- Add an explicit task to update every maintained agent surface in the
  same change, based on the project's declared parity set.
- Add tasks to propagate shared rules into the relevant project
  templates under `.specify/templates/` and into
  `.specify/memory/constitution.md`.
- Add a parity-verification task using
  `agent-parity-checklist-template`.
- If model-routing guidance changes, add a task that confirms no
  provider-specific model names were written into `spec.md`, `plan.md`,
  `tasks.md`, or individual feature specs.
- Add a documentation task for any intentional deviation between
  surfaces.
- Add a final review task that confirms no maintained surface was
  silently skipped.

## Audit Evidence Tasks

- Add tasks to create or update the Markdown evidence/checklist documents for this Spec-Kit run.
- Each task must name the target evidence file, the standard or governance checkpoint, and the expected decision: `Applicable`, `N/A`, or `Open`.
- Add tasks to fill evidence rows with reviewer, date, evidence path, residual risk, and follow-up where relevant.
- Add tasks to verify that no relevant checkpoint was silently omitted.

- [ ] DE: Agent · Quelle und Version · aufgelöster Pfad · Soll/Ist · lokale Ergänzung · Maßnahme · Nachprüfung. Ist die Hilfe aktuell, die Vorlage aber veraltet, bleibt die Abweichung offen.
- [ ] EN: Agent · versioned source · resolved path · expected/actual · local override · action · recheck. Current help with a stale template still fails parity.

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
