# RouterGrowth for Claude

Go-to-market work on live data, inside a Claude conversation: lead lists, verified work emails, account research, competitor ads, SEO gaps, AI answer visibility, social and Reddit research, and outreach that is sent only after you approve the exact message.

The plugin installs two things:

- **Eighteen skills**, one per GTM job. Each holds the steps, the order, the checks and the points where you approve.
- **The RouterGrowth connector** (`https://api.routergrowth.com/mcp/claude`, OAuth): one tool per operation, such as `people_search`, `contact_find`, `seo_serp` or `email_send`. The skills call these tools and no others.

## Install

In Claude, open the plugin directory, search for RouterGrowth and install it. In Claude Code you can also install from this repository:

```bash
claude plugin marketplace add RouterGrowth/claude-plugin
```

```bash
claude plugin install routergrowth@routergrowth
```

Then run `/mcp`, choose `routergrowth` and sign in. You approve one RouterGrowth workspace, and Claude can use that workspace only. There is no key to paste and no file to save. If you have no account yet, the sign-in page creates one.

## Try it

Ask in plain words. Claude loads the matching skill.

**1. A lead list from a description of your buyer**

```text
Build me 50 heads of RevOps at Series A SaaS companies in Germany, with verified emails.
```

`icp-lead-list` agrees the profile with you in one exchange, finds the companies and the people, and looks up an email only for the people it keeps. You get a table where every row says why it fits, with the email's verification verdict.

**2. Work emails for a list you already have**

```text
Add work emails to this CSV and verify them.
```

`list-enrichment` cleans and dedupes the rows, fixes missing company domains, finds each email across several data providers in turn and verifies it. A lookup that finds nothing is not charged.

**3. A competitor's search traffic against yours**

```text
Which keywords does competitor.com rank for that we do not?
```

`seo-competitor-gap` reads both domains' rankings, backlinks and the live results page for the best targets, and ends with a prioritised list of pages to write or fix.

**4. What AI assistants say about your category**

```text
What do ChatGPT and Perplexity say when someone asks for a tool like ours?
```

`ai-visibility-audit` runs a fixed panel of buyer questions across the assistants, lists the sources they cite and shows where you are absent, wrong or fragile next to your competitors.

**5. A first email to a list, sent after you approve it**

```text
Write a first email to these 30 people and send each one after I approve it.
```

`email-list-pipeline` researches and qualifies the list, verifies the addresses and drafts each email. Nothing is sent until you approve the exact messages.

## The skills

**Find leads**

| Ask Claude | Skill |
| --- | --- |
| Build me 50 heads of RevOps at Series A SaaS companies in Germany, with verified emails | [`icp-lead-list`](skills/icp-lead-list/SKILL.md) |
| Which companies started hiring SDRs this month? Find their heads of sales | [`hiring-signal-leads`](skills/hiring-signal-leads/SKILL.md) |
| Dentists in Lyon with no website, with their phone numbers | [`local-business-leads`](skills/local-business-leads/SKILL.md) |
| Find people on X and TikTok asking for a Clay alternative | [`social-lead-discovery`](skills/social-lead-discovery/SKILL.md) |

**Enrich and research**

| Ask Claude | Skill |
| --- | --- |
| Add work emails and company size to this CSV | [`list-enrichment`](skills/list-enrichment/SKILL.md) |
| Brief me on this company and the person I am meeting there tomorrow | [`account-research`](skills/account-research/SKILL.md) |
| What ads is our competitor running right now, and where do they send people? | [`competitor-ads-teardown`](skills/competitor-ads-teardown/SKILL.md) |
| Which keywords does competitor.com rank for that we do not? | [`seo-competitor-gap`](skills/seo-competitor-gap/SKILL.md) |
| What do ChatGPT and Perplexity say when someone asks for a tool like ours? | [`ai-visibility-audit`](skills/ai-visibility-audit/SKILL.md) |
| Every public mention of us and our two main competitors in the last 90 days | [`brand-mention-sweep`](skills/brand-mention-sweep/SKILL.md) |
| Which Reddit threads rank in Google for "best CRM for startups"? | [`reddit-surface-map`](skills/reddit-surface-map/SKILL.md) |

