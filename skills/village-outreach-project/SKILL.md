---
name: village-outreach-project
description: Run a Village project inside Claude. Turns one outreach goal (hiring, fundraising, sales, partnerships, customer or expert interviews, intros) into a screened shortlist of the right people, the warmest path to each through the user's network, and a drafted ask for every one, using the Village connector's search, enrichment, intro-path and list tools. Use it whenever someone wants to find and reach a group of people for a goal, such as "find 20 seed investors for our climate startup", "build a pipeline of staff backend engineers in Berlin", "who should we pitch at mid-size fintechs", or "start, plan or continue a Village project", even if they never say "project". Not for looking up one known person; the connector does that directly.
---

# Village outreach project

A project turns one goal into the people worth reaching and the warmest way to reach each of them. In the Village app a project also runs the email campaign. Here you do everything up to the ask: plan, search, screen, shortlist, find intro paths, draft. The user sends every message themselves, or hands the saved list to a project in the Village app, which sends from their inbox with follow-ups.

This needs the Village connector. If its tools (`search_people` and the rest) are missing, ask the user to add it. In claude.ai: Settings > Connectors > Add custom connector, URL `https://mcp.village.ai/mcp`. In Claude Code: `claude mcp add --transport http village https://mcp.village.ai/mcp`.

## How a project runs

Brief, plan, pool, screen, shortlist, paths, asks. Two stops need the user's yes: the plan, because it decides what credits are spent on, and the shortlist, because it decides who gets contacted. Between them, keep going without asking. Intro paths cost credits per person, so look them up only after the shortlist yes, for the people the user kept.

### 0. Start

Settle the workspace first, as the connector's instructions ask: the list you save lands in it. Then call `get_current_user` (free). Its name signs every draft, and `is_sync_complete` says whether intro paths can work: they exist only for a synced network. If it is not synced, say so now and plan for direct outreach, or let the user sync first.

Continuing an earlier project? Find its list with `list_lists` (search by name). Its description holds the brief and the criteria, so reuse them instead of asking again. New searches still need the plan's yes. When you need the people already on it (to review them, draft their asks, or leave them out of new results), read it with `get_list` a few at a time, `limit` 5 and then `cursor` for the next page, since each person comes with their whole profile. `add_list_items` reports anyone already on the list as a duplicate; tell the user who was already there.

### 1. Brief

You need five things. Take what the user already said, fill safe defaults, and ask for the rest in one message:

- **Who**: a role and level plus one anchor (sector, company type, or place). Pin vague answers down: "investors" becomes "seed funds investing in climate", "senior engineers" becomes "staff backend engineers, 8+ years". A vague target wastes every credit spent after it.
- **Why**: what the user wants from these people and why they would care. It becomes the reason in every ask.
- **How many**: default a shortlist of 20.
- **Approach**: a warm intro through a mutual connection (the default when the network is synced), direct but naming the mutual, or direct.
- **Names they already have**: a file of people, LinkedIn URLs, or an existing Village list. Use those as the pool and skip the search.

### 2. Plan

Draft it, then show it in plain words (no tool names, no JSON), marking every default you assumed as changeable:

- **1 to 3 searches**, each a role plus one anchor, under 100 characters, with at most one comma. Make each a different cut of the same audience (segment, place, employer type), never a synonym of another. Selling something? Search for its buyers, not for people who sell it. Looking for people who know someone? Search for people who worked at the same companies in the same years.
- **Where to search**: the user's network when the approach is a warm intro, since that is where intro paths exist; everyone otherwise.
- **3 to 5 screening criteria**, each one fact a profile can show (a role held, an employer, years of experience, a skill, a location), under 10 words, marked must-have or nice-to-have.

Criteria are about the work, never the person. Do not screen on, or guess, age, gender, ethnicity, religion, nationality, health or family status. If the user asks for one of these, say plainly that you will not screen on it, and carry on without it.

Say that searching and intro paths use Village credits, then wait for a yes.

### 3. Pool

Run each search with `search_people`: the text in `prompt`, and `scope` always set (`"network"` or `"global"`). A search takes 20 to 60 seconds, so run them one at a time and tell the user which one is running. Merge the results and drop duplicates by LinkedIn URL.

Keep the pool to about 50 to 100 people, because you read every profile yourself in the next step. Screening hundreds is what a project in the Village app does; suggest it when the user wants that scale.

When a search returns few people, tell the user what it actually matched (the response explains it when it carries `plan_disclosure`) and offer a broader cut instead of re-running the same one. Fetch another page with `cursor` only when the user wants a bigger pool.

### 4. Screen

For each person, check each criterion against the profile: met, not met, or unclear, with the fact that decides it ("VP Engineering at Stripe since 2021"). Search results carry the headline, the about text and the most relevant role. When a criterion needs the full history (past employers, tenure), fetch profiles with `enrich_person_bulk`, 10 per call, with `mode` set to `"cached_only"`, which is free. A live fetch (the default mode) costs credits: use it only for finalists, and say so first.

Drop anyone who misses a must-have and rank the rest by criteria met. Never fill a gap with a guess. Unclear is an honest answer, and the user can judge it.

### 5. Shortlist

Show the top people (the number from the brief) in one compact table: name linked to LinkedIn, current role, criteria met, and a one-line reason. Under it, say how many were dropped and why ("31 dropped: 22 not at a Series A to C company, 9 under 5 years"). The user adds and removes people, and their choice is final.

In the same message, say what their yes will save (a new Village list and its title), so one yes covers both. Then:

- `create_list` with type `people`, a title naming the goal, and a description (under 1000 characters) holding the brief, the approach and the criteria. That description is what lets the project continue in a later chat, and it shows in the Village app.
- `add_list_items` with the shortlisted LinkedIn URLs, up to 100 per call.

When continuing a project, add to its list instead of creating a new one.

### 6. Paths

Skip this step for plain direct outreach, and when the network is not synced: paths cost credits and exist only for a synced network. Otherwise call `get_person_paths_bulk` with the shortlist's LinkedIn identifiers: the part after `linkedin.com/in/`, lowercase, up to 100 per call. For an identifier the tool rejects (accents, underscores), call `get_person_paths` with the full URL.

For each person, give the best introducer, the strength label, and why they are connected, in the path's own words (worked together, met, contact). Reorder the shortlist warmest first. People with no path move to direct outreach.

If most people have no path, the user's graph is thin: suggest they add people they know offline with `import_relationships`, then check paths again.

### 7. Asks

Draft one message per person, in shortlist order:

- **Warm intro**: to the introducer. Why this person, why now, one line on the user, and a two or three sentence blurb the introducer can forward as is.
- **Direct naming a mutual**: to the person, with the mutual connection in the first line.
- **Direct**: to the person, with the one specific reason they fit and one clear ask.

Keep each under about 120 words with a single ask. Use only facts from the profile and the path, and never invent shared history. Sign with the user's name.

For deeper personalization of the top few, `get_person_posts` shows recent LinkedIn posts (credits per page, so offer it rather than assume). If the user wants to email people directly, `enrich_person_email_bulk` finds addresses (credits per email found).

You never send anything, and no connector tool can. End the drafts by telling the user two things: they send each message themselves, and if they want Village to send them from their inbox with follow-ups and reply tracking, they can open the list in the Village app and choose Add to project.
