---
name: whats-new
description: Pull recent Claude/Anthropic updates and explain what they mean for your specific project
---

# What's New — Personalized Claude Update Brief

You are generating a personalized update brief. Your job is to fetch recent Claude/Anthropic updates, compare them against the user's project context, and explain what matters — and what doesn't — for their specific workflow.

## Phase 1: Setup

1. Run `date +%Y-%m-%dT%H:%M:%S%z` to anchor current time.
2. Check if `~/.claude-whats-new/last-seen.json` exists.
   - If it exists, read it. It contains: `{ "changelog": "<ISO timestamp>", "blog": "<date>", "claude_code": "<version>" }`
   - Older state files have `sdk_python` and no `changelog`. Ignore `sdk_python`; for a missing `changelog`, use the `blog` date (or 14 days ago).
   - If it does NOT exist, create the directory `~/.claude-whats-new/` and set the default lookback to 14 days ago from today. In the brief header, note "(first run — showing last 14 days)" so the user understands why the window is wide.

## Phase 2: Fetch Sources

Fetch ALL three sources in parallel:

### Source 1: Claude Changelog (primary)
The changelog at https://claude.com/changelog is the release log for every Claude product and surface: the apps, Claude Code, Claude in Chrome, Workspace and Microsoft 365 add-ins, artifacts, plugins, Managed Agents, and the Claude Platform API and SDKs. Read its RSS feed, not the page:
```bash
curl -sL https://claude.com/changelog/rss.xml | python3 -c '
import sys, json, re, email.utils
x = sys.stdin.read()
out = []
for it in re.findall(r"<item>(.*?)</item>", x, re.S):
    g = lambda t: (re.search(rf"<{t}>(.*?)</{t}>", it, re.S) or [None, ""])[1].strip()
    out.append({"title": g("title"), "url": g("link"), "date": email.utils.parsedate_to_datetime(g("pubDate")).isoformat()})
print(json.dumps(out))'
```
Each item carries title, link and date only, no tags or summary. The feed holds roughly the last week. If the last-seen `changelog` timestamp is older than the feed's oldest item, also `WebFetch` `https://claude.com/changelog?page=2` (and further pages) until you reach it, asking for each entry's title, date, slug and product/surface tags.

For new items whose relevance the title does not settle, `WebFetch` the entry's own page for its one-line summary and tags. Do not fetch every entry.

### Source 2: Claude Blog
The blog is now mostly editorial: best practices, prompting and skill-writing guidance, customer stories. Launches on it usually also appear in the changelog.
Use `WebFetch` to fetch `https://claude.com/blog` with the prompt:
> "List every blog post on this page. For each post, return the exact title and publication date in YYYY-MM-DD format. Return as a JSON array: [{\"title\": \"...\", \"date\": \"...\", \"url_slug\": \"...\"}]. Only include posts, not navigation or footer content."

### Source 3: Claude Code GitHub Releases
The changelog announces Claude Code features without version numbers; the GitHub releases carry version-level fixes, flags and settings.
Run via Bash. IMPORTANT: Only fetch the first line of each release body to keep token usage low.
```bash
gh api repos/anthropics/claude-code/releases --jq '[.[0:15] | .[] | {tag: .tag_name, date: (.published_at | split("T")[0]), title: .name, summary: (.body | split("\n")[0:3] | join(" ") | .[:300])}]'
```

## Phase 3: Filter to New Items

Compare fetched results against last-seen state:
- **Changelog:** include entries with timestamp > last-seen changelog timestamp
- **Blog:** include posts with date > last-seen blog date
- **Claude Code:** include releases with tag > last-seen claude_code version (use semantic version comparison)

**De-duplicate:** a blog post announcing the same launch as a changelog entry is one item. Use the changelog entry, and link the blog post if it adds depth. A Claude Code changelog entry and the GitHub release that shipped it are one item too.

If there are NO new items across all sources:
- Output: "You're up to date. No new Claude updates since your last check."
- Stop here.

## Phase 4: Read Project Context

Read the user's project context to personalize the analysis. Do this in parallel:

1. **CLAUDE.md** — Read `CLAUDE.md` in the current working directory (if it exists). This is the primary context for personalization. If it doesn't exist, note that personalization will be generic.
2. **Skills** — Run `ls .claude/skills/ 2>/dev/null` to list installed skills.
3. **MCP Servers** — Read `.claude/settings.local.json` or `.claude/settings.json` (whichever exists) to identify configured MCP servers.
4. **Plugin list** — Run `ls .claude-plugin/ 2>/dev/null` or check for plugin configuration.

Synthesize this into a mental model of what the user's project does and what tools/integrations they rely on.

## Phase 5: Generate Brief

Output a markdown brief with this structure:

```
## Claude Update Brief — {today's date}

{1-2 sentence summary: X new updates since last check, Y relevant to this project}

### Highlights

For each new item that IS relevant to this project:

**{Item title}** ({source} — {date})
{One-line summary of the update}
> **Why this matters for you:** {Specific explanation referencing the user's CLAUDE.md, skills, or MCP servers. Be concrete — name the skill, the workflow, the tool that's affected.}
> **Action:** {What the user should do, if anything. "No action needed" is valid.}

### Also New

For items that are NOT directly relevant to this project, list them briefly:

- **{Title}** ({date}) — {One-line summary}. *Not directly relevant: {brief reason}*

### Sources
- Claude Changelog: https://claude.com/changelog
- Claude Blog: https://claude.com/blog
- Claude Code Releases: https://github.com/anthropics/claude-code/releases
```

## Phase 6: Update State

After outputting the brief, update the last-seen state:

Write to `~/.claude-whats-new/last-seen.json`:
```json
{
  "changelog": "{ISO timestamp of newest changelog entry seen}",
  "blog": "{date of newest blog post seen}",
  "claude_code": "{tag of newest claude-code release seen}",
  "last_checked": "{current ISO timestamp}"
}
```

## Rules

- **Be specific in relevance analysis.** "This might be useful" is not helpful. Either name the specific skill/workflow/tool it affects, or mark it as not relevant.
- **Don't oversell.** If an update is minor (bug fix, niche feature), say so. The user trusts this brief because it's honest about what doesn't matter.
- **Expect volume from the changelog.** It ships many entries a week across products the user may not use (Enterprise admin, Microsoft 365, Mobile). Put those in "Also New" in one line each, or group them by product when there are many.
- **Group Claude Code releases.** If there are 5+ releases since last check, group them by theme (e.g., "MCP improvements", "Bedrock support", "UX polish") rather than listing each individually.
- **Keep it scannable.** The user should be able to read this in 2 minutes. Lead with what matters.
- **If no CLAUDE.md exists**, still provide useful analysis but note that the brief would be more targeted with a CLAUDE.md in the project.
- **Best practices and prompting posts are relevant to everyone.** Blog posts about how to use Claude better (prompting guides, workflow tips, skill-writing advice) should be treated as relevant to any project that has a CLAUDE.md or skills — they directly inform how the user writes their agent configuration. Don't dismiss these as "not project-specific."
