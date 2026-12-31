# Resuming a manuscript

Keep a private copy of [project-en.json](../assets/project-en.json) outside the public repository. Agree on a version label. Use text fields for descriptions and arrays for records. Give each record a version and a stable passage ID. The example below is fictional.

| Field | What to keep |
|---|---|
| brief, style_sheet, voice_exceptions | Author's aim, protected features, task, available material, language and stylistic decisions |
| first_read | First impression, question or suspicion at that moment. Append later readings separately |
| scenes | Permanent ID, current position, boundaries, viewpoint and change |
| events, disclosures | Time range, place, participants, source, status, narrative order |
| characters, character_knowledge, reader_access | Desires, beliefs, sources, when each detail becomes accessible |
| connections, factual_checks | Setup, payoff, dependency, outstanding verification |
| issues, edits, decisions | [Issue record](method-en.md), potential loss, author's response and retest |
| coverage | Version, scene, pass, status, evidence and limits |
| clues, theories, alibis, red_herrings, resolution | Trace each entry to scenes using [D00–D11](detective-en.md) |

Example entry for character_knowledge

```json
{"version":"v2","location":"SC002.P001","actor":"Lida","claim":"The key has a notch","source":"unknown","epistemic_state":"not_established","note":"Ask the author"}
```

Update session at the end of each sitting. On return, use the latest manuscript and checkpoint. Request them if missing. Check the version and revisit later passages that rely on a changed scene. Keep first impressions tied to the original draft.
