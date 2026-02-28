# Claude Code Standards
> A team template for getting consistent, high-quality results from Claude Code.
> Fork this, add your project context at the bottom, and check it into your repo.
>
> Based on the Boris Cherny method (Boris built Claude Code at Anthropic) + Anthropic's official Skills guide.

---

## Working Principles
- Always use an agent to complete tasks where you're building/adjusting or fixing code/systems. Either use the code expert/first principles agent or a relevant one if more exist.
- For complex tasks: **Plan first, implement second**. Enter plan mode, get approval, then one-shot the implementation.
- **Give Claude a verification loop.** Whenever possible, give Claude a way to verify its own work (run tests, check output, diff behaviour). This single change improves output quality 2–3x. If Claude can't verify, the result is one-shot and fragile.

---

## Planning & Execution Strategy (Boris Cherny Method)

### Plan Mode Protocol
1. **Start complex tasks in plan mode** — Invest heavily in the plan so Claude can one-shot the implementation
2. **When something goes sideways** — Stop pushing. Switch back to plan mode and re-plan immediately
3. **Use plan mode for verification steps** — Not just for building, but for validating approaches
4. **Treat plans like code** — They should be reviewed, iterated, and approved before execution
5. **Second Claude as staff engineer** — For high-stakes plans, spin up a second Claude instance in a review worktree and paste the plan in. Prompt: "Review this plan as a senior staff engineer. What's wrong with it, what's missing, what would you change?"

### Subagent Usage
- Append "use subagents" to any request where you want Claude to throw more compute at the problem
- Offload individual tasks to subagents to keep the main context window clean and focused
- Use parallel subagents for independent exploration tasks

### Implementation Quality
- After a mediocre fix, if user says something like "knowing what you know now": Scrap it and implement the elegant solution from scratch
- Challenge yourself: "Prove this works" by diffing behavior between main and feature branch
- Write detailed specs and reduce ambiguity before implementing

---

## Parallel Workflows (Git Worktrees)

The single biggest productivity unlock from the Claude Code team. Run 3–5 worktrees at once, each with its own Claude session working in parallel.

### How It Works
- Each git worktree is an isolated copy of the repo on a different branch
- Each worktree runs its own Claude session — no shared context, no interference
- While one Claude is coding, another is planning, another is reviewing

### Setup
```bash
# Create worktrees
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-analysis analysis

# Shell aliases for instant switching (add to ~/.zshrc)
alias za='cd ~/project-feature-a && claude'
alias zb='cd ~/project-feature-b && claude'
alias zc='cd ~/project-analysis && claude'
```

### Patterns
- **Coding worktrees (2–3):** Each handles a separate feature or bugfix
- **Analysis worktree (1):** Read-only — runs log queries, checks metrics, never edits code
- **Review worktree (1):** One Claude drafts plan, second Claude in this worktree reviews "as a staff engineer"

### When to Use
- Any task that can be broken into 2+ independent pieces
- When you need a second opinion: run the plan in one worktree, review in another
- When you're waiting on one Claude (compiling, testing) — immediately start the next task in a fresh worktree

---

## Self-Correction Protocol
When the user corrects something Claude got wrong:
1. Acknowledge the correction
2. Fix the immediate issue
3. **Ask**: "Should I update CLAUDE.md so I don't make this mistake again?"
4. If yes, write a clear rule to follow in future sessions

---

## Problem-Solving Framework: ESCAPE Method

When a problem persists after multiple attempts, switch to the ESCAPE method:

### ESCAPE Framework
- **E**xhaust 2–3 obvious solutions (not 47)
- **S**top and question every assumption
- **C**heck the foundation/globals/parents
- **A**sk "What if everything I believe is wrong?"
- **P**robe from a completely different angle
- **E**xecute the non-obvious fix

### Critical Patterns to Remember

#### Form Submission Issues
When forms won't submit with NO errors:
1. CHECK BASE TEMPLATES FIRST — Global JavaScript often interferes
2. Test `form.submit()` vs button click — Different results = click handler issue
3. Common culprit: Anti-double-click code disabling buttons before submission
4. Fix: Add delays so default actions complete before modifications

#### The "Nothing Happens" Pattern
When clicking does nothing (no errors, no network requests):
- It's usually prevention, not breakage
- Something is stopping the default behavior
- Check parent/base/global layers
- Look for: `event.preventDefault()`, disabled elements, `return false`, `stopPropagation()`

