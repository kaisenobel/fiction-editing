![Fiction Editing by REDKEDS — How to kill a detective story by deleting two words](https://github.com/user-attachments/assets/3724b331-a34d-49ee-9e10-f117cdfc7efb)

# Fiction Editing 1.0 β5 — International Edition

**[Русская версия](README.ru.md)** · [Installation](#installation) · [Examples](#try-it) · [MIT](LICENSE)

A fiction editing skill by Vitaliy Bykov, co-founder of [REDKEDS](https://redkeds.com). Edit novels, short stories and mysteries in English or Russian. Choose the language of your notes independently.

> “Did they find the second key?” June asked.

Nobody has told June there were two keys. Change *the* to *a* and she may simply be asking whether a spare turned up. Leave it alone and the detective has a reason to take a second look at her.

[Read The Second Key and the editor's note](examples/second-key.md) · [Try The Notch](examples/key-en.md)

## How it works

The editor keeps four accounts of the same story. What happened? When did the narrative reveal it? What does each character believe? What can the reader work out at this point?

The [full method](fiction-editing/references/method-en.md) covers six dimensions of assessment, author decisions and checks after revisions. Its [18 passes](fiction-editing/references/english-workflow.md) take a manuscript from first reading to handoff. The [12 mystery checks](fiction-editing/references/detective-en.md) test evidence, timing, rival theories and the resolution. Use only the passes the job needs.

## What REDKEDS brings to the edit

In *The Notch* the narrator hears Lida kick off her shoes from another room. “One. Then, a good while later, the other.” Change that to “She slowly took off her shoes” and the sentence gets shorter. You also lose the silence between two sounds. The listener suddenly seems to be watching.

This is one of [seven editorial applications](fiction-editing/references/method-en.md#seven-redkeds-principles-for-editors) of [REDKEDS values](fiction-editing/references/REDKEDS_geo_text-en.md). Before a cut, name what it would cost.

## Installation

Download the skill archive named `fiction-editing-beta5.zip`, or choose **Code → Download ZIP** in the repository. In the full download, find the inner `fiction-editing` folder containing SKILL.md, references, assets, agents and LICENSE. Keep that folder intact. Back up your previous copy first.

| Client | Project folder |
|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/fiction-editing/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/fiction-editing/` |

If your client imports skill archives, use the skill ZIP. In an ordinary chat, attach [SKILL.md](fiction-editing/SKILL.md), the method and the relevant guides. Provide them again in a new conversation if the files are no longer available.

## Try it

Give the model the two scenes in [The Notch](examples/key-en.md) without the sample answer. See whether it allows for a deliberate clue. Then try your own scene.

> Line-edit this scene in British English. Preserve the narrator’s fragments and the American spelling in the letter. Give me the revised scene, then list only changes that affect meaning.

> Copyedit the dialogue for a US edition. Track each speaker’s idioms separately. Flag any change that might affect the alibi.

> Review this Russian chapter and explain your decisions in English. Quote the Russian original. Do not translate the dialogue or reveal the ending.

The [English language guide](fiction-editing/references/english.md) covers regional usage, dialogue, narrative distance, tense and idiom. A separate [Russian guide](fiction-editing/references/russian.md) applies to Russian passages. Keep the original language of each speaker.

## Working on a novel

If you want a first impression, withhold the spoiler synopsis. Record what the reader could reasonably infer before revealing the ending. A model that has seen the solution cannot recreate a blind first reading.

Keep a private copy of [project-en.json](fiction-editing/assets/project-en.json). Record stable scene IDs, version, style choices, open questions and coverage. The [session guide](fiction-editing/references/session-en.md) shows how to resume. Never commit your manuscript or private editorial notes to this repository.

## About the author

*Vitaliy Bykov, translated from Russian*

> Few people know that I studied at two institutions and earned three diplomas in publishing.
>
> I got the first two at the Moscow College of Publishing and Printing. According to the first one, I’m a PROOFREADER (laugh all you like).
>
> The second qualified me as an editor in automated manuscript preparation. In plain English, a typesetter.
>
> Then I took evening and correspondence courses at Moscow State University of Printing Arts (and Rubber Stamps, I like to add). That’s where I became an editor.

I’ve spent more than twenty years in advertising. At REDKEDS we develop campaigns, work on branding, publish books and run the G8 festival.

Creative directors and literary editors share an occupational hazard. Both can write. Both have to resist the urge to rewrite everything their own way.

So a better sentence alone won’t do. I want the editor to show me where they stumbled, what they understood at that point and why they thought I meant something else. Sometimes the explanation makes it clear that the sentence should stay.

> Have at it, you graphomaniacs!

[More about REDKEDS and creative direction](fiction-editing/references/about-redkeds-en.md)

## Limits and feedback

The method has yet to complete an end-to-end trial on a full novel. Start with a representative scene. Assessing a mystery may require its entire chain of clues. Ask readers unfamiliar with the ending where their suspicions changed. AI can only predict their reactions.

[Sources](fiction-editing/references/sources-en.md) · [Editorial tests](tests/core-en.md) · [Language tests](tests/english.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release notes](RELEASE.md)
