![Fiction Editing by REDKEDS — How to kill a detective story by deleting two words](https://github.com/user-attachments/assets/3724b331-a34d-49ee-9e10-f117cdfc7efb)

# Fiction Editing · REDKEDS

[Русская версия](README.md) · English and Russian fiction · 1.0.0-beta.4

> “Did they find the second key?” June asked.

Nobody has told June there were two keys. Change *the* to *a* and she may simply be asking whether a spare turned up. Leave it alone and the detective has a reason to take a second look at her.

[Read the scene and the editor’s note](examples/second-key.md)

## What it does

Fiction Editing is an AI editing skill for short stories, novels and mysteries. It keeps four accounts of the same story. What happened? When did the narrative reveal it? What does each character believe? What can the reader work out at this point?

Choose a proofread, copyedit, line edit or structural review. The [English guide](fiction-editing/references/english.md) covers dialogue, narrative distance, tense, idiom and regional conventions. The [full workflow](fiction-editing/references/english-workflow.md) includes 18 editorial passes and 12 checks for crime fiction. Use only the passes the job needs.

## Installation

Choose **Code → Download ZIP** on the repository home page and extract the archive. If your client accepts skill archives, zip only the inner fiction-editing folder containing SKILL.md, references and assets. For a project installation, copy the complete inner folder to `.agents/skills/fiction-editing/` for Codex or `.claude/skills/fiction-editing/` for Claude Code. Back up any existing copy first.

If you downloaded the whole repository, locate the inner folder containing SKILL.md, references and assets. In an ordinary chat, attach SKILL.md and the relevant English guides and ask the model to apply them. Include the guides again in a fresh conversation if they are no longer available.

## Try it

> Line-edit this scene in British English. Preserve the narrator’s fragments and the American spelling in the letter. Give me the revised scene, then list only changes that affect meaning.

> Copyedit the dialogue for a US edition. Track each speaker’s idioms separately. Flag any change that might affect the alibi.

> Review the English chapter and explain your decisions in Russian. Do not translate the dialogue or reveal the ending.

For a novel, save a private copy of [project-en.json](fiction-editing/assets/project-en.json). Give scenes stable IDs and record the version, style decisions, unresolved issues and coverage. Keep the synopsis separate until the first reading if you want to test the reveal. Never commit a private manuscript or its working notes to this repository.

## About the author

*Vitaliy Bykov, translated from Russian*

> Few people know that I studied at two institutions and earned three diplomas in publishing.
>
> I got the first two at the Moscow College of Publishing and Printing. According to the first one, I’m a PROOFREADER (laugh all you like).
>
> The second qualified me as an editor in automated manuscript preparation. In plain English, a typesetter.
>
> Then I took evening and correspondence courses at Moscow State University of Printing Arts (and Rubber Stamps, I like to add). That’s where I became an editor.

Vitaliy Bykov, co-founder of [REDKEDS](https://redkeds.com), developed the method. His work as a creative director informs a question at the heart of every edit. What would we lose by making this sentence easier to read?

The skill adapts seven REDKEDS principles to fiction. A reader should still be able to hear the difference between two characters after a copyedit. The editor should be able to explain why an unusual sentence deserves to stay.

> Have at it, you graphomaniacs!
>
> — Vitaliy Bykov, translated from Russian

## Limits and feedback

This beta has not been validated end to end on a full novel. Test a representative scene first. A fair assessment of a mystery may require the entire chain of clues. Ask fresh readers about surprise or suspense. The model can only predict their reactions.

[English test cases](tests/english.md) · [Russian background and sources](fiction-editing/references/sources.md)

For feedback, include the model, skill version, a made-up passage, the request and what changed. Keep unpublished work out of public issues.
