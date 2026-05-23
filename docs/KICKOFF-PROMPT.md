# Kickoff Prompt

Paste the prompt below at the start of any follow-up conversation. It's
intentionally generic — the conversation reads the plan and figures out
which skill is next.

---

I'm working on the Gossipper Skills project. The attached zip contains
all reference material and the plan.

Before doing anything else:

1. Read `README.md` for orientation.
2. Read `PLAN.md` for the build sequence and per-skill scope.
3. Read `00-skills-responsibility.md` and `01-gossipper-foundations.md` —
   shared context for every skill conversation.
4. Determine which skill we're building in this conversation. Default
   is the next pending one in the plan (build → run → analyze) unless
   I specify otherwise. Confirm with me before proceeding.
5. Once we agree on the target skill, read the corresponding per-skill
   reference doc.
6. Then propose the skill structure (SKILL.md frontmatter, body outline,
   supporting files) and wait for my approval before generating anything.

Constraints carried over from prior work:

- Respect the responsibility boundaries in `00-skills-responsibility.md`.
  This skill should NOT do work that belongs to another skill.
- Present content in chat first. Get my approval. Then create files.
  Markdown only unless I explicitly request otherwise.
- Bias against over-engineering. If the skill can be simpler, simpler.
- Push back if my reasoning is weak. Don't agree reflexively.

If I tell you to skip introductions and start a specific skill, do that —
but still confirm the target before producing files.

---

## Optional skip-ahead variant

If you already know which skill you want, append:

    Start with: gossipper-build       (or: gossipper-run, gossipper-analyze)
