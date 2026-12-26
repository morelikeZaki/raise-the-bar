# Raise the bar

A Claude skill and a master prompt that turn a short request into finished work, in any format or niche: 3D, video, scripts,
images, websites, apps, sound, writing.

![The same one-line request made three ways](test/comparison.jpg)

## How it works

1. **Set the bar** from a real reference, as things you can check.
2. **Translate the wish into expert terms.** "Make it realistic" says almost nothing. "The cars float, add soft contact shadows" does.
3. **Build in order:** structure, detail, surface, light, movement, finish.
4. **Look, list, fix, repeat.** Open the real output, list what looks fake, fix the worst, look again.
5. **Deliver**, and say what is still the weakest part.

## Use it

**As a skill (Claude Code)**

```bash
npx skills add morelikeZaki/raise-the-bar -g -y
```

Or copy `skills/raise-the-bar` into `~/.claude/skills/`. Then type `/raise-the-bar` and what you want.

Claude often picks a format's own skill and skips this one. To make it load by itself, add this to `~/.claude/CLAUDE.md`:

```text
Before making or improving any creative piece people will see (video, script, 3D, image, thumbnail, website, app screen, sound, writing), load the `raise-the-bar` skill first, then the format's own skill or channel workflow, whose rules win. Skip it for questions, fixes and small edits.
```

**As a prompt (any chat)**

Fill in the four lines at the top of [MASTER_PROMPT.md](MASTER_PROMPT.md) and paste the block. The same file has a fix pass and a
short version.

**The keyword list**

[Flaw > technique tables for 13 formats](skills/raise-the-bar/references/keywords.md). Use them to fix what you see, not all at once
at the start.

## What the test showed

A separate judge scored the results without knowing which prompt made which.

| | Plain request | 15 keywords pasted in | Master prompt |
|---|---|---|---|
| 3D lighthouse scene | 7 | 6.5 | **8** |
| 45-second Short script | 5.5 | not tested | **8** |

This was one run per version, and the judge was also Claude. Two lines were added to the prompt afterwards and are untested. The
master prompt took about 2x longer on the scene and about 20x longer on the script. The scenes and scripts are in [test/](test); the
scenes need an internet connection to load three.js.

## Credits

The idea of naming the technique, and the 3D keyword table, come from Instagram reels by
[@ali.builds.things](https://www.instagram.com/ali.builds.things/), [@simualtions3d](https://www.instagram.com/simualtions3d/) and
[@twentyai.xyz](https://www.instagram.com/twentyai.xyz/).
