# SaaS Launch Command Pack

**10 battle-tested Claude Code slash commands for launching a SaaS or info product.**

Stop writing launch copy from scratch. These `/commands` handle landing pages, email sequences, pricing, legal, onboarding, and social — so you can focus on building.

---

## What's Included

| Command | What It Does |
|---------|-------------|
| `/launch:landing` | Generates full landing page copy from your product details |
| `/launch:email-sequence` | Creates a 5-email launch sequence with subject lines |
| `/launch:social` | LinkedIn post + Twitter/X thread + 3 week-after posts |
| `/launch:product-hunt` | Full PH listing: tagline, description, first comment, maker Q&A |
| `/launch:pricing` | Pricing strategy + 3-tier breakdown + anchoring advice |
| `/saas:legal` | Privacy Policy + Terms of Service stubs (GDPR/CCPA structure) |
| `/saas:onboarding` | Onboarding email sequence + tooltip copy + success checklist |
| `/saas:metrics` | North star metric + 5 supporting metrics + calculation guide |
| `/growth:seo` | Meta tags + 5 long-tail keywords + 3 content ideas |
| `/growth:waitlist` | Waitlist landing copy + confirmation email + 3 social posts |

---

## Quick Install

Copy the `commands/` folder to your Claude Code setup:

```bash
# Option 1: User-level (available in all your projects)
cp -r commands/ ~/.claude/commands/

# Option 2: Project-level (available in one project)
cp -r commands/ .claude/commands/
```

Then in Claude Code, type `/` to see all commands.

See [INSTALL.md](./INSTALL.md) for full setup instructions.

---

## Sample Output

Every command in this pack produces ready-to-use copy. Here's what `/launch:landing` generates for a fictional product called **FormForge** (a $49 form builder for Notion users):

```
SECTION 1: HEADLINE + SUBHEADLINE

  Turn Notion Into Your Form Backend

  Build branded forms that send responses straight to your Notion
  databases. No Zapier. No spreadsheet imports. No copy-paste.

SECTION 2: HERO DESCRIPTION

  You already run your business in Notion. Your CRM is there. Your
  project tracker is there. Your client intake process is there. But
  every time someone fills out a form, the data lands in Typeform or
  Google Forms — and you spend 15 minutes moving it where it actually
  belongs.

  FormForge connects your forms directly to Notion. Responses show up
  as database entries, with the right properties, in the right tables,
  the moment someone hits submit...
```

Full output for all 5 top commands (landing page, email sequence, social posts, pricing strategy, legal docs) is in the [`examples/`](./examples/) directory:

| Example | Command | What You Get |
|---------|---------|-------------|
| [Landing page copy](./examples/launch-landing-output.md) | `/launch:landing` | 6-section landing page with headline, hero, features, social proof, pricing block, CTA |
| [5-email launch sequence](./examples/launch-email-seq-output.md) | `/launch:email-sequence` | 5 emails over 7 days with subject lines, preview text, and full body copy |
| [Social media launch kit](./examples/launch-social-output.md) | `/launch:social` | LinkedIn post, 10-tweet thread, 3 follow-up posts, hashtag strategy |
| [Pricing strategy](./examples/launch-pricing-output.md) | `/launch:pricing` | Strategy recommendation, 3-tier table, anchoring tactics, common mistakes |
| [Privacy + Terms stubs](./examples/saas-legal-output.md) | `/saas:legal` | Privacy Policy, Terms of Service, Cookie Policy — GDPR/CCPA structured |

---

## Who This Is For

Solo founders, indie builders, and solopreneurs using Claude Code who are:
- Getting ready to launch a SaaS product or info product
- Tired of staring at a blank page for landing page copy
- Want to skip the "how do I structure a launch email sequence" research phase
- Need a pricing framework without hiring a consultant

---

## Works With

Any Claude Code setup. No API keys beyond what Claude Code itself uses. No configuration required. Copy the folder, type `/`, start shipping.

---

## Price

$27 — or bundled as part of the **Full BuildProven Builder Bundle** ($87 for all three products: Agent Fleet Starter Kit + Agent Fleet Ops Playbook + SaaS Launch Command Pack).

Available at [buildproven.gumroad.com](https://buildproven.gumroad.com)

---

*Built by [BuildProven](https://buildproven.ai) — Where experienced professionals turn expertise into AI-built products.*

*Your expertise is the product. AI is just the factory.*
