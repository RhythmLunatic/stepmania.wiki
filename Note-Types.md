SM-RIO supports all the note types StepMania does plus SF2 visibility and fake attributes. The syntax is identical to StepF2, so your charts created in StepF2 will work in StepMania.

For regular note syntax, refer to the SM wiki: [Note Types](https://github.com/stepmania/stepmania/wiki/Note-Types)

Advanced note syntax: `{note type|attribute|fake flag|unused flag}`.

Some older SF2 songs have `{1e0}` but what it is is a mystery... For now, anyway.

**SM-RIO does not support P1/P2/P3/P4 note types. Your charts must be converted to Routine style to work.**

| Note Types | Key Symbol | Comments |
| ---------- | ---------- | -------- |
| P1 Tap Note | X | |
| P1 Hold Head | x | |
| P2 Tap Note | Y | |
| P2 Hold Head | y | |
| P3 Tap Note| Z | |
| P3 Hold Head | z | |
| P4 Tap Note | 1 | Turns into P4 ONLY when P1, P2, and P3 is present, otherwise it's a regular note. |
| P4 Hold Head | 2 | Same as P4 tap note |
| Heart | F | This note does nothing. Uses heart icon ONLY when P1,P2, and P3 is present otherwise it's a fake note. |
| Sudden | S | Acts like the sudden modifier, but per note. Will suddenly appear halfway up. **SM-RIO does not support this, use attributes instead**|
| Vanish | V | Acts like the hidden modifier, but per note. Will disappear halfway up. **SM-RIO does not support this, use attributes instead**|
| Hidden | H | This note cannot be seen. **SM-RIO does not support this, use attributes instead**|

| Note Attributes | Key symbol | Comments |
| --------------- | ---------- | -------- |
| Normal | n | This note does not have an attribute. |
| Vanish | v | see above |
| Sudden | s | see above |
| Hidden | h | see above |

fake flag: if 1, this note is a fake note. If 0, this note is judged normally.