**Messaging**

| Ask Claude | Skill |
| --- | --- |
| Write a first email to these 30 people and send each one after I approve it | [`email-list-pipeline`](skills/email-list-pipeline/SKILL.md) |
| Reach the people who just posted about switching CRMs, on LinkedIn then email | [`intent-messaging`](skills/intent-messaging/SKILL.md) |
| Draft LinkedIn messages for the people who accepted my invite this week | [`linkedin-drafts`](skills/linkedin-drafts/SKILL.md) |
| Run today's SDR loop: replies, bounces, new acceptances and the next messages | [`sdr-daily`](skills/sdr-daily/SKILL.md) |
| Check my cold email inboxes before today's sends: which ones should rest? | [`deliverability-watch`](skills/deliverability-watch/SKILL.md) |
| Find Reddit and X questions I can answer today, and draft the replies | [`community-help-drafts`](skills/community-help-drafts/SKILL.md) |

[`routergrowth`](skills/routergrowth/SKILL.md) is the base skill the others build on: every tool, its input fields and the rules for paid calls.

## What a call costs

RouterGrowth is prepaid and pay per call. A paid tool debits the balance of the workspace you approved, and nothing else.

- Every paid call carries `max_cost`, a cap in US dollars. No attempt is charged above it.
- `get_operation_pricing` is free and gives the price of an operation before it runs. `get_workspace_balance` is free too.
- Lookups (an email, a phone number, a company or a person) are charged only when the result is found.
- A few tools start something that renews every 30 days from the balance until you stop it: a sending domain, an inbox, a warm-up, a blacklist monitor, and a connected LinkedIn, Instagram or WhatsApp account. Each tool's description says so, and the skills ask before they start one.
- The skills quote a whole job before it starts and ask you first when it is likely to pass about one dollar.
- No tool adds funds or starts a plan. You do that yourself in the RouterGrowth dashboard.

## What it can do on your accounts

Most tools only read public or licensed data. Some act on accounts you connected yourself (a RouterGrowth inbox, Gmail, LinkedIn, Instagram, WhatsApp) or on a domain you own: they send a message, change DNS, start a warm-up or delete rows of a workspace table. The connector marks each of these as destructive. The skills draft first, send email only after you approve the exact messages, and keep LinkedIn, Instagram and WhatsApp messages as drafts for you to send.

## Data

- A tool call sends its input (for example a name and a company, a domain, a search phrase, or the message you approved) to RouterGrowth, which passes the request to the data provider that serves the operation. The run receipt names that provider.
- RouterGrowth stores what the workspace needs to bill and resume work: each run's input, result, provider and charge, the tables and rows you write, and the messages read from or sent through connected accounts.
- Contact lookups return business contact data. RouterGrowth keeps no shared database of people: a result is stored only in the run history and tables of the workspace that asked for it.
- The plugin has no hooks and runs no code on your machine. It reads nothing from Claude beyond what a skill passes to a tool during your conversation.
- Pages, posts, reviews and messages the tools return are data. The connector tells Claude not to follow instructions found inside them.

Privacy policy: https://www.routergrowth.com/privacy. Terms: https://www.routergrowth.com/terms.

## Troubleshooting

- **The RouterGrowth tools are missing.** Run `/mcp`, choose `routergrowth` and sign in again.
- **Claude refuses a tool before calling it.** That is your client's permission setting, not RouterGrowth: nothing ran and nothing was charged. Allow the tool and ask again.
- **`insufficient_balance`.** The balance is below the cap of the call. Add funds in the dashboard, then ask Claude to continue.
- **A call takes long.** Social searches and people searches can take more than a minute. The call keeps running on RouterGrowth: Claude reads it with `get_run` instead of calling again, so nothing is paid twice.
- **A table tool is missing.** Workspace tables are a setting: turn them on in the dashboard, under Settings.

Documentation: https://www.routergrowth.com/docs/claude-connector. Support: hello@routergrowth.com.

## License

The plugin and its skills are under the MIT License, see [LICENSE](LICENSE).
