Level title - search for:

4D 79 73 74 65 72 69 6F 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 4A 2E 4A 6F 6E 61 68 20
4A 61 6D 65 73 6F 6E 20 20 20 20 20 20 20 20 20 43 68 65 65 73 65 63 61 6B 65 20 20 20 20 20 20
20 20 20 20 20 20 20 20 45 6C 76 69 65 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20
43 6F 6C 69 6E 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 46 6C 61 73 68 20 54 68
6F 6D 70 73 6F 6E 20 20 20 20 20 20 20 20 20 20 4A 6F 65 20 52 6F 62 65 72 74 73 6F 6E 20 20 20
20 20 20 20 20 20 20 20 44 4D 50 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20
4B 69 63 6B 61 68 61 20 74 68 65 20 54 72 69 63 6B 73 74 65 72 20 20 20 53 57 47 20 20 20 20 20
20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 4B 52 41 20 20 20 20 20 20 20 20 20 20 20 20 20
20 20 20 20 20 20 20 20 43 68 61 6D 70 69 65 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20
52 69 6B 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 4D 61 72 79 20 4A 61 6E
65 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 50 65 74 65 72 20 50 61 72 6B 65 72 20 20 20 20
20 20 20 20 20 20 20 20 41 75 6E 74 20 4D 61 79

Then 734 bytes after that, read 24 bytes for level title

X/Y - search for:

4D 61 72 79 20 4A 61 6E 65 20 69 73 20 44 45 41 44 21 00

then 32 bytes after that
* aa = spidey left pos (00-FF)
* bb = left pos in: FF = off screen, 00 = in current screen
* cc = spidey right pos (00-FF)
* dd = right pos in: 01 = off screen, 00 = in current screen
* ee = spidey top pos (00-AF) - anything larger = off screen
* ff = spider bottom pos (00-AF)  - anything larger = off screen

Rectangle 00,00 = top left

* First 4 bytes = X? (spilt into head and body??)
* Next 4 bytes = Y?
* Next 8 bytes = sprite?

* 00 00 07 00 = leftmost X (vertical)
* F8 00 FF 00 = rightmost X (vertical)
* 9B AF 7A 7A = bottom Y (vertical)
* 00 07 7A 7A = top Y (horizontal)

* 00 51 9B XX 00 YY 00 C0 = vertical face right
* 00 51 9B XX 00 YY 02 C0 = vertical face left
* 00 64 9B XX 00 YY 00 C0 = crouching face right
* 00 64 9B XX 00 YY 02 C0 = crouching face left

* XX is X position and depends which way you're facing
* 00 = spidey head from left (facing left)
* increases by 08 to F8

2056 (dec) = 1 spidey X movement


Just after 'DEAD! '

Spiderman: (48 bytes)
00 00 22 00 93 02 12 00 00 00 00 00 5F 00 01 85 1D 00 00 AA 9B 19 A0 00 00 00 00 00 00 0E 0E 98 92 22 00 2F 00 9A A7 C0 C0 00 9A 9B 22 00 93 02
```
00 - Unknown, probably nothing as haven't seen it change or update
00 - looks like it corresponds to holding down keys 04 = right, 01 = left, 08 = up, 02 = down, 10 = space, +20 when landing
   - add up values when holding keys together, looks a bit more complicated for shot web though
22 - x value of spidey's back 00-FF (looks like it can become FF when)
	- facing right, walking left to right, goes from F3->FB (one movement), FB->03 (goes from FF to 00 in the middle of it), 03->0B, etc. till EB->F3 when moving to next screen
	- facing left, walking right to left, F8->F0, F0->E8, etc. till 08->00 then 00->F8
00 - unknown, seems to change to FF when turning sometimes?
93 - y value of spidey's back, something similar to x
02 - facing direction, 02 = left, 00 = right, 01 = up, 05 = down
12 - which character to load
00 00 00 00 - unknown, seems constant
00 5F 00 - unknown, seems constant
01 - something to do with walking, 00 when jumping, 01->02->01 when walking???, 01 = standing?
85 1D 00 00 - unknownn, seems constant
AA - which sprite to show, 94 = normal, AA = crouching, etc. 
9B - 9B = standing/crouching, 9C = transitioning (e.g. crouch to stand), 9F = jumping/in air (with web as well), 9E = web out (space key down), A0 = falling
19 A0 - probably related to one above
00 - unknown, seems constant 
00 - something related to speed when in air???
00 - 00 = still, 02 = right, FE = left + others when diagonal, jumping, etc.
00 - 00 = still, 02 = walking down, FE = walking up + others when diagonal, jumping, etc.
00 00 - unknown, seems constant 
0E 0E 98 92 22 00 2F 00 9A A7 C0 C0 00 9A 9B 22 00 93 02
```
R2: (50 bytes)
C0 00 00 04 C4 00 33 02 32 00 00 00 00 00 5F 00 02 89 1D 00 00 32 A5 82 A5 00 00 FF 00 00 00 0D 10 53 01 C4 00 D0 00 38 47 C0 00 00 FE A4 C8 00 33 02

C0 00 00 04 C4 00 33 02 32 00 00 00 00 00 5F 00 02 89 1D 00 00 32 
A5 = Sprite
82 A5 00 00 FF 00 00 00 0D 10 53 01 C4 00 D0 00 38 47 C0 00 00 FE A4 C8 00 33 02


After:
Aunt May                
is the level collision data

somwhere above charset.ega etc.: (a fair bit away)
63 68 61 72 73 65 74 2E 65 67 61 00 00 63 68 61 72 73 65 74 2E 63 67 61 00 62 61 63 6B 73 2E 73 70 6C 00 72 6F 6F 6D 73 2E 73 70 6C 00 6D 6F 76 65 72 74 61 62 2E 64 61 74 00 05 00 25 62 5C 2F 45 72 72 6F 72 20 72 65 61 64 69 6E 67 20 66 69 6C 65 73

- looks kinda like it controls moving objects

just above charset.ega seems to be related to drawing the on screen graphics

e.g. (black thunder)
3B 1B 01 00 00 FF 00 00 00 10 00 13 00 02 04 8F 22 0D 00 15 40 03 04 93 22 13 00 08 00 00 05 97 22 10 00 07 00 01 05 9D 22 0A 00 0E 20 00 01 69 31 0D 00 07 20 01 01 6D 31 02 00 0F 00 03 03 03 2C 00 00 1F 00 00 04 09 2C 00 00 1F 80 01 04 17 2C

2nd byte will mess up the screen bad

Foyer
3B 1B 00 00 00 FF 00 00 00 1F 00 07 83 02 01 8F 22 1A 00 05 82 03 01 95 22 00 00 1F 80 00 02 99 22 13 00 09 80 03 00 63 31 0A 00 0E 20 00 01 69 31 0D 00 07 20 01 01 6D 31 02 00 0F 00 03 03 03 2C 00 00 1F 00 00 04 09 2C 00 00 1F 80 01 04 17 2C

64 00 00 31 00 00 5B 11 7F 8F 02 03 05 63 68 61 72 73 65 74 2E 65 67 61
64 00 = score

is something to do with loading graphics on the screen - just check what is changed when moving levels


A1 = Spiderman
A5 = R2D2

C0 01 00 04 66 00 3B 02 33 02 00 00 00 00 5F 00 01 91 1D 00 00 27 A1 82 A5 00 00 FF 00 00 00 0C 10 62 01 66 00 71 00 40 4F C0 47 00 FE A4 68 00 3B 02