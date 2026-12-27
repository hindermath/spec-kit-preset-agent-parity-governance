## Agent Parity Applicability

- Identify whether this feature changes shared agent guidance, project
  templates, or `.specify/memory/constitution.md`.
- List the maintained agent surfaces that must be updated together
  according to the project's declared parity set.
- Record whether project templates under `.specify/templates/` are also
  affected.
- Record whether any intentional deviation between surfaces is required
  and why.
- If the feature changes Spec-Kit model-routing guidance, record it as an
  agent-guidance change. Do not write provider-specific model names into
  feature requirements.
- Record any justified `N/A` decisions with rationale. Silent omission
  is not allowed.

## Audit Evidence Applicability

- Record whether this Spec-Kit run requires an evidence document or checklist update.
- Use `Applicable`, `N/A`, or `Open` for each relevant standard or governance checkpoint.
- Document every `N/A` decision with a short rationale and re-evaluation trigger.
- Link the planned evidence path from the feature spec; silent omission is not allowed.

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

DE: Benenne die gepflegten Dateien, ihre Quellen und die betroffenen Leserwege.

EN: Identify maintained files, their sources and affected reader paths.
