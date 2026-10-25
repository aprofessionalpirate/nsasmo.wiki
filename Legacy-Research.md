# Legacy research

The original implementation and exploratory notes are preserved for reference:

- [Original WinForms solution](https://github.com/aprofessionalpirate/nsasmo/tree/master/Legacy/MultiSpideyWinForms), including SpideyCheatParser.
- [Original cheat/disassembly files](https://github.com/aprofessionalpirate/nsasmo/tree/master/Legacy/SpideyCheat).
- [Sprite Analysis](Sprite-Analysis)
- [Memory Searching](Memory-Searching)
- [Cheat Engine](Cheat-Engine)
- [Level Analysis](Level-Analysis)
- [Levels](Levels)

These notes contain hypotheses and older conventions. In particular, the original **48-byte actor plus two-byte enemy header** interpretation is superseded by **50-byte actors**, and actor +19 is an animation-script pointer rather than the displayed sprite frame. Use [Verified game layout](Verified-Game-Layout) and [RESEARCH.md](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/RESEARCH.md) for the current implementation.

The Levels table retains historical actor-count observations; it is not a specification for SpideyNet's guest allocation. The old Cheat Engine structure is exploratory and is not the current bridge schema.