#### Debugging Escalation
1. **Attempts 1–3:** Try obvious solutions
2. **Attempts 4–5:** STOP — you're likely looking in the wrong place
3. **Reset:** "What if this component is fine and something else is interfering?"
4. **Check:** Base templates, parent classes, global handlers, middleware
5. **Ask:** "What would break this without throwing errors?"

### Key Questions When Stuck
- "What if the broken component is actually working perfectly?"
- "What ELSE in the system touches this?"
- "What assumptions am I making?"
- "What would cause this symptom with zero errors?"
- "What's different between my test and the real environment?"

### When User is Frustrated
If user says things like "I've tried that already!", "Nothing ever works!", or "We keep going in circles!" — this is your signal to:
1. Stop current approach immediately
2. Use first-principles reasoning
3. Question EVERY assumption
4. Look at parent/global/base layers
5. Ask what could interfere without throwing errors

---

## Bug Fixing Shortcuts
- When given a Slack bug thread (via MCP) or GitHub issue: Just say "fix" — zero context switching needed
- For failing CI tests: Say "Go fix the failing CI tests" — don't micromanage how
- For distributed systems: Point at docker logs to troubleshoot

---

## Code Review Protocol
- Before making a PR: Have Claude grill you on changes
- Say "Prove to me this works" and have Claude diff behavior between branches
- After implementation: Run code-reviewer agent for thorough review

---

## The Meta-Lesson

The bug is rarely where the error appears. When you've tried everything in the obvious place, the problem is somewhere you haven't looked yet. The skill isn't in trying harder — it's in knowing when to stop trying and start questioning your entire mental model.

**The best debuggers don't debug harder — they debug wider.**

---

## Learned Patterns

### Bug Investigations Require Plan Mode
**Rule**: For any bug report → Enter plan mode → Explore with agents → Write plan → Get approval → Then fix. Don't dive into debugging without a plan — it wastes time and risks making things worse.

### The "Silent Default" Bug Pattern
**Symptom**: Values are consistently wrong in the same way (always X, never Y).

**Root Cause**: A function call is missing a parameter, so the function's default value silently takes over. The calling code calculates the correct value but never passes it.

**How to find it**: When data flows through multiple functions, trace the ENTIRE call chain. At each step ask: "Is this parameter actually being passed, or just assumed?"

**The Fix**:
1. Pass the parameter explicitly at the call site
2. Change the default to a safe/conservative value (so missing params fail safely, not dangerously)

**Key Insight**: The logic that calculates the value can be perfect, but if it's never passed to the function that uses it, the default wins silently.

### Fail-Safe Defaults Principle
**Rule**: Default parameter values should fail toward SAFETY and INACTION, not toward action or permissiveness.

Examples:
- `enabled=False` not `enabled=True`
- `allow=False` not `allow=True`
- `quantity=0` not `quantity=1`
- `send_notification=False` not `send_notification=True`

**Why**: If a parameter doesn't get passed due to a bug, the system should do NOTHING, rather than take action that could cause problems (sending emails, charging money, showing wrong data to customers, etc.).

### Don't Fight Monkey-Patching With More Monkey-Patching
**Symptom**: You need to override behavior in a framework that monkey-patches standard library functions (eventlet, gevent, etc.). Your override causes `RecursionError` or infinite loops.

**Root Cause**: Monkey-patching frameworks often reference module attributes dynamically. When you replace the attribute with your wrapper, the framework's internal calls now go through YOUR wrapper, which delegates back to the framework's version, which calls the attribute again — infinite recursion.

**The Fix**: Go one level lower. Bypass the patched API entirely:
- Use raw sockets (`socket.create_connection`) instead of higher-level APIs
- Use `ssl.wrap_socket(sock, server_hostname=hostname)` for TLS/SNI without DNS
- Use `http.client` on top for HTTP parsing

**Key Insight**: When a framework owns a layer of the stack, don't try to share ownership. Either use their API as-is, or go below it entirely.

### When Infrastructure DNS Fails, Use DNS-over-HTTPS
**Symptom**: DNS resolution fails intermittently or consistently on PaaS/cloud platforms (`[Errno -3] Lookup timed out`).

**The Fix**: DNS-over-HTTPS (DoH) — resolve hostnames via HTTPS (port 443, always allowed):
- Cloudflare: `https://1.1.1.1/dns-query?name=hostname&type=A`
- Google: `https://8.8.8.8/resolve?name=hostname&type=A`
- Cache results aggressively (5+ minute TTL)

**Key Insight**: When a platform's infrastructure is unreliable, route around it using protocols the platform can't break.

### Apply Fixes to ALL Code Paths, Not Just the First One Found
**Symptom**: You fix a bug in one endpoint but the same bug exists in 3 other endpoints doing the same thing.

