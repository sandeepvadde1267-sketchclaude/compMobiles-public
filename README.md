# compMobiles: phone comparison advisor for Claude

Compares the phones you list, ranks them for your priorities and age group, and recommends the best one and the best value-for-money one.

## Option 1: Claude Code in the terminal

[Install Claude Code](https://code.claude.com/docs/en/setup), then run:

```bash
git clone https://github.com/sandeepvadde1267-sketchclaude/compMobiles-public.git
cd compMobiles-public
claude
```

In Claude, type:

```
/compMobiles
```

## Option 2: Claude Code on the web

1. Fork this repository to your GitHub account.
2. Open [claude.ai/code](https://claude.ai/code), connect GitHub and select your fork.
3. Type `/compMobiles`.

## Option 3: Use the skill in all your Claude Code projects

From inside the cloned folder (macOS or Linux):

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/compMobiles ~/.claude/skills/
```

Restart Claude Code if the command doesn't appear.

## Option 4: Claude app (claude.ai)

1. Create a ZIP of the skill folder, from inside the cloned folder:
   ```bash
   cd .claude/skills
   zip -r ../../compMobiles.zip compMobiles
   ```
2. In Claude, upload the ZIP as a skill. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for where the upload button is.
3. Ask Claude to "compare these phones" and list them.

If the upload rejects the name, rename the folder and the `name:` line in `SKILL.md` to `comp-mobiles`.

## Example

```
/compMobiles POCO X7 5G (19,999) and realme 14 Pro+ 5G (25,999).
Camera > Battery > Display > UI > Sound, Undergraduate
```

## Good to know

- Claude needs web search turned on to look up specifications.
- `Memory.md` holds feedback rules. They apply in options 1 and 2; options 3 and 4 copy only the skill.
- The final phone notification works only where Claude has the `PushNotification` tool.
- Check current prices before you buy.
