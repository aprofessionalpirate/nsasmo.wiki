## Just after 'DEAD!'

### Spiderman (48 bytes)  
`00 00 22 00 93 02 12 00 00 00 00 00 5F 00 01 85 1D 00 00 AA 9B 19 A0 00 00 00 00 00 00 0E 0E 98 92 22 00 2F 00 9A A7 C0 C0 00 9A 9B 22 00 93 02`

* `00` - unknown, probably nothing as haven't seen it change or update
* `00` - looks like it corresponds to holding down keys 04 = right, 01 = left, 08 = up, 02 = down, 10 = space, +20 when landing.
    * - adds up values when holding keys together, looks a bit more complicated for shot web though  
* `22` - x value of spidey's back 00-FF (looks like it can become FF when)
    * - facing right, walking left to right, goes from F3->FB (one movement), FB->03 (goes from FF to 00 in the middle of it), 03->0B, etc. till EB->F3 when moving to next screen
    * - facing left, walking right to left, F8->F0, F0->E8, etc. till 08->00 then 00->F8
* `00` - unknown, seems to change to FF when turning sometimes?
* `93` - y value of spidey's back, something similar to x
* `02` - facing direction, 02 = left, 00 = right, 01 = up, 05 = down
* `12` - which character to load
* `00 00 00 00` - unknown, seems constant
* `00 5F 00` - unknown, seems constant
* `01` - something to do with walking, 00 when jumping, 01->02->01 when walking???, 01 = standing?
* `85 1D 00 00` - unknownn, seems constant
* `AA` - which sprite to show, 94 = normal, AA = crouching, etc. 
* `9B` - 9B = standing/crouching, 9C = transitioning (e.g. crouch to stand), 9F = jumping/in air (with web as well), 9E = web out (space key down), A0 = falling
* `19 A0` - probably related to one above
* `00` - unknown, seems constant 
* `00` - something related to speed when in air???
* `00` - 00 = still, 02 = right, FE = left + others when diagonal, jumping, etc.
* `00` - 00 = still, 02 = walking down, FE = walking up + others when diagonal, jumping, etc.
* `00 00` - unknown, seems constant 
* `0E 0E 98 92 22 00 2F 00 9A A7 C0 C0 00 9A 9B 22 00 93 02` - TODO

### R2D2 (50 bytes)
`C0 00 00 04 C4 00 33 02 32 00 00 00 00 00 5F 00 02 89 1D 00 00 32 A5 82 A5 00 00 FF 00 00 00 0D 10 53 01 C4 00 D0 00 38 47 C0 00 00 FE A4 C8 00 33 02`

* `C0 00` - C0 seems constant but 00 refers to enemy number in list
* `00 04 C4 00 33 02 32 00 00 00 00 00 5F 00 02 89 1D 00 00 32` - TODO
* `A5` - sprite
* `82 A5 00 00 FF 00 00 00 0D 10 53 01 C4 00 D0 00 38 47 C0 00 00 FE A4 C8 00 33 02` - TODO