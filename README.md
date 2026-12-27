# TTRPG World Builder

A Claude skill that helps game masters build their own worlds by interviewing them, one question at a time. It doesn't invent lore for you. It asks, you answer, and it writes up the article from what you said.

It covers:

- **NPCs**
- **Towns and cities**
- **Adventure hooks and seeds**
- **Factions**

It works with any setting or game system. Articles come out as BBCode that pastes into World Anvil, or as Markdown if you ask for it.

## Install

1. Download [`ttrpg-world-builder.zip`](ttrpg-world-builder.zip).
2. In Claude on the web or desktop, open **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)).
3. Click **Add**, then **Upload plugin**, and choose the ZIP.

Code execution needs to be turned on in your Claude settings. On a Team or Enterprise plan, your organization may control whether you can upload skills.

**Claude Code:** copy the `ttrpg-world-builder` folder into `~/.claude/skills/`.

## Use

Start a chat and say what you want to make:

- "Help me create an NPC who runs the docks."
- "Let's make a new city."
- "I have an idea for an adventure hook about a missing caravan."
- "Help me build out a thieves' guild."

Answer the questions as they come. Say **"write it up"** at any point to get the article from what you have so far.

Secrets and twists are written in their own section. Move them somewhere private before you share an article with your players.

## Add your own world (optional)

The skill asks better questions when it knows your setting. You can:

- paste or attach your world notes in the chat, or
- fill in [`references/world.md`](ttrpg-world-builder/references/world.md) before you install. Download this repository, edit the file, zip the `ttrpg-world-builder` folder, and upload that ZIP instead.

If you do neither, the skill asks for a short description of your world and starts from there.
