> **Historical research:** These original notes are preserved below. For the current VGA-only SpideyNet implementation, use [Verified game layout](Verified-Game-Layout) and [Legacy research and corrections](Legacy-Research). Actor records are 50 bytes; the native count is a 16-bit word. The older 48-byte/header interpretation is superseded.

## Just after 'DEAD!'

### Spiderman (48 bytes)  
`00 00 22 00 93 02 12 00 00 00 00 00 5F 00 01 85 1D 00 00 AA 9B 19 A0 00 00 00 00 00 00 0E 0E 98 92 22 00 2F 00 9A A7 C0 C0 00 9A 9B 22 00 93 02`

* 1 `00` - unknown, probably nothing as haven't seen it change or update
* 2 `00` - looks like it corresponds to holding down keys 04 = right, 01 = left, 08 = up, 02 = down, 10 = space, +20 when landing.
    * - adds up values when holding keys together, looks a bit more complicated for shot web though  
* 3 `22` - x value of spidey's back 00-FF (looks like it can become FF when)
    * - facing right, walking left to right, goes from F3->FB (one movement), FB->03 (goes from FF to 00 in the middle of it), 03->0B, etc. till EB->F3 when moving to next screen
    * - facing left, walking right to left, F8->F0, F0->E8, etc. till 08->00 then 00->F8
* 4 `00` - unknown, seems to change to FF when turning sometimes?
* 5 `93` - y value of spidey's back, something similar to x
* 6 `02` - facing direction, 02 = left, 00 = right, 01 = up, 05 = down
* 7 `12` - which character to load
* 8-11 `00 00 00 00` - unknown, seems constant
* 12-14 `00 5F 00` - unknown, seems constant
* 15 `01` - something to do with walking, 00 when jumping, 01->02->01 when walking???, 01 = standing?
* 16-19 `85 1D 00 00` - unknownn, seems constant
* 20 `AA` - which sprite to show, 94 = normal, AA = crouching, etc. 
* 21 `9B` - 9B = standing/crouching, 9C = transitioning (e.g. crouch to stand), 9F = jumping/in air (with web as well), 9E = web out (space key down), A0 = falling
* 22-23 `19 A0` - probably related to one above
* 24 `00` - unknown, seems constant 
* 25 `00` - something related to speed when in air???
* 26 `00` - 00 = still, 02 = right, FE = left + others when diagonal, jumping, etc.
* 27 `00` - 00 = still, 02 = walking down, FE = walking up + others when diagonal, jumping, etc.
* 28-29 `00 00` - unknown, seems constant 
* 30-31 `0E 0E` - something to do with sprite? changes when sprite changes
* 32-33 `98 92` - unknown, seems constanct
* 34-35 `22 00` - X value of left of spidey (00-FF)
* 36-37 `2F 00` - X value of right of spidey (00-FF)
* 38 `9A` - y value of top of spidey (00-A?) top of screen is 00
* 39 `A7` - y value of bottom of spidey (00-A?) top of screen is 00
* 40 `C0` - Health (C0 = max) (changing it will alter health + changing it too quickly will cause graphical glitches)
* 41 `C0` - Seems to follow health (changing it will cause it go back to previous value)
* 42 `00` - unknown, seems constant
* 43-44 `9A 9B` - related to sprite loaded?
* 45-46 `22 00` - something to do with X value depnding on which way spidey is facing?
* 47 `93` - Y value of spidey top?
* 48 `02` - direction spidey is facing (00 = right, 02 = left, 01 = up, 05 = down)


### R2D2 (48 bytes)
`00 04 CE 00 33 02 33 00 00 00 00 00 5F 00 01 89 1D 00 00 27 A5 82 A5 00 00 FF 00 00 00 0C 10 53 01 CE 00 D9 00 38 47 C0 00 00 FE A4 D0 00 33 02`

* 1-6 `00 04 CE 00 33 02` - TODO
* 7 `33` - character to load, changes to 5F on character death
* 8-29 `00 00 00 00 00 5F 00 01 89 1D 00 00 27 A5 82 A5 00 00 FF 00 00 00` - TODO
* 30 `0C` - Messes up screen when set to 00 (but only if other values are 00 too?)
* 31 `10` - TODO
* 32 `53` - Enemy ID, enemies with same ID will die together, if trying to spawn enemies tho they won't move unless they have valid ID
* 33 `01` - Messes up screen when set to 00
* 34 `CE` - Messes up screen when set to 00?? - maybe not
* 35-39 `00 D9 00 38 47` - TODO
* 40 `C0` - Enemy Health
* 41-48 `00 00 FE A4 D0 00 33 02` - TODO

### Characters
* 00-1F = Spidey
* 20-25 = Mummy
* 26-4F = TODO
* 50-5F = Blank
* 60-7F = Spidey
* 80+ = Invalid/Corrupt

### Max reducible enemy (including header)
`00 00 00 00 00 00 00 00 5F 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00`

### Misc
To get spidey standing still - just freeze x and y values

#### Enemy count
Up to 0x11 (17)

#### Enemy Array
Looks like after C0 03 00 the next two bytes contain information about shoting web