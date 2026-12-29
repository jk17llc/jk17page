# JK17 Solutions Website Project Handoff

## 1. Project Summary

- Company: JK17 Solutions, LLC
- Website: https://jk17solutions.com
- Cloudflare deployment: https://jk17page.jk17llc.workers.dev
- GitHub repository: https://github.com/jk17llc/jk17page
- Production branch: `master`
- Technology: Static HTML, CSS, and JavaScript
- Hosting: Cloudflare Workers & Pages
- Source control: Git and GitHub
- Contact address: jk17llc@gmail.com

The website is responsive and includes a mobile navigation menu, service information, B2B and B2C information, company contact actions, and links that open the visitor's email application.

## 2. Repository Location

The project is stored at:

```text
C:\Users\ksuki\OneDrive\Documents\github\jk17page
```

Important files:

```text
index.html          Main website content and page structure
styles.css          Desktop, tablet, and mobile styling
script.js           Mobile navigation and footer year behavior
CNAME               Custom-domain file retained for GitHub Pages compatibility
README.md           Basic local-preview information
project_handoff.md  Development and deployment handoff documentation
```

Do not place passwords, API keys, build tokens, or private Cloudflare credentials in the repository.

## 3. Recreate the Local Project

If recreating the project from scratch:

1. Create a project folder named `jk17page`.
2. Add `index.html` for the HTML structure.
3. Add `styles.css` for the complete responsive design.
4. Add `script.js` for menu behavior and the dynamic copyright year.
5. Add a `CNAME` file containing only:

```text
jk17solutions.com
```

6. Initialize a Git repository:

```powershell
cd C:\Users\ksuki\OneDrive\Documents\github\jk17page
git init
git branch -M master
git add .
git commit -m "Create JK17 Solutions website"
```

The Git author identity and name can be configured per repository without adding credentials:

```powershell
git config user.name "Developer Name"
git config user.email "developer@example.com"
```

## 4. Preview Locally

Start a local static server from the project folder:

```powershell
cd C:\Users\ksuki\OneDrive\Documents\github\jk17page
python -m http.server 8001 --bind 127.0.0.1
```

Open:

```text
http://127.0.0.1:8001
```

Stop the server with `Ctrl+C`.

To test responsive behavior:

1. Open the site in a browser.
2. Open browser developer tools.
3. Enable responsive or device-emulation mode.
4. Test common widths such as 390 px, 768 px, and 1440 px.

## 5. GitHub Setup

GitHub CLI was used to publish the repository.

Install GitHub CLI:

```powershell
winget install --id GitHub.cli --exact --source winget
```

Authenticate:

```powershell
gh auth login --hostname github.com --git-protocol https --web
```

Create and push the repository:

```powershell
cd C:\Users\ksuki\OneDrive\Documents\github\jk17page
gh repo create jk17page --public --source=. --remote=origin --push
```

The repository should then exist at:

```text
https://github.com/jk17llc/jk17page
```

For subsequent changes:

```powershell
cd C:\Users\ksuki\OneDrive\Documents\github\jk17page
git add .
git commit -m "Describe the website change"
git push
```

## 6. Cloudflare Pages/Workers Deployment

The site was deployed through Cloudflare Workers & Pages.

### Deployment configuration

- Account: Jk17llc@gmail.com's Account
- Project: `jk17page`
- Git provider: GitHub
- Repository: `jk17llc/jk17page`
- Production branch: `master`
- Framework preset: No framework or static site
- Build command: None
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

For a static HTML/CSS/JavaScript project, Cloudflare should receive the repository files directly and not run an application build command.

### Recreate the deployment

1. Sign in to https://dash.cloudflare.com.
2. Open **Workers & Pages**.
3. Select **Create application**.
4. Select **From Git repository**.
5. Choose **Connect GitHub account**.
6. Authorize the Cloudflare Workers and Pages GitHub application.
7. Grant access to `jk17llc/jk17page`.
8. Select `jk17page`.
9. Select `master` as the production branch.
10. Leave the build command blank.
11. Set the root directory to `/`.
12. Deploy or save the application.

Cloudflare displays the generated Worker URL:

```text
https://jk17page.jk17llc.workers.dev
```

