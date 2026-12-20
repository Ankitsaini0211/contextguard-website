# ContextGuard public website

A dependency-free static website for the ContextGuard Jira app. It contains a product overview, support/getting-started guide, and draft privacy policy and terms.

## Before publishing

The privacy policy and terms are drafts, not legal advice or approved contracts. Replace all highlighted owner placeholders and have the documents reviewed before making them public or linking them to an app installation. In particular, provide a monitored public privacy/support address; confirm the legal contracting party, applicable governing law, and liability wording; and establish a practical process for requests concerning stored Atlassian account IDs. Do not publish a placeholder as a final contact or legal clause.

The site includes no JavaScript, analytics, tracking cookies, third-party fonts, external APIs, or build dependencies. It uses the ContextGuard icon copied from the app repository. GitHub Pages hosting may separately process technical access information under GitHub’s terms.

## Files

- index.html — product landing page
- privacy.html — privacy policy draft
- terms.html — terms of service draft
- support.html — support and installation guide
- styles.css — responsive shared styles
- .nojekyll — disables Jekyll processing
- assets/contextguard.svg — existing ContextGuard app icon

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

Publishing is an owner action; preparing these files has not published the website.

1. Create a public GitHub repository named contextguard-website and add these files at its root. A custom domain is optional.
2. Review the public privacy policy and terms first. Remove all owner/contact placeholders and confirm the privacy request handling process.
3. Commit and push the website repository using the owner’s normal GitHub workflow.
4. In GitHub, open Settings → Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Select the publishing branch (commonly main) and folder / (root), then save.
7. Wait for the Pages deployment to complete. For repository contextguard-website, the expected project-site URL is:

    https://<github-owner>.github.io/contextguard-website/

    Expected page URLs:

    - https://<github-owner>.github.io/contextguard-website/
    - https://<github-owner>.github.io/contextguard-website/privacy.html
    - https://<github-owner>.github.io/contextguard-website/terms.html
    - https://<github-owner>.github.io/contextguard-website/support.html

8. Replace <github-owner> with the GitHub account or organization name. If a custom domain is configured, use the verified custom-domain URLs instead.
9. Open every page in a private browser window, verify HTTPS and all navigation links, then add the approved privacy URL to the Atlassian listing/distribution configuration.

GitHub Pages availability and plan eligibility can change. Confirm current GitHub Pages terms and plan requirements before selecting repository visibility or publishing.

## Product facts and policy sources

The wording was checked against the ContextGuard app’s current manifest, snapshot/finding/monitoring storage contracts, and product documentation. Atlassian platform data handling is subject to its current Forge-hosted storage lifecycle, Marketplace privacy guidelines, Forge user privacy guide, Atlassian Privacy Policy, and AI Trust Center. Review the source policies at publication time because they may change.

- https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/
- https://developer.atlassian.com/platform/marketplace/data-privacy-guidelines/
- https://developer.atlassian.com/platform/forge/user-privacy-guidelines/
- https://www.atlassian.com/legal/privacy-policy
- https://www.atlassian.com/trust/ai
