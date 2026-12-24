# Asmodai

A pixel-art Dark Angels Interrogator-Chaplain for ChatGPT Work mode and the Linux desktop. Asmodai salutes with his crozius, trades lightning-charged strikes while you work, and answers failure with a furious red glare and an electrified iron halo.

**[Adopt Asmodai in ChatGPT](https://chatgpt.com/s/sharepet_6b2da3bd42a8819188740d420e714b07)**

![Asmodai cycling through all nine animations and sixteen look poses](all.gif)

## Manual setup for ChatGPT Work mode

Download [pet.png](pet.png) at its original size. Attach it in a ChatGPT session with Work Pets available and ask:

> Create a custom pet named Asmodai using the attached v2 sprite sheet. Validate the sheet and use the artwork as supplied.

Once the pet is created, ask Work mode to make Asmodai your active pet.

## Claude Code, Codex and Gemini CLI on Linux

[Download the pack ZIP](https://github.com/AndyDMK/asmodai-pet/archive/refs/heads/main.zip) and extract it. The pack installer requires Python 3.10 or later. The Linux overlay also requires GTK 3, PyGObject, Pillow with WebP support, and X11 or XWayland. [Install claude-pet](https://github.com/HaneulOscarLee/claude-pet#install).

From the extracted folder, run:

```sh
sh install.sh
claude-pet use asmodai
claude-pet demo --pet asmodai
```

Press Ctrl+C to exit the demo. Use `claude-pet run --detach` for the standalone overlay. The installer copies `pet.json` and `spritesheet.webp` to `~/.claude/pets/asmodai/` and respects `CLAUDE_CONFIG_DIR`. The same pack works with each supported agent.

### React to agent activity

If your agent already has claude-pet hooks, select Asmodai and start a fresh session. Otherwise, install the hooks for the agents you use. Hook installation edits the selected agent's settings. The Claude Code integration can also configure its status line.

| Agent | Optional setup |
| --- | --- |
| Claude Code | `claude-pet install-hooks --agent claude` |
| Codex | `claude-pet install-hooks --agent codex` |
| Gemini CLI | `claude-pet install-hooks --agent gemini` |

Start a fresh session after installing hooks. In Codex, review the new hooks with `/hooks`. For Wayland pointer support and hook removal, see the [claude-pet documentation](https://github.com/HaneulOscarLee/claude-pet).

### Other desktop tools

For a compatible v2 renderer, keep `pet.json` and `spritesheet.webp` together in its `asmodai` pack directory. To install into `~/.codex/pets/asmodai/`, run:

```sh
python3 install.py --target codex
```

On Windows with the Python launcher, use `py -3 install.py --target codex`. The installer respects `CODEX_HOME`. The pack files are portable. Live overlay behavior depends on your renderer and desktop environment.

Reinstalling the same pack is safe. If an installed copy differs, move it aside before upgrading. To uninstall, select a different pet and remove the installed `asmodai` directory.

## Sprite layout

The transparent 1536 × 2288 sheet uses eight columns and eleven rows of 192 × 208 pixel cells. Frames within each row play from left to right.

| Row (one-based) | Animation | Frames |
| --- | --- | --- |
| 1 | Idle, followed by a neutral pose | 6 + 1 |
| 2–3 | Run right, run left | 8 each |
| 4 | Wave and crozius spark | 4 |
| 5 | Jump-slash | 5 |
| 6 | Failure and halo lightning | 8 |
| 7–9 | Wait, active work, review | 6 each |
| 10–11 | Look clockwise from straight up | 16 total |

The [combined GIF](all.gif) includes every animation and the directional sweep. Its dark backdrop makes the effects easier to see. The sprite sheets have a transparent background.

## Verify the pack

From the repository root, run `python3 test_pack.py` with Python 3.10 or later and Pillow with WebP support. The tests check lossless PNG/WebP equality, populated cells, both install targets, repeat installation, and overwrite protection.

With claude-pet installed, run `claude-pet preview asmodai -o check.png`. Expect a v2 sheet with nine animation states and 16 look poses. The renderer can count the neutral pose as a seventh idle frame. In the demo, check that the sword and crozius point forward in both runs, the jump returns to the idle ground line, and the hood leads each directional look while the body stays planted.

## Credits

Unofficial Warhammer 40,000 fan art created with ChatGPT from supplied references. Asmodai, the Dark Angels, and Warhammer 40,000 belong to Games Workshop. This project has no affiliation with Games Workshop or OpenAI.
