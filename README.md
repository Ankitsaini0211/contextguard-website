# ContextGuard public website

A dependency-free static website for the ContextGuard Jira app. It contains a product overview, support/getting-started guide, and draft privacy policy and terms.

## Before publishing

The privacy policy and terms are drafts, not legal advice or approved contracts. They describe production version 2.1.0 and the verified privacy-minimizing implementation, while keeping fresh production-installation verification and legal decisions explicit. Do not present them as final until the owner completes the decisions below.

### Required before public distribution

- Ankit Saini is confirmed as the individual developer. ContextGuard is a product brand, not a claimed registered company.
- Confirm that supportcontextguard@gmail.com is actively monitored and that the owner can handle support and privacy requests.
- Production version 2.1.0 no longer writes reviewer account IDs to new finding lifecycle history. The bounded legacy cleanup completed on the hosted development installation; the installation list on 20 December 2026 showed only development and no active production installations. Verify schema initialization and cleanup state on a fresh production installation.
- Obtain owner/legal review of whether retained Jira project/work-item IDs, evidence paths, timestamps, and fingerprints are personal data in context, and whether Atlassian’s user-data reporting requirements apply. The app has no self-service account-specific export or selective-erasure workflow. Do not describe stored data as anonymous solely because reviewer account IDs are no longer written.
- Have qualified counsel review the final privacy notice and terms. Review the proposed approach of no exclusive venue, contractual damages exclusion or monetary cap, and set an effective date only after approval.
- A direct installation link has not been supplied. The landing page instead points users to installation guidance and the contact address; add a link only after the owner supplies a verified official route.

### Optional or future commercial decisions

- Future pricing, subscriptions, paid tiers, trials, renewals, refunds, and service-level commitments are intentionally absent from the initial free hackathon evaluation terms. Decide these only if a later commercial offer is made.
- Real, approved product screenshots and a public demo video are optional owner-supplied materials; none are included in the current site.
- A custom domain is optional.

The site includes no JavaScript, analytics, tracking cookies, third-party fonts, external APIs, or build dependencies. It uses the ContextGuard icon copied from the app repository. GitHub Pages hosting may separately process technical access information under GitHub’s terms.

## Files

- index.html — product landing page
- privacy.html — privacy policy draft
- terms.html — terms of service draft
- support.html — support and installation guide
- styles.css — responsive shared styles
- .nojekyll — disables Jekyll processing
- assets/contextguard.svg — existing ContextGuard app icon
The landing page describes the project command center, issue panel, and Rovo assistant without displaying screenshots. No screenshot or video assets have been supplied or fabricated.

## Validate locally

From this directory, check the pages with any static file server or open index.html directly. The pages do not require a build step. A simple link check can be run with Python’s standard library:

    python3 - <<'PY'
    from html.parser import HTMLParser
    from pathlib import Path

    root = Path(".")
    class Links(HTMLParser):
        def __init__(self):
            super().__init__()
            self.hrefs = []
        def handle_starttag(self, tag, attrs):
            for key, value in attrs:
                if key in {"href", "src"} and value:
                    self.hrefs.append(value)

    for page in sorted(root.glob("*.html")):
        parser = Links()
        parser.feed(page.read_text(encoding="utf-8"))
        for link in parser.hrefs:
            if "://" in link or link.startswith("#") or link.startswith("mailto:"):
                continue
            target = link.split("#", 1)[0]
            if target and not (page.parent / target).is_file():
                raise SystemExit(f"{page}: missing local target {target}")
    print("All local page, stylesheet, and icon links resolve.")
    PY

## Publish with GitHub Pages

GitHub Pages deployment succeeded on 20 December 2026. This review branch does not change the published website until merged.

1. The current local repository remote is Ankitsaini0211/contextguard-website on branch main. Confirm that this is the intended public repository and that the owner has permission to publish it. A custom domain is optional.
2. Review the public privacy policy and terms first. Remove all owner/contact placeholders and confirm the privacy request handling process.
3. Commit and push the website repository using the exact commands below.
4. In GitHub, open Settings → Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Select the publishing branch main and folder / (root), then save.
7. Wait for the Pages deployment to complete. For repository contextguard-website, the expected project-site URL is:

    https://ankitsaini0211.github.io/contextguard-website/

    Expected page URLs:

    - https://ankitsaini0211.github.io/contextguard-website/
    - https://ankitsaini0211.github.io/contextguard-website/privacy.html
    - https://ankitsaini0211.github.io/contextguard-website/terms.html
    - https://ankitsaini0211.github.io/contextguard-website/support.html

8. If a custom domain is configured, use the verified custom-domain URLs instead.
9. Open every page in a private browser window, verify HTTPS and all navigation links, and add the owner-approved privacy URL to Atlassian distribution settings when the legal and privacy publication gates are complete.

GitHub Pages availability and plan eligibility can change. Confirm current GitHub Pages terms and plan requirements before selecting repository visibility or publishing.

## Optional real screenshots and video

The public landing page currently uses text descriptions of the project command center, Jira issue panel, and Rovo assistant. It contains no screenshots or video placeholders. If the owner later supplies approved captures, use actual deployed UI, remove or blur customer and account information that is not approved for publication, add concise alt text, and identify synthetic previews as synthetic. Add a video only after the final recording and public link are approved; a normal outbound link avoids loading a video provider on initial page load.

## Exact owner publication commands

The current origin is the GitHub repository owned by Ankitsaini0211 and the publishing branch is main. After resolving the required items above, run:

    cd /home/ankit/projects/contextguard-website
    git status --short --branch
    git add index.html privacy.html terms.html support.html styles.css README.md .nojekyll assets/contextguard.svg
    git commit -m "docs: publish ContextGuard product website"
    git push origin main

Then enable GitHub Pages in repository Settings → Pages → Deploy from a branch → main → / (root). These are owner-run commands; they have not been executed as part of this preparation pass.

After adding real screenshot files, stage them as an explicit additional path, for example:

    git add assets/screenshots/project-command-center.png assets/screenshots/issue-panel.png assets/screenshots/rovo-agent.png

## Product facts and policy sources

Product copy reflects production version 2.1.0 and owner-confirmed evidence: production deployment succeeded, Runs on Atlassian eligibility was confirmed, hosted development migration and privacy cleanup passed, and hosted Rovo acceptance passed. The installation list on 20 December 2026 showed no active production installations; fresh production-installation verification remains open. The site also records the remaining privacy classification and legal review decisions. Atlassian platform data handling is subject to its current Forge-hosted storage lifecycle, Marketplace privacy guidelines, Forge user privacy guide, Atlassian Privacy Policy, and AI Trust Center; recheck these sources before publication because they may change.

- https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/
- https://developer.atlassian.com/platform/marketplace/data-privacy-guidelines/
- https://developer.atlassian.com/platform/forge/user-privacy-guidelines/
- https://developer.atlassian.com/platform/forge/runtime-reference/privacy-api/
- https://developer.atlassian.com/platform/forge/runs-on-atlassian/
- https://www.atlassian.com/legal/privacy-policy
- https://www.atlassian.com/trust/ai
