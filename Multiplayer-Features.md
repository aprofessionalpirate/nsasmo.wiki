# Multiplayer features

## Players and movement

A relay room supports up to **eight players**, including yourself. Other players appear in your DOSBox game only when they occupy the same native game room. The roster lists their names, native room names, positions and health out of 100.

The game's full native health is 192; the client scales it to 0–100 without changing health memory. Older clients that do not publish health show **Unknown**. Update each client to share health; this addition remains compatible with a protocol 8 relay.

Movement is transmitted at **30 updates/sec** and rendered locally at **60 updates/sec**, with buffered interpolation. Ordinary player-to-player collision corrections are disabled, so players can cross one another.

## Webs and interactions

Native **Space** shots publish their visible web geometry; other players in the same room see white web lines. In Experimental interactions, a native web hitting a player can attach and pull the **shooter toward the target**. Native shot creation, timeout and release remain controlled by the game.

The client **Fire web · V** button or **V** shortcut requests a separate short player-freeze interaction. This is distinct from the game's Space-shot mechanism. Function keys are not required.

## Shared enemies, puzzles and moving scenery

Experimental sharing synchronizes enemy movement and damage, puzzle-switch changes, moving objects and their collision tiles. The relay assigns room ownership and moving-object driver ownership. A player riding a lift or helicopter can become its driver; ownership can transfer when players leave or move rooms.

Recent helicopter fixes stabilize rider handoff, preserve launch/stop commands, correct carried-player history coordinates and rebuild overlay backgrounds from the current tile map to avoid restoring old helicopter pixels. Native scenery still moves on an eight-pixel tile grid; multiple simultaneous human riders remain approximate.

Shared progress lives in relay memory. Use a **new room key for a new game**. Resetting only DOSBox can cause the old relay state to be reapplied. Restarting the relay clears its rooms and progress.

## Spidey colours

Before connecting, choose **Your Spidey colour**: Red, Cyan, Green, Purple, Orange, Blue, White or Grey. With **Show chosen Spidey colours (including yours)** enabled, both your own character and remote players use their selected colours. Duplicate choices are allowed; choices follow player identity across rooms.

Turning the display option off uses original colours locally, while others can still display your chosen colour. Disconnect before changing your selection. Colour rendering preserves blue clothing, eyes, outlines and shading; it does not modify the game's palette or source sprite assets. Observe mode never recolours game memory.

## Teleport

Select another player and choose **Teleport to player**. The client loads their room and uses their latest reported destination position, facing and collision geometry. Normal game physics resumes immediately. This requires Experimental rendering. Wait until the target is fully inside the room and release your current web before teleporting.

## Spy

Select a player and choose **Spy** to see their actual DOSBox screen in the client, including when they are in another room. Your own character remains in place. **Stop spying** ends the stream; spying also works in Observe mode.

The current implementation sends compressed 320×200 RGB565 screenshots at up to four images/sec, only while somebody is watching. It does not move your game into the watched player's room. Keep the watched DOSBox window restored; minimized windows have no preview. Scaled windows use colour-preserving downsampling.