Cloudflare triggers a new build after commits are pushed to the production branch.

## 7. Custom Domain Setup

The domain `jk17solutions.com` is registered and managed by Cloudflare.

### Add the domain to the project

1. Open the `jk17page` project in Cloudflare.
2. Open **Domains**.
3. Select **Add Domain**.
4. Select `jk17solutions.com`.
5. Leave the subdomain field blank to connect the root/apex domain.
6. Enable it for **Production**.
7. Select **Add domain**.

Cloudflare creates or updates the required DNS records automatically because the domain is already managed in the same account.

The live domain is:

```text
https://jk17solutions.com
```

## 8. Optional www Subdomain

To support `www.jk17solutions.com`:

1. Open the `jk17page` Domains page.
2. Select **Add Domain**.
3. Select `jk17solutions.com`.
4. Enter `www` as the subdomain.
5. Enable it for Production.
6. Add it.

For a redirect from `www` to the root domain, configure a Cloudflare Redirect Rule or configure the DNS target and redirect in a later hosting setup. The root domain should remain the canonical address.

## 9. Contact and Email Links

The website currently uses email links instead of a visible server-side contact form.

The contact address is:

```text
jk17llc@gmail.com
```

This address is used with `mailto:` links and can be changed in `index.html` by replacing the email address in links such as:

```html
<a href="mailto:jk17llc@gmail.com?subject=Business%20Opportunity">
  Discuss a Business Opportunity
</a>
```

Email addresses should not be placed only as plain text. Hyperlink contact actions to the appropriate `mailto:` URL.

## 10. Brand and Official Name

Use the official company name in visible, metadata, footer, and accessibility text:

```text
JK17 Solutions, LLC
```

Capitalization and punctuation should remain consistent throughout future revisions.

## 11. Deployment Verification

Verify each deployment with:

```powershell
curl.exe -I https://jk17solutions.com
curl.exe -I https://jk17page.jk17llc.workers.dev
```

Expected status:

```text
HTTP/1.1 200 OK
```

Also verify:

- The production title shows `JK17 Solutions, LLC | Digital Strategy & Technology`.
- The email address is not displayed directly.
- Contact actions open an email application.
- The navigation menu works on mobile.
- All service cards are visible on narrow screens.
- No horizontal scrolling is present.
- The footer company name includes `, LLC`.

## 12. DNS and HTTPS Troubleshooting

If the domain does not load:

1. Confirm `jk17solutions.com` is active in the Cloudflare account.
2. Open **DNS** and verify the domain route.
3. Confirm Cloudflare proxying is enabled.
4. Confirm the custom domain is listed under the `jk17page` project Domains tab.
5. Confirm the Cloudflare Worker build status is successful.
6. Open the Workers.dev URL first to isolate DNS problems.
7. Wait for DNS and certificate propagation, which can take from a few minutes to longer.
8. Test with HTTPS rather than HTTP.

If the website returns an old version, wait briefly for Cloudflare caching or purge the cache in Cloudflare.

## 13. Security and Account Access

Never commit or email:

- GitHub authentication tokens
- Cloudflare API tokens
- Cloudflare account passwords
- GitHub passwords
- OAuth client secrets
- SSH private keys

GitHub and Cloudflare authorization should be reviewed periodically under account security and application settings.

If a token or credential is exposed:

1. Revoke it immediately.
2. Rotate or replace it.
3. Remove it from Git history.
4. Review repository and account access logs.
5. Re-authorize applications as needed.

## 14. Future Developer Checklist

- [ ] Clone or update the `jk17page` repository.
- [ ] Edit `index.html`, `styles.css`, and `script.js`.
- [ ] Preserve the mobile responsive breakpoints.
- [ ] Keep `JK17 Solutions, LLC` as the official visible name.
- [ ] Keep email addresses linked through `mailto:` rather than plain visible text.
- [ ] Preview locally.
- [ ] Commit changes to `master`.
- [ ] Push to GitHub.
- [ ] Confirm the Cloudflare build succeeds.
- [ ] Verify https://jk17solutions.com.
- [ ] Verify the Workers.dev fallback URL.
- [ ] Test desktop and mobile layouts.
