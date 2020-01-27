SM-RIO supports all the note types StepMania does plus SF2 visibility and fake attributes. The syntax is identical to StepF2, so your charts created in StepF2 will work in StepMania for the most part. (H/S/V notes do not work, must be converted to advanced syntax first and co-op must be converted to routine)

For regular note syntax, refer to the SM wiki: [Note Types](https://github.com/stepmania/stepmania/wiki/Note-Types)

Advanced note syntax: `{note type|attribute|fake flag|unused flag}`.

| Note Type | symbol | comments |
| --------- | ------ | -------- |
| Bonus | B | Bonus type. Used for scoring in missions. Has its own appearance determined by the noteskin. Does not add/subtract score, used to check TapNoteScore_HitBonus |

| Note Attributes | Key symbol | Comments |
| --------------- | ---------- | -------- |
| Normal | n | This note does not have an attribute. |
| Vanish | v | Like the Hidden modifier, this note disappears halfway through. |
| Sudden | s | Like the Sudden modifier, this note appears halfway through. |
| Hidden | h | Like the Stealth modifier, this note does not appear. |

fake flag: if 1, this note is a fake note. If 0, this note is judged normally.

unused flag: it is reserved. Currently unused and ignored. If implemented it would probably be used for bonus note subtypes such as x2, x4, x6, x8, arrow notes, number notes in pump.

While the unused flag is never used in StepF2, it would likely be for bonus notes. There are currently no plans to implement such a flag in StepF2 as far as I know, and as far as I know the flag does nothing.