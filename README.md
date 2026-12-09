# Vista patches

The patches [Vista](https://github.com/aks796/Vista) offers for PlayStation Vita
games, in each game's options under *Patches*.

Vista reads [`patches.json`](patches.json) from here when its home screen opens
(not more than every six hours) and keeps the last copy on the SD card. Each
patch is downloaded from where its author published it, never from here, and
only when a player turns it on.

Vista also lists, for each game:

- its own fixes, such as *60 FPS* (a vblank rate of 120 Hz) for the games it
  runs at 60 frames a second at their normal speed;
- the code patches in Vita3K's
  [patch list](https://github.com/Vita3K/vita3k-patches) made for the build of
  the game on the card.

## Format

```json
{
  "version": 1,
  "patches": [
    {
      "id": "rc-collection-fixes",
      "name": "Collection Fixes",
      "author": "zm2283145",
      "summary": "What it does, in a sentence or two.",
      "kind": "plugin",
      "titles": ["PCSA00133", "PCSF00482"],
      "recommended": true,
      "version": "1.3.0",
      "url": "https://github.com/zm2283145/ratchet-and-clank-vita-patchs/releases/download/v1.3.0/rc_collection_fixes.suprx",
      "size": 45722,
      "sha256": "f71eb10d9aa93dd0991475224f5190091465ab0250772176368e37f66ba8b95b",
      "source": "github.com/zm2283145/ratchet-and-clank-vita-patchs"
    }
  ]
}
```

- `id`: unique, no `:` or `/`. Keep it when the patch gets a new release.
- `kind`:
  - `plugin`: one taiHEN `.suprx`. Vista puts it in `ux0:tai/` and adds it under
    the game's section of the `tai/config.txt` it reads.
  - `files`: a `.zip` or `.7z` (or one file) of files the game reads in place of
    its own. `rePatch/<title id>/` and `reAddcont/<title id>/` folders in the
    archive go to the game's; anything else goes to `ux0:rePatch/<title id>/`.
    `map` (`[{"from": "folder/in/archive/", "to": "ux0:rePatch/{title}/"}]`)
    says otherwise. One `files` patch can be on per game.
- `titles`: the title IDs it is for.
- `recommended`: listed first, marked Recommended.
- `version`: a new one shows as an update for players who have it on.
- `url`: a direct HTTPS download (a GitHub release asset, not a web page).
- `size` and `sha256`: the download's, checked before it is installed.
- `source`: the patch's page, shown as a QR code in its information.

Only list patches whose authors publish them for download, link their own
release, and say in `summary` only what the patch does.
