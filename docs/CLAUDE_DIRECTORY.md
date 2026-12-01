# Claude directory: ergora-specialists submission notes

Prepared 30 Nov 2026 from the live docs (code.claude.com plugins reference, claude.com/docs/plugins/submit and pre-submission checklist, claude.com/docs/connectors/building/submission and review-criteria, the Anthropic Software Directory Policy). Nothing has been submitted or pushed.

## What is in this branch

- `plugin/`: the plugin bundle.
  - `.claude-plugin/plugin.json`: manifest with the directory listing fields (icon, documentation, support, privacy and terms URLs).
  - `.mcp.json`: the remote server (`type: http`, `https://mcp.ergora.app/mcp`).
  - `skills/ergora-business-question`, `skills/ergora-research-brief`, `skills/ergora-free-limits`.
  - `README.md` (shown as the listing description), `LICENSE` (MIT), `logo.png` (512x512 transparent PNG from the ergora.app master logo).
- `.claude-plugin/marketplace.json` at the repo root, so `/plugin marketplace add ergoracloud/ergora-specialists` also works.

Checks done: `claude plugin validate` passes once the listing fields are removed. The CLI on the Mac (2.1.72) predates those fields and rejects them; the current docs list them, so update Claude Code and run it again. Live `tools/list`: 19 tools, each with `title` and `readOnlyHint: true`. No em or en dashes. README is 424 words outside code blocks (minimum 40).

## Gaps to close before submitting

Status 1 Dec 2026 (Tom's decisions): 1, 2, 3 and 4 are fixed in this branch (Worker 0.4.4, not deployed). Hosted Claude traffic now gets 1,000 queries a day shared and 20 a day per email, inside the 2,500 cap. 6 is drafted in ergora-app branch `docs/privacy-specialists` (not pushed). 5 (DNS) is on hold.

Blocking or likely to fail review:

1. **Promotional text in tool responses.** On every limit error the server appends "Ergora runs all 17 of these specialists as full AI agents with unlimited use: https://ergora.app" (`worker/src/errors.ts`, `upgradeLine`), and two other errors say "or use the full specialists in Ergora". Policy 4.C bars software that serves promotional content, and review rejects descriptions that promote products. "Unlimited use" is also no longer true: Ergora is sold as credit plans. The repo README's top line repeats it. Fix: drop the upgrade line and the "use Ergora" tails; keep the attribution line on results.
2. **The `email` argument tells Claude to ask for the user's email.** The schema says "Ask the user once, then pass it on every call." Policy 1.E says to collect only the data the tool needs, and descriptions must not steer Claude's behaviour. Fix: "Optional. Only if the user offers it: gives them their own daily allowance."
3. **The `subscribe` argument is a marketing opt-in on a read-only tool.** It does nothing today (`LOOPS_CONFIRM_TEMPLATE_ID` is empty), but it is in the schema and the tools are annotated read-only. Fix: remove `subscribe` from the MCP tool schema (keep it on `/query` if wanted).
4. **Free limits for Claude users are much lower than advertised.** claude.ai traffic comes from Anthropic's egress range (`POOLED_CIDRS 160.79.104.0/21`). There it gets 60 anonymous queries a day shared by every Claude user, and 10 a day per email, because emails can never be confirmed while the Loops template is empty. "5 a day anonymous, 30 with an email" holds only for local clients. A listing would exhaust the shared 60 quickly. The skills and README in this branch describe the real behaviour. Decide one of: raise the pool limits (the global cap is 2,500 a day, $0 on Workers Free, with Vectorize at about 66,000 queries a month); set up the Loops confirm template so emails can reach 30; or add OAuth for real per-user limits (bigger job).
5. **Server domain.** Review says "The MCP server domain should match your service", and a Verified listing needs a proven domain. Staged 1 Dec: ergora.app DNS moved to Cloudflare (zone a28639fd, records DNS-only). `wrangler.toml` adds the Workers custom domain `mcp.ergora.app` and sets `PUBLIC_BASE_URL`; `.mcp.json`, `server.json`, the READMEs and `mcp/` clients point at `https://mcp.ergora.app/mcp`. `workers_dev` stays on so existing installs keep working. Goes live on the next Worker deploy (needs Tom's OK), once the zone is Active; Wrangler then creates the proxied `mcp` record itself. Apex and www stay DNS-only. After deploy, move the KVM2 uptime probe to the new URL (RUNBOOK section 8).
6. **Privacy policy does not cover this server.** ergora.app/privacy has no section on Ergora Specialists: IP and network counters, optional email, 24-hour answer cache, 60-day deletion, Cloudflare as processor. The directory requires a policy "explaining data collection, usage, and retention". Add a short section on ergora.app.

Smaller:

7. **Support contact.** The plugin uses GitHub issues (enabled, repo public). The connector form also wants a support contact. Use a monitored address (the site uses ops@ergora.cloud) or add a support@ alias.
8. **Public documentation.** Needed by the publish date. The repo README works; also give the listing URL (`documentationUrl` points at `plugin/` on GitHub, which exists only after the push).
9. **Three example prompts and testing.** The policy asks for at least three working prompts (four are in the README). The connector form asks you to confirm every tool was run through MCP Inspector or as a custom connector in Claude.
10. **MCP protocol versions.** The server offers up to `2025-06-18`. That is fine today; add the newest spec version when convenient.
11. **Icon spec.** Neither the docs nor the checklist give dimensions; 512x512 PNG with transparency is a safe default. The connector form asks for its own icon upload: use the same file.

## What Tom does to submit (after approving the push)

1. Approve and push this branch, merge it to main (the repo is public, so the plugin goes public on merge).
2. Fix gaps 1 to 6 (1 to 3 are small Worker changes; 4 is a decision; 5 is the DNS move; 6 is a privacy page edit).
3. Signed in to claude.ai on a paid plan, connect GitHub (Settings).
4. Go to https://claude.ai/directory/manage:
   - First **MCP connector**: the server URL, no authentication, name "Ergora Specialists", one-liner up to 200 characters, description up to 2,000, 1 to 5 categories (business, marketing, research), documentation URL, privacy policy URL, support contact, icon, URL slug (permanent: `ergora-specialists`), use cases with the example prompts, data handling answers from the README, then the seven acknowledgements.
   - Then **Plugin bundle**: pick `ergoracloud/ergora-specialists`, the `plugin/` folder, check the listing details it reads from `plugin.json` and the README, answer data handling (personal data: optional email; sent only to the declared connector; retention 60 days after last use; not aimed at under-18s), a contact email, the four acknowledgements, submit.
5. A person reviews new listings. Escalations: mcp-review@anthropic.com.
