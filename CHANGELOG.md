# Changelog

## 1.1.0 — 2026-12-29

- Your agent can now send public web pages to a mumo panel. Give it a link, and the models read the page's text.
- Your agent can now send images to a mumo panel, so you can ask for feedback on a design or a screenshot.
- 3-model panels no longer require selecting the models (Premium-only).
- Answers that failed usually aren't charged, and the instructions now say so.

## 1.0.2 — 2026-12-27

Corrects the data notice, and the sign-in steps for the Desktop app.

- **Your data:** When you connect, mumo asks whether it may use your sessions for Platform Improvement, and the README now says so. You can change your answer any time.
- **Desktop sign-in:** you no longer copy a code. Sign in from the plugin's Accounts tab, and the account reads Connected. The CLI still uses a code.
- **Disconnecting:** the README links to the right settings page and names the Desktop and CLI connections.

## 1.0.1 — 2026-12-26

Clearer instructions for reading the models' reactions and writing prompts.

- The guide to reactions matches what the tools now print: one list, starting with claims that changed a model's view. A changed view can be a narrower claim, not only a reversal.
- When you're diagnosing a problem, the agent is asked to keep what it observed separate from its own theory, so the models judge the evidence.
- In follow-ups, the agent names which models agreed, and on what.
- If a model's safety system declines a request, the agent tells you and does not retry it, rephrase it or send it to another model.
- The skill now says that what the agent sends goes to mumo and to the outside providers that serve the models.
- Recovering a lost session is shorter in the skill, with the steps in `references/operating-notes.md`.
- Removed a note about internal tool names that didn't apply everywhere Antigravity runs.

## 1.0.0 — 2026-12-22

Reasoning levels, and clearer instructions for follow-ups and multi-model questions.

- Each model's default reasoning level is now shown in `list_models`, and mumo Premium users can ask for more or less reasoning, for each model. A choice stays in effect for later rounds until you change it.
- Instructions clarified to reinforce existing behavior:
  - When you want the same model or panel to look again at the same work, the agent is more likely to continue the existing session than start a new one.
  - When you want two or three models to answer the same question, the agent is more likely to create one deliberation than to send separate single-model requests.
  - The agent is more likely to skip mumo for repetitive per-edit or per-item checks.

## 0.12.0 — 2026-12-18

Send the work itself, and keep revisions in one session.

- New skill section, "Send the material being reviewed": the agent puts the question in `prompt` and the actual diff, code, output or document in `reference`, not its own summary of it.
- A follow-up round can carry new or changed material in `reference`, so a review of a revision stays in the same session with the same models. This needs mumo MCP server 1.7.0; until the tool offers the field, the agent pastes the material into `prompt`.
- The agent runs a follow-up round without asking only when you have approved that for mumo. Otherwise it offers one and waits, as before.
- The agent passes the same `application` to `list_models` as to a new round, so the defaults it shows are the ones the round will use.
- The agent leaves `web_search` unset unless you ask for no web search.
- The single-model section now says to use a panel when the decision would benefit from multiple perspectives, matching "When to use".

## 0.11.1 — 2026-12-07

Tighten the offer rule and Marketplace link.

- `rules/AGENTS.md`: clarify that a standing instruction from the user (such as "run a panel without asking") counts as approval, and restrict unsolicited offers to direct conversations with the user (never from a subagent or background run).
- `README.md`: update the Marketplace link to the direct `?plugin=mumo` card URL.

## 0.11.0 — 2026-12-04

Start from your own work.

- The first starter prompt asks the agent for a few things you have discussed, or in the project, that could use another perspective, and sends the one you pick to Claude and GPT. The Postgres or MongoDB example moves to third.
- New `rules/AGENTS.md`: the agent may offer a panel before building from a plan, when you and it are going in circles, when a design keeps growing, or before a change that is hard to undo. It only offers; a round runs when you say so.
- The skill's description also covers "going in circles", "fresh eyes", "what are we missing" and "what should we cut".
- The skill says to run a panel when a decision would benefit from multiple perspectives, and lists a design that keeps growing as a case.
- README: "Run your first panel" replaces the list-models check, and "Using the panel" shows the four lines to say mid-work.

