> **Historical research:** These original notes are preserved below. For the current VGA-only SpideyNet implementation, use [Verified game layout](Verified-Game-Layout) and [Legacy research and corrections](Legacy-Research). Actor records are 50 bytes; the native count is a 16-bit word. The older 48-byte/header interpretation is superseded.

## Sprite data
Just after 'Mary Jane is DEAD!'.  
First is player data, then enemy data.  
Enemy count in level is ~38 bytes above (must be changed to allow more enemies on screen)

## Level collision data and title
Just after 'Aunt May' is the level collision data.  
At the end (734 bytes after 'Aunt May'), read 24 bytes for level title.  

## X/Y (should really be in sprite analysis)
Search for:  
`4D 61 72 79 20 4A 61 6E 65 20 69 73 20 44 45 41 44 21 00`

Then 32 bytes after that:
* aa = spidey left pos (00-FF)
* bb = left pos in: FF = off screen, 00 = in current screen
* cc = spidey right pos (00-FF)
* dd = right pos in: 01 = off screen, 00 = in current screen
* ee = spidey top pos (00-AF) - anything larger = off screen
* ff = spider bottom pos (00-AF)  - anything larger = off screen

X/Y:
* First 4 bytes = X? (spilt into head and body?)
* Next 4 bytes = Y?
* Next 8 bytes = sprite?

Corners:  
* 00 00 07 00 = leftmost X (vertical)
* F8 00 FF 00 = rightmost X (vertical)
* 9B AF 7A 7A = bottom Y (vertical)
* 00 07 7A 7A = top Y (horizontal)  

Facing direction:
* 00 51 9B XX 00 YY 00 C0 = vertical face right
* 00 51 9B XX 00 YY 02 C0 = vertical face left
* 00 64 9B XX 00 YY 00 C0 = crouching face right
* 00 64 9B XX 00 YY 02 C0 = crouching face left  

Misc:
* XX is X position and depends which way you're facing
* 00 = spidey head from left (facing left)
* increases by 08 to F8
* 2056 (decimal) = 1 spidey X movement
* Rectangle 00,00 = top left  

## Moving objects (kinda)
Somewhere above charset.ega etc. (a fair bit away)  
63 68 61 72 73 65 74 2E 65 67 61 00 00 63 68 61 72 73 65 74 2E 63 67 61 00 62 61 63 6B 73 2E 73 70 6C 00 72 6F 6F 6D 73 2E 73 70 6C 00 6D 6F 76 65 72 74 61 62 2E 64 61 74 00 05 00 25 62 5C 2F 45 72 72 6F 72 20 72 65 61 64 69 6E 67 20 66 69 6C 65 73

## On screen graphics
95 or so bytes above charset.ega
438 or so bytes above charset.ega also?
Just check what is changed when moving levels

e.g.  
Black Thunder  
3B 1B 01 00 00 FF 00 00 00 10 00 13 00 02 04 8F 22 0D 00 15 40 03 04 93 22 13 00 08 00 00 05 97 22 10 00 07 00 01 05 9D 22 0A 00 0E 20 00 01 69 31 0D 00 07 20 01 01 6D 31 02 00 0F 00 03 03 03 2C 00 00 1F 00 00 04 09 2C 00 00 1F 80 01 04 17 2C

2nd byte will mess up the screen bad

Foyer  
3B 1B 00 00 00 FF 00 00 00 1F 00 07 83 02 01 8F 22 1A 00 05 82 03 01 95 22 00 00 1F 80 00 02 99 22 13 00 09 80 03 00 63 31 0A 00 0E 20 00 01 69 31 0D 00 07 20 01 01 6D 31 02 00 0F 00 03 03 03 2C 00 00 1F 00 00 04 09 2C 00 00 1F 80 01 04 17 2C

## Score
64 00 00 31 00 00 5B 11 7F 8F 02 03 05 63 68 61 72 73 65 74 2E 65 67 61   
64 00 = score

Can't remember where this is exactly