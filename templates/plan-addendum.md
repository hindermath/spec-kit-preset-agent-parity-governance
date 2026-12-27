## Agent Parity Planning Checks

- Confirm the full list of maintained agent surfaces for this project.
- Plan the atomic update set: every shared-guidance change must hit each
  maintained surface in the same commit or pull request.
- Plan synchronised updates to project templates under
  `.specify/templates/` and to `.specify/memory/constitution.md` where
  shared principles change.
- Plan documentation of any intentional deviation between surfaces (what
  deviates, why, expected lifetime).
- If model-routing guidance changes, keep it agent-neutral and plan the
  update across all maintained agent surfaces; never pin model names in
  reproducible Spec-Kit feature artifacts.
- Plan a parity check task that validates every declared surface reflects
  the same shared rules at the end of the change.

## Audit Evidence Planning

- Plan audit-ready Markdown evidence for this Spec-Kit run, including owner, reviewer, evidence path, and standard-specific applicability.
- Plan how each relevant checkpoint will be recorded as `Applicable`, `N/A`, or `Open`.
- Plan concrete evidence updates under the default evidence directory for this preset; do not leave checklist templates unfilled.
- Treat `Open` as temporary: assign an owner, follow-up, and re-evaluation trigger.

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

DE: Plane für jede Datei die Prüfung der gemeinsamen Regel und lokaler Ergänzungen. Verknüpfe den Nachweis der Planung.

EN: Plan a check of the shared rule and local extensions for each file. Link the planning evidence.
