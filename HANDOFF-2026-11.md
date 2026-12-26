# Handoff: November 2026 work session

Written 2026-12-26 from the session that ran 2026-11-23 to 2026-11-24. It
records what was done, where each piece lives, what was and was not verified,
and what is still open. `AUDIT-2026-11.md` holds the audit findings in detail;
this file is the wider record and the to-do list.

## State on 2026-12-26

- **Publishing works.** Scheduled builds have succeeded since the fix was
  merged on 2026-11-23 (17:26 UTC was the first published commit since
  2026-10-29). No build-failure issue is open.
- **`maine.gov` is still blocked.** 33 sources on `www.maine.gov` /
  `www1.maine.gov` have returned HTTP 403 on every build since 2026-10-15
  (119 consecutive failures each). They publish their last-good items, marked
  stale. Issue #20 tracks them.
- **One source is degraded:** `fed-meb-opinions` (selectors match nothing).
- **The email Worker is built but not merged or deployed.** It is on branch
  `claude/nice-ptolemy-ion2xj` (one commit ahead of the November `main`), with
  no pull request.

## What was done

| # | Work | Where | Status |
|---|---|---|---|
| 1 | Audit of sources, scripts, workflows, PRs, dependencies | `AUDIT-2026-11.md` | Merged (PR #19) |
| 2 | Staleness no longer blocks publishing | PR #18, landed inside PR #19 | Merged |
| 3 | CI and build fixes (listed below) | `scripts/`, `.github/workflows/` | Merged (PR #19) |
| 4 | Local firm cache with vector search, checks, alerts | `firm/` | Merged (PR #19) |
| 5 | Email-bulletin Worker | `mail/`, `.github/workflows/mail-worker.yml` | On the branch only |
| 6 | Cloudflare KV namespace `maine-feeds-mail` | Cloudflare account | Created, empty |
| 7 | Bitwarden import template for the Worker's setup values | `mail/bitwarden-template.json` | On the branch only |

### Root cause of the outage (items 2 and 3)

On 2026-10-15 every request to `maine.gov` began returning 403. Fourteen days
later the staleness gate in `validate_feeds.py` turned those 33 sources into
build-breaking errors. Validation ran before the commit step, so nothing was
published for 25 days and nothing announced it.

### What PR #19 changed

- A failed build opens one "Feed build is failing" issue and closes it on
  recovery (`health_watch.py --build-outcome`).
- Tests run on push and pull request (`requirements-dev.txt`).
- Job timeout, shallow checkout, Node 24 action majors, rebase-and-retry on
  push; the classifier and corpus export cannot block publishing.
- Maintenance watcher: sandbox `workspace-write`, `contents: write`, CLI
  default model; its report lists broken selectors first and skips hosts that
  refuse the bot.
- Build: control characters stripped; pending page changes confirmed despite
  `304`; blank-page flaps treated as failed fetches and their junk items
  pruned; broken selectors recorded and shown as DEGRADED; feed files of
  retired sources removed; stable `updated` timestamps; hearings feed as a
  nearest-first snapshot; dates never move forward; dedupe across sources
  only; validators kept only after a good parse; `seen` map evicts oldest.
- Classifier: OpenAI backend fail-soft per batch.
- Corpus tools: artifact found by name; documented query corrected.

### The firm cache (item 4)

`firm/firm_cache.py` syncs the published feeds into one SQLite file, verifies
each download against `manifest.json`, and offers keyword, vector and hybrid
search from a CLI, a local web page and a JSON API. `check` exits 0/1/2 for
monitoring; `watch` runs saved searches and reports each new match once.
Setup and scheduling are in `firm/README.md`. It has not been installed
anywhere yet.

### The email Worker (item 5)

`mail/` is a Cloudflare Worker that receives agency list mail, removes
everything that identifies or controls the subscriber, and serves one Atom
feed per list for the build to read as a `native_rss` source. It publishes a
message only when the sender is on that list's allowlist **and** Cloudflare's
own `Authentication-Results` header says `dmarc=pass`. Design, rules and the
setup sequence are in `mail/README.md`.

## Verified, and not

Verified:

- Python suite: 124 tests passing on 3.11 and 3.13 at merge time.
- PR #19's CI ran the first live build of the changes; the first run on
  `main` after merge passed every step, including commit/push, the
  source-health issue, the corpus artifact and the build-failure tracker.
- Worker: 18 tests, typecheck, a clean `npm ci`, a dry-run bundle, and an
  end-to-end run in the local Workers runtime (message in, scrubbed item
  stored, duplicate ignored, feed served with `ETag`). The repository's own
  `parse_native_rss` reads the Worker's feed.

Not verified:

- **The Worker against real mail.** The fixtures were written to resemble
  GovDelivery bulletins; they are not captures. Sender domains, footer text
  and link patterns need confirming on the first real messages.
- **The Worker deployed.** `mail-worker.yml` has never run.
- **The `fastembed` model in `firm/`.** It could not be downloaded in the
  authoring sandbox; only its call signatures were checked.
- **The Codex CLI call in the watcher.** No key is configured, so it has
  never executed.
- **Why `maine.gov` returns 403.** No session could reach the host.
- **The Bitwarden template** parses and is consistent but was never imported.

## Open decisions and next steps

1. **Open a pull request for the branch** (the Worker, its workflow, this
   file). Its CI run is the first test of `mail-worker.yml`. The branch is
   based on November's `main`; it touches only `mail/`, `AGENTS.md`, the new
   workflow and this file, so it should merge cleanly.
2. **Pick a route for the `maine.gov` material.** Options found, in order of
   respecting the state's intent:
   1. Ask the Maine.gov webmaster to allow the identified, robots-honoring
      monitor.
   2. Subscribe to the state's own email lists and republish through the
      Worker (items 5 to 7 exist for this).
   3. Move `ag-opinions` and the Governor's executive orders to the Law and
      Legislative Reference Library's copies on the Legislature's hosts.
   4. Add more DigitalMaine collections (an archive, with deposit lag).
   5. Fetch from the firm's own network, but only if a test from there shows
      the block is on cloud address ranges and not on bots.
   If the block is a deliberate bot policy, set `health_ignore: true` on the
   33 sources. Do not rotate the User-Agent, use the alternate hostnames
   (`www1`, `www11`, `mobile`) or proxy around it.
3. **To deploy the Worker** (see `mail/README.md` for the full sequence):
   - a domain on Cloudflare DNS with Email Routing turned on. Cloudflare has
     no generic receiving domain, and `workers.dev` does not receive mail;
   - a forwarding address verified in Email Routing, set as the Worker secret
     `FORWARD_TO` (never commit it);
   - repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`;
   - one entry per list in `mail/src/lists.json` and `addresses` in
     `mail/wrangler.jsonc`, then subscribe each address and confirm its
     sender domain from the Worker log.
4. **Governor's office URLs.** `gov-executive-orders`, `gov-press-releases`
   and `gov-boards-commissions` point at `/governor/mills/…`. Governor-elect
   Hannah Pingree takes office in January 2027; expect those paths to change.
5. **Sources to prune or repair:** `fed-meb-opinions` (broken, covered by the
   govinfo and CourtListener feeds), `digitalmaine-puc-docs` (nothing since
   2021), `mhrc-decisions` (nothing since 2020), `jb-jury-notices` (daily
   juror call-in notes), `fed-nlrb-news` (confirm the feed URL).
6. **Housekeeping:** PR #9 is already fixed on `main`; PR #8 adds a July
   `HANDOFF.md` that this file supersedes. Merged branches remain on the
   remote.
7. **Dependencies:** major updates exist for `anthropic`, `python-dateutil`
   and `pypdf`; none was taken without a live test.
8. **Known, not fixed** (details in `AUDIT-2026-11.md`): duplicate items when
   an upstream URL changes; date-only items stamped midnight UTC; hearing
   times labelled UTC in RSS/JSON; completed digest days can change.
9. **Not built:** an alert when an email list goes quiet (`/health` on the
   Worker reports it, nothing polls it); a mail importer for the firm cache.

## Outside the repository

| Thing | Detail |
|---|---|
| Cloudflare KV namespace | `maine-feeds-mail`, id `6c1904753b474d889ebc927ed3f923ea`, bound as `MAIL` in `mail/wrangler.jsonc`. Empty. Delete it if the Worker is abandoned. |
| Cloudflare account, as seen 2026-11-24 | No Workers, no other KV, R2 not enabled. |
| GitHub issue #20 | Source-health tracker, maintained by the build. |
| Cloudflare connector used | "Cloudflare Developer Platform". It can create storage and read Workers, but cannot deploy, configure Email Routing or set secrets, and reports itself deprecated in favor of Cloudflare's API MCP server. |

## Answers worth keeping

- **GitHub has no inbound email for a repository.** Mail cannot be turned
  into issues or pull requests without a third-party service.
- **Cloudflare Email Routing needs your own domain on Cloudflare DNS.**
  Routing rules to a Worker can be declared in `wrangler.jsonc` (`addresses`)
  and are created on deploy. Turning Email Routing on for the domain,
  verifying the forwarding address and creating the API token are dashboard
  steps.
- **Refusing a message in an Email Worker is a permanent bounce.** List
  software drops addresses that bounce, so the Worker forwards doubtful mail
  from an allowlisted sender instead of refusing it.
- **A shared Claude artifact that asks Claude spends the viewer's own Claude
  usage.** Signed-out visitors cannot use that feature, and the author cannot
  pay for or cap it. A public, author-paid assistant needs its own backend
  holding the API key, with rate limits and a spend cap.

## Picking this up again

```bash
git fetch origin claude/nice-ptolemy-ion2xj && git checkout claude/nice-ptolemy-ion2xj
```

```bash
pip install -r requirements-dev.txt && python -m pytest -q
```

```bash
cd mail && npm ci && npm test && npm run typecheck
```