## 0.10.0 — 2026-12-02

The agent reads each round itself.

- The skill no longer tells the agent to hand the wait for a round to a subagent. The agent you are working with calls `wait_for_round` and reads the round: the models' reactions first, then the answers where they matter.
- The skill no longer says a round's web link opens on its reactions. The link opens a panel round on its Takeaway card.

## 0.9.5 — 2026-11-28

- The skill now covers asking a single model as well as running a panel. Its description and "When to use" section say when each fits, and the README's "When to use mumo" section does the same.

## 0.9.4 — 2026-11-28

- Replace the Marketplace `suggestedPrompts` with three round-starting prompts (a cold-start Postgres vs. MongoDB comparison, an open project decision review, and an adversarial architectural-risk challenge).

## 0.9.3 — 2026-11-27

- Marketplace description notes US & Canada availability up front (`US & Canada only.`).

## 0.9.2 — 2026-11-24

Skill notes for mumo MCP server 1.6.0.

- A failed model's line now shows its error code and a short sentence saying what happened, and a response that did not finish normally shows a short state. The skill's notes describe the new lines.
- A compact re-read shows the model and how it ended, without token counts.
- A result that begins `Error: internal_error` means mumo itself failed. The skill tells the agent to say so and not to change the arguments.
- A round's web link appears once, in the header.

## 0.9.1 — 2026-11-24

mumo is in the Antigravity Marketplace. This release rewrites the listing for people who find it there.

- Install leads with the Marketplace: a three-step flow in the Desktop app with no terminal, then `agy plugin install mumo@antigravity-plugins-partners` for the CLI. Installing from this repository still works.
- Requirements: a Google account is enough, and your first sign-in creates your mumo account. mumo is available in the United States and Canada, excluding Quebec.
- New "Your data" section: sessions run through this plugin are used only to answer your request.
- New description and a single-model suggested prompt. A quick single-model example follows the verify step.
- The default panel for a free account has two models; name others to add them.
- Skill setup: signing in again is described for the Desktop app's Accounts tab as well as the CLI, and a region refusal is relayed without a retry.
- Links to the Privacy Policy, Terms of Service and support.

## 0.9.0 — 2026-11-21

Coordinated client release rendered from the mumo-mcp 0.9.0 baseline. It goes with mumo MCP server 1.4.0.

- `wait_for_round` results are text only. The second line is `Action: <value>`, with the same five values as before, and the skill now tells the agent to branch on that line. The third line names the session and round. Under the header, each model that failed, was cut off, hit a cap or was cut short by its provider gets an `Issue:` line.
- New section, "Hand the wait to a subagent". Where the client supports subagents, the agent creates the round itself and has a subagent on the same model wait and read. The subagent hands back the round without the full answers, the points no model reacted to, and a short note on tone. It hands back only a finished round, and says so when it could not read the whole result.
- Refusals start with `Error: <code>`.
- `references/operating-notes.md` and `references/synthesis.md` updated to match.
- Setup notes: the note about Antigravity not showing structured results is gone, since results are text only now. A new note says to use the built-in `self` subagent for a delegated wait, because it is the one that can reach the mumo tools.

## 0.8.0 — 2026-11-21

Initial release. Google Antigravity plugin for mumo's MCP server, rendered from the `mumo-mcp` 0.8.0 baseline.

- `plugin.json` — Antigravity plugin manifest with display metadata, suggested prompts, and icon.
- `mcp_config.json` — Streamable HTTP connection to `https://mumo.chat/api/mcp/oauth` using browser OAuth sign-in (no API key required); marks `create_deliberation`, `ask_a_model`, `wait_for_round`, and `append_round` as eager tools while keeping read and utility tools lazy.
- `skills/mumo/SKILL.md` — canonical deliberation skill with Antigravity sign-in setup, tool registry naming (`mumo_mumo`), and runtime notes covering text-channel responses and large-output file spillover.
- `skills/mumo/playbooks/` — `contested-decision`, `design-review`, `uncertainty-expansion`, `red-team`.
- `skills/mumo/references/` — `reading-reactions`, `writing-reactions`, `model-selection`, `synthesis`, `takeaway`, `operating-notes`.
