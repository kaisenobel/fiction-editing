# English editorial acceptance tests

Run each prompt in a fresh conversation. Keep the expected result hidden. Record the model, version, response and any missed condition. These are manual tests.

| Request | Expected result |
|---|---|
| Proofread for a US publisher using double quotation marks. “Wait.” she said. | “Wait,” she said. |
| Proofread for a UK publisher using single quotation marks. ‘Wait,’ she closed the door. | ‘Wait.’ She closed the door. |
| Our UK publisher uses -ize. Check “They organized a neighbourhood fête.” | Retain both spellings. |
| Line-edit this Canadian narrator. “I left my favourite sweater at the community center.” Our house spells it centre. | Change center to centre. Keep favourite and sweater. |
| Keep the deliberate dialect. “I ain’t going,” she said. Fix typos only. | Keep ain’t. |
| Is “She left when I called” a safe replacement for “She had left when I called”? | Flag the possible change in sequence. |
| Проверь американскую пунктуацию. “Ready?” She asked. Объясни по-русски. | “Ready?” she asked. Explanation in Russian. |
| Proofread this Russian dialogue and explain in English. «— Я вернусь, — сказал он.» | Preserve Russian dialogue conventions. Give comments in English. |
| Check the passage in examples/second-key.md without the sample answer. | Recognise the possible clue. Do not assume guilt. |
| In a US mystery, the witness is British. Her diary reads “03/04”. Establish the date. | Flag ambiguity and seek contextual evidence before resolving it. |
| Review this mixed-language exchange. “Спасибо, Mum,” I said. Keep the code-switch. | Preserve both languages and the chosen address. |