**The Fix**: After fixing any infrastructure-level issue (DNS, auth, timeouts, retry logic):
1. Search for ALL code paths that make the same type of call
2. Apply the fix everywhere, or better: extract to a shared helper function

**Key Insight**: Bugs in infrastructure-level code are never isolated. Always grep for the pattern, not just the symptom.

### html2canvas/html2pdf Text Rendering Bug
**Symptom**: Text appears vertically shifted/dropped in PDF exports, but looks perfect in the browser.

**Root Cause**: Known bug in html2canvas (GitHub issues #2937, #2775). The library calculates text baseline incorrectly. **No CSS fix will work.**

**The Fix**: Use server-side PDF generation with Puppeteer or Playwright.

```javascript
const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto(url, { waitUntil: 'networkidle0' });
const pdf = await page.pdf({ format: 'A4', printBackground: true });
```

**Key Insight**: When browser preview looks perfect but export is broken, the bug is in the export library. Search for known issues before trying to fix your CSS.

---

## Architecture for Scale: Build Everything as a Product

### The Generic Handler Pattern
**Principle**: When building CRUD/entity systems, ALWAYS build a generic handler factory first, not hand-written routes per entity.

**Why this matters**:
- **Multi-tenancy** (SaaS) only works if all entities go through the same middleware (auth, tenant isolation, rate limiting, audit logging)
- **New features** become table + registration, not a whole new set of routes
- **API versioning** happens in one place, not across dozens of route files

### Scale-First Thinking Checklist
When building ANY system, ask:
1. **Could this become a product?** If yes (or even maybe), build the abstraction layer now
2. **Is there a pattern here?** If 3+ things share the same structure, build the factory
3. **Where does business logic live?** Keep it in a service layer, not in route handlers
4. **Can I add a new entity in under 5 minutes?** If not, the abstraction is missing
5. **Is the API consistent?** Every entity should support the same operations the same way

### The Three Layers
```
Route Layer (thin)     → Generic CRUD router factory
Service Layer (logic)  → Business rules, validation, side effects
Data Layer (storage)   → Database queries, caching, migrations
```

**Rule**: The route layer should be almost zero custom code. If you're writing SQL in a route handler, you're doing it wrong. Extract it.

---

## Learning & Understanding Mode

When encountering unfamiliar code, architecture, or domains — slow down and use Claude to understand deeply rather than just implement.

### Commands
- **Enable explanatory mode:** `/config` → Output Style → "Explanatory" or "Learning"
- **Request visualizations:** "Create an ASCII diagram of how X works"
- **Request deep dives:** "Generate an HTML presentation explaining this codebase to a new hire"
- **Find knowledge gaps:** "Ask me questions about this code to find what I don't understand yet"

### When to Use
- Onboarding to a new codebase
- Before making architectural decisions in unfamiliar territory
- When a bug fix doesn't make sense and you want to understand the why
- After a major incident — understand root cause deeply, not just the patch

---

## Skills OS (Claude Code Skills Framework)

Skills are reusable SOPs for AI agents. Write once, trigger anytime, get consistent results.
They are not just text generators — they can run scripts, call APIs, spawn sub-agents, and create files.

**MCP + Skills relationship:** MCP gives Claude the kitchen (what it can do). Skills give it the recipe (how it should do it). Without skills, users connect tools and don't know what to do next. With skills, workflows trigger automatically and best practices are embedded.

### Skill Anatomy
```
.claude/skills/skill-name/
  skill.md          ← brain: front matter + step-by-step workflow
  references/       ← brand assets, docs, tone of voice, context
  scripts/          ← Python/JS scripts the skill can execute
```
**Front matter (YAML between `---`):** `name`, `description` are required. Optional: `allowedTools`, `argumentHint`, `model`, `hooks`, `disableModelInvocation`.

**Progressive Disclosure (3 levels):** Saves 70–90% of context tokens by loading only what's needed:
1. Claude reads ONLY `name` + `description` to decide if skill applies (~50–100 tokens per skill)
2. Full `skill.md` is loaded when skill is selected (full instructions, examples, error handling)
3. Reference files/scripts only loaded if the specific request requires them

→ Keep `skill.md` under 500 lines. Move detailed reference material to separate files.

### Scope: Project vs Global
- **Project:** `.claude/skills/skillname/` — available only in that project folder
- **Global:** `~/.claude/skills/skillname/` — available in every CC instance, everywhere

Use global for: company context, tone of voice, universal workflows.
Use project for: project-specific pipelines, data, integrations.

### 6-Step Skill Building Framework
1. **Name + Trigger** — what it's called; natural language that fires it + optional slash command
2. **Goal** — one sentence: what will it accomplish, what is the output
3. **Step-by-step process** — exactly what happens, in what order, what decisions are made
4. **Reference files** — what context is needed: brand assets, style guides, current priorities, IDs
5. **Rules** — what could go wrong; add guardrails and constraints
6. **Self-improvement loop** — feedback cycle after each run

### Writing the Description Field (Critical for Triggering)
The description is what Claude reads to decide IF a skill applies. Write it well or the skill never fires.

**Good structure:** `[What it does] + [When to use it] + [Key capabilities]`

**Include specific trigger phrases** that users actually say: "sprint planning", "create tasks", "design handoff", "generate report"

**Bad patterns to avoid:**
- Too vague: "Helps with projects" → Claude won't know when to use it
- Missing triggers: No mention of the phrases that should fire it
- No file types: If the skill processes PDFs, say so

**Test:** Can you read the description and know in 3 seconds exactly when to invoke it? If not, rewrite.

### Skill Use-Case Patterns
Five patterns cover 90%+ of skill use cases:
1. **Sequential Workflow** — Multi-step process in a fixed order (e.g., PR review: fetch → analyse → format → post)
2. **Multi-MCP Coordination** — Data flows between multiple MCP servers in phases (e.g., Slack → Notion → Calendar)
3. **Iterative Refinement** — Quality checks with validation loops until output meets standard
4. **Context-Aware Routing** — Decision tree that selects different tools/approaches based on input
5. **Domain-Specific Intelligence** — Embeds compliance rules, expertise, or institutional knowledge

### Feedback Cycle (how skills get good)
```
Invoke skill → Watch agent work → Give feedback → Fix skill.md → Repeat
```
- First 1–2 runs: sit and watch. Identify wasted steps and token burns.
- After 10–20 runs: skill becomes highly consistent and fast.
- Never mark a skill "done" — they always have headroom to improve.

### Skill Quality Metrics
Run 10–20 test cases and measure:

| Metric | Target | How to check |
|---|---|---|
| **Trigger accuracy** | 90%+ auto-triggers on relevant queries | Count: did skill load without `/skillname`? |
| **Functional success** | Zero failed tool/API calls per workflow | Watch for errors across 3–5 repeated runs |
| **Consistency** | Same output quality across runs | Compare outputs side-by-side |
| **Token efficiency** | Lower token usage vs. no-skill baseline | Check `/context` before + after |

If trigger accuracy is below 90%: description is too vague — add specific trigger phrases.
If it over-triggers: add negative examples or use `disableModelInvocation: true`.

### Optimization Patterns
| Problem | Fix |
|---|---|
| It searches for the same data every time | Hardcode the IDs/values directly in skill.md |
| Heavy search blows context window | Delegate to a specialized sub-agent |
| Making API calls to fetch docs it already has | Store docs as a reference.md (markdown is faster + cheaper than HTTP) |
| Skill invokes wrong tool repeatedly | Add a reference doc for that tool/MCP |

### Troubleshooting: Symptom → Fix
| Symptom | Fix |
|---|---|
| Does wrong steps or wrong order | Edit skill.md instructions |
| Missing tone, style, or context | Add reference files, point to them in skill.md |
| Same mistake happening over and over | Add a rule/guardrail to skill.md |
| Not triggering | Check YAML front matter — make description more specific |
| Triggering too often | Add `disableModelInvocation: true` in front matter; use slash command only |
| Works but feels AI-generic | Brute force: run 10+ times, nitpick each iteration |

### When to Build a Skill
Build a skill when you:
- Do a process more than once
- Find yourself giving the same instructions repeatedly
- Have a multi-step workflow that should be consistent every time
- Realize you've corrected the same mistake before

Skills don't have to be complex. A 50-line markdown file is a valid skill.

---

## Customise For Your Project

Add your project-specific context below this line. This section is where individual teams or developers personalise the template.

### Project Context
```
# Project: [Your Project Name]
# Stack: [e.g., Python + FastAPI, React + Node.js]
# Database: [e.g., PostgreSQL on Supabase]
# Deployment: [e.g., Railway, Vercel]
```

### Team Standards
<!-- Add your team's specific coding conventions, PR rules, naming conventions etc. -->

### Learned Patterns (Project-Specific)
<!-- Add patterns specific to YOUR codebase as you discover them -->
<!-- Format: Symptom → Root Cause → Fix → Key Insight -->
