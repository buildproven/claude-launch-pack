# Installation Guide: SaaS Launch Command Pack

Getting these commands into Claude Code takes about 2 minutes.

---

## How Claude Code Slash Commands Work

Claude Code slash commands are markdown files stored in a `commands/` directory. When you type `/` in Claude Code, it reads that directory and shows all available commands. Each command file contains instructions that Claude follows to generate the output.

Commands are local to your machine — no internet required, no API keys beyond Claude Code itself.

---

## Installation Options

### Option A: User-Level Install (Recommended)
Makes all 10 commands available in every Claude Code project on your machine.

```bash
# Create the directory if it doesn't exist
mkdir -p ~/.claude/commands

# Copy all commands
cp -r /path/to/claude-launch-pack/commands/* ~/.claude/commands/
```

Replace `/path/to/claude-launch-pack/` with wherever you downloaded this pack.

Verify: open Claude Code in any project, type `/launch` — you should see the commands appear.

---

### Option B: Project-Level Install
Makes commands available only in a specific project.

```bash
# From your project root
mkdir -p .claude/commands

# Copy all commands
cp -r /path/to/claude-launch-pack/commands/* .claude/commands/
```

---

### Option C: If You're Using claude-setup

If you're already using [buildproven/claude-setup](https://github.com/buildproven/claude-setup):

```bash
cp -r /path/to/claude-launch-pack/commands/* ~/Projects/claude-setup/.claude/commands/
```

---

## Verifying Installation

1. Open Claude Code in any project
2. Type `/` — you should see a command picker appear
3. Type `/launch` — you should see: `/launch:landing`, `/launch:email-sequence`, `/launch:social`, `/launch:product-hunt`, `/launch:pricing`
4. Type `/saas` — you should see: `/saas:legal`, `/saas:onboarding`, `/saas:metrics`
5. Type `/growth` — you should see: `/growth:seo`, `/growth:waitlist`

If commands don't appear, check that:
- The markdown files are directly in the `commands/` directory (not in a subdirectory)
- File names match exactly (e.g., `launch-landing.md`)
- You restarted Claude Code after copying the files

---

## Using the Commands

Each command is self-contained. When you run a command, Claude will:
1. Ask you a few questions about your product (as specified in the command)
2. Generate the output based on your answers
3. Present the output in sections you can copy-paste

**Example workflow:**
1. Type `/launch:landing`
2. Answer the questions (product name, target customer, value prop, etc.)
3. Copy the generated landing page sections into your page builder or HTML

Each command works independently — you don't need to run them in order or have run other commands first.

---

## Customizing Commands

Each command file is plain markdown. You can edit them to:
- Change the output format to match your preferences
- Add or remove sections
- Adjust the tone (more formal, more casual, etc.)
- Add company-specific context that should appear in every output

To customize: open the relevant `.md` file in any text editor and modify the instructions.

---

## Troubleshooting

**Commands aren't showing up:**
- Confirm files are in the right directory with `ls ~/.claude/commands/`
- Restart Claude Code after copying files
- Check that file names don't have extra spaces or incorrect extensions

**Claude isn't following the command correctly:**
- Try running the command fresh (start a new Claude Code session)
- If a specific output section is wrong, tell Claude: "Redo the [section name] following the command instructions more closely"

**Need a different output format:**
- Edit the command file directly and describe the format you want
- Or tell Claude inline: "Follow the /launch:landing command but output as HTML instead of markdown sections"

---

*SaaS Launch Command Pack — BuildProven*
*buildproven.ai*
