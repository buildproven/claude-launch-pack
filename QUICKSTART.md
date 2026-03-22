# Quick Start Guide

Get from zero to launch copy in under 5 minutes.

---

## Step 1: Install the commands

Copy the `commands/` folder to your Claude Code setup:

```bash
cp -r commands/ ~/.claude/commands/
```

That's it. No API keys, no config files, no dependencies.

## Step 2: Open Claude Code and pick a command

Open Claude Code in any project directory and type `/launch:landing` (or any command from the pack).

Claude will ask you 4-6 questions about your product — name, target customer, key benefit, price. Answer them in plain English. No special formatting needed.

## Step 3: Answer the questions

Here's what a typical `/launch:landing` session looks like:

```
> /launch:landing

Product name: FormForge
Target customer: Notion power users who need to collect external data
Core value proposition: Form responses land directly in Notion databases
Three key features: Schema mapping, custom branding, conditional logic
Price: $49 one-time
Social proof: 340 beta users, 12k+ submissions processed
```

## Step 4: Use the output

Claude generates complete, section-labeled copy you can paste directly into your landing page builder, email platform, or social media scheduler.

Each section is self-contained — copy one section or all of them. Ask for revisions ("make it more technical" or "shorter headline") and Claude will adjust.

---

## What to run first

If you're launching a product this week, run these in order:

1. `/launch:pricing` — Nail your pricing strategy before writing anything else
2. `/launch:landing` — Generate your landing page copy
3. `/launch:email-sequence` — Create your 5-email launch sequence
4. `/launch:social` — Build your LinkedIn + Twitter launch content
5. `/saas:legal` — Generate Privacy Policy and Terms of Service stubs

## See it in action

The `examples/` directory has full sample outputs for all 5 commands above, using a realistic product called FormForge (a $49 form builder for Notion users). Each example shows the input answers and the complete generated output.

---

*Built by [BuildProven](https://buildproven.ai)*
