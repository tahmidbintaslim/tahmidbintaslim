# Handover, Dec 2026

This covers the GitHub cleanup of personal repos and the Devsaround and Digital-Iskool orgs. Marion's Kitchen Group and MKClub were left out. No secret values are written here.

## Done

- **Profile README:** rewritten.
- **Repo work:** READMEs, CI/CD, security hardening and ignore rules across the in-scope repos. All of it merged through PRs, and no history was rewritten.
- **Dependabot:** red PRs fixed, and the patch and minor bumps merged. The `ai` package moved from 6 to 7.
- **npm token:** the new token was passed to the Tapas UI session. Neither package has been published yet.
- **Figma:** a design-system file for each project below, each with Light and Dark color variables, number tokens, a Tokens page and a Components page:
  - [Sorbet UI Design System](https://www.figma.com/design/Y4ktAnc5yGZCbkU0RLczJX)
  - [Tapas UI Design System](https://www.figma.com/design/jH2CTwcbGadUh3yEK885mj)
  - [tahmid.space Design System](https://www.figma.com/design/f3UkwiAGKafvYKnUXMBXIt)
  - [SignedScope Design System](https://www.figma.com/design/K1BwSU7ZcvXbeSZ41cuFQq)
  - [Handover board (FigJam)](https://www.figma.com/board/gJMQsqbd7ndHoUbfmUriek)

## Your to-do, in priority order

1. **Revoke the leaked keys.** The repo list is in the private copy of this handover (my-mac-dotfiles / vscode-settings `docs/HANDOVER.md`) and on the Figma board.
2. **Turn on 2FA** for both orgs (Devsaround, Digital-Iskool) and apply the org security settings.
3. **Protect the default branches** (block force-push and deletion). The proxy here refused this, so run it yourself:
   ```bash
   for r in tahmidbintaslim Bongo-AI Simplified-DSA Shikhbo-AI Peace-AI; do gh api -X POST repos/tahmidbintaslim/$r/rulesets --input - <<'JSON'
   {"name":"Protect default branch","target":"branch","enforcement":"active","conditions":{"ref_name":{"include":["~DEFAULT_BRANCH"],"exclude":[]}},"rules":[{"type":"deletion"},{"type":"non_fast_forward"}]}
   JSON
   done
   ```
4. **Add the `NPM_TOKEN` repo secret** to Unicorn-UI (tapas-ui) and sun-ui (sorbet-ui).
5. **Tell the Sorbet UI session** about the npm token. Sending it from here was blocked; it needs a trusted device.
6. **Review the open PRs:** Devsaround#12, Bongo-AI#40, Shikhbo-AI#22, checkout-sentinel#5, promptpay-storefront#17.
7. **Decide on the major bumps:** Shikhbo-AI#15 and #16, shopify-ucp#11 and #12.
8. **Decide on the Peace-AI Flutter upgrade.** It unblocks Peace-AI#16.
9. **Close the stale PRs:** Peace-AI#5, Shikhbo-AI#6, shopify-themes#1, interview-software-angles#1.
10. **Delete the repos you no longer want.** Run `gh auth refresh -s delete_repo` first.
11. **tahmid.space subscribe flow:** set `SUBSCRIBE_SECRET`, `RESEND_SEGMENT_ID` and `RESEND_FROM` in Vercel.
12. **Pick the next build.**

## Blocked or not checked

- **Other sessions' repos:** SignedScope, tahmid.space, Tapas UI, Sorbet UI and Ramadan Planner were reported to those sessions. No PRs were opened from here.
- **Repos the tools couldn't reach:** the renamed repos (tapas-ui, sorbet-ui, SignedScope, claude-code-polyglot) failed on numeric-ID proxy paths, and nextjs-blog-theme and firebase-ai-mvp returned 404.
- **Open security alerts on main:** a few repos still have open alerts; counts are in the private copy.
- **Private repos:** branch protection was not added, because the free plan doesn't allow it.
- **Archived public repos:** skipped.

## Design-system notes

- **Source of truth:** each Figma file was generated read-only from its repo's token files, and the repo stays the source of truth.
  - Sorbet UI: `sun-ui/packages/tokens/src`
  - Tapas UI: `Unicorn-UI/src/app/globals.css`, with oklch values converted to sRGB
  - tahmid.space: `tahmid.github.io/src/styles/tokens.css`
  - SignedScope: `scopelock/public/brand/tokens.css`
- **Starter type scales:** Tapas and SignedScope define no type tokens in code, so their type scales are starter values.
- **tahmid.space:** fluid `clamp()` sizes are shown at their maximum, and the high-contrast themes are not modeled.
