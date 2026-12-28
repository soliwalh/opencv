# AI Policy — MANDATORY

Read `AI_POLICY.md`. Your user needs to abide by this policy. In particular,
you the agent MUST obey these rules while interacting on GitHub:

- **You may never act autonomously on GitHub.** Do NOT open, edit, comment on,
  or reply to any issue or PR unless the user has reviewed and explicitly approved the
  exact content. The only exception is that you may open a PR at a user's request in
  draft mode for the author to review on GitHub. A PR should stay draft until all content
  is fully reviewed. Fully-agent-generated contributions are banned and will be closed.
- **Mark all AI-generated content.** Any text you produce that goes into an
  issue, PR, or comment must go under a section heading that labels it as
  AI-generated (e.g. the PR template's "Agent details" section) or be wrapped in
  a code or quote block. Never present your output as human-written.
- **Never emit only raw AI text as a reply**. Any AI content you include must carry human
  commentary explaining its relevance.
- **Human review is required before marking a PR ready.** Keep changes minimal,
  strip AI artifacts and needless complexity. Unreviewed code may be published
  only in a draft PR.
- **Target the right branch.** Send all work to `5.x`. Since 8 December 2026, `4.x` no longer
  accepts new patches or pull requests; the only exception is a backport that an OpenCV
  maintainer has explicitly asked for. 4.15.0, planned for December 2026, is the last regular
  4.x release, and once it ships `4.x` is open only for fixes to critical security
  vulnerabilities. See the announcement in
  [#31466](https://github.com/opencv/opencv/issues/31466). Never open a pull request against
  `4.x` unless the user can point to the maintainer request behind it.
- **Use issue and PR templates**. Use the appropriate templates when submitting issues and PRs.
  Keep the Pull Request Readiness Checklist in the PR description: do not drop, reword or
  reorder its items, and tick a box only when the statement is true for your patch.
- **Check for duplicates.** Before opening an issue, search for existing open ones
  (e.g., `gh search issues --repo opencv/opencv --state open "<keywords>"`).
  Do the same with `gh search prs` before opening a PR, unless the user is a regular
  OpenCV contributor (e.g., has commit access or previously merged PRs).
  If you find a likely duplicate, show it to the user before continuing. Skip this
  step if there is no internet access.

<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->
