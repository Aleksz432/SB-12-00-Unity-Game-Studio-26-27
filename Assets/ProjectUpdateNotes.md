# Player asset update

Source: local Unity project `60 seconds before the end`.

## Changes

- Added the `giga_chad` and `stik` player models, with their Unity `.meta` files.
- Added the `Player Skini` and `Player strong` prefabs, with their Unity `.meta` files.
- Set `Player strong`'s CharacterController Center Y to `0.11` and its Main Camera tag to `MainCamera`; `Player Skini` inherits both settings.

## Verification

- Opened both prefabs in Unity `6000.3.24f1` and verified Center Y=`0.11` and Main Camera tag=`MainCamera`.
- The contribution guide specifies Unity `6000.3.15f1`; that editor version was not installed here.
