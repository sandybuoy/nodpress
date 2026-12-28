# Nodpress

**AI drafts it. You give the nod.**

Nodpress is a small newsroom for your blog. AI agents research, write and edit each post, then stop. Nothing goes live until you approve that exact version, and the database enforces it.

> **Status: getting ready.** A private version works today. The public one is being prepared, so there is nothing to install yet. [Follow along](#follow-along) to hear when there is.

## How it works

```mermaid
flowchart TD
    idea([You pick a topic]) --> researcher[Researcher<br>finds facts and sources]
    researcher --> quotes{Is each quote<br>on its page?}
    quotes -->|No| bin[Fact is dropped]
    quotes -->|Yes| writer[Writer<br>drafts the post]
    writer --> editor[Editor<br>looks for problems]
    editor -->|Needs work, twice at most| writer
    editor --> you{{You read, change<br>and approve}}
    you -->|Your nod| publisher[Publisher<br>plain code, no AI]
    publisher --> live([Live on your site])
```

You choose every topic, and you have the last word on every post. The agents do the legwork in between.

## Why not just ask the AI nicely?

"Please don't publish without permission" is a sticky note. Nodpress uses locks.

| Promise | What keeps it |
|---|---|
| **AI can't publish** | The agents have their own database login, which can't record an approval or put a post live |
| **You approve exactly what goes live** | An approval belongs to one version. Change a word and it's a new version, which needs a new nod |
| **No quote, no fact** | Every fact needs an exact quote from its source. Code looks for the quote in the text of the page that was opened, and drops the fact if it isn't there |
| **No surprise bills** | A run stops making AI calls once it reaches your spending cap or time limit, and the cost of each call is saved |
| **Quiet when you are** | Nothing runs on a timer to look for work. When you aren't making posts, the agents cost nothing |

A matching quote proves that a page said something, not that the page is right. That's one more reason a person decides.

## What's coming

- [x] A private version that works from idea to live post
- [ ] Close use on real posts, watching quality and cost
- [ ] Observability with [Langfuse](https://langfuse.com): each step an agent takes, with its cost, speed and prompt version
- [ ] Your settings in one folder: name, topics, tone and limits
- [ ] A demo that needs no accounts
- [ ] A guided set-up
- [ ] A choice of AI provider
- [ ] First public release, with a licence

There are no dates yet. Each step lands when it's ready.

## What it's built with

This is what the private version runs on today.

| Part | Built with |
|---|---|
| **Agents** | Python, LangGraph and the Claude API |
| **Private dashboard** | FastAPI and HTMX, in Docker on Google Cloud Run, behind Google sign-in |
| **Database** | Neon Postgres, with plain SQL migrations and a separate limited login for each job |
| **Website** | Astro, as static pages on Cloudflare Workers. Readers don't need JavaScript |
| **Pictures and backups** | Cloudflare R2 |
| **Tests and releases** | GitHub Actions. It runs more than 500 tests, deploys to Google Cloud with no stored Google keys, and restores a fresh backup every week to prove it works |

The dashboard and agents switch off when nobody is using them.

## Follow along

- **Star** the repo to find it again.
- Choose **Watch > Custom > Releases** to hear about the first release and nothing else.
- Have an idea, or a question about how it works? Open an issue.
