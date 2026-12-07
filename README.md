# Simple R2 Share

![Share page for an example folder: hero with file count and download button, an expandable file tree, and the rendered README](docs/share-page.png)

[[English](README.md) | [正體中文](README.zh.md)]

Read-only folder sharing pages for a public [Cloudflare R2](https://developers.cloudflare.com/r2/) bucket, served by Cloudflare Pages Functions. The folders to share are listed in one rules file at the bucket root, which an admin page behind Cloudflare Access edits as a folder tree. Each shared folder gets a short URL `/s/<token>/` with an expandable file tree, links to the files on the bucket's existing public URL, and the folder's `README.md` rendered underneath. A "Download all" ZIP button is optional. Every page is built from the bucket's current contents on each request, so there is nothing to publish or rebuild when files or rules change.

**Features**

- Server-rendered share pages: no JavaScript of their own; external image requests require an explicit allowlist. The Content-Security-Policy still allows same-origin scripts, so Cloudflare features that inject `/cdn-cgi/scripts/…`, such as Email Address Obfuscation, keep working. Folders use native `<details>`, so they expand and collapse without scripts.
- Allowlist rules file in a `.gitignore`-like syntax (inverted: nothing is shared unless a rule allows it). `!` rules hide folders and files.
- [Admin page](#admin-page) at `/admin/`: browse the bucket's folders, set each one to Inherit, Share, Share + subfolders or Exclude, see what will change before saving, and copy a folder's short URL. Protected by Cloudflare Access and checked again on the server.
- Short URLs without a database: the token is the folder path, obfuscated and Base58-encoded, so it decodes back to the path without any lookup.
- File links and relative README images point straight at the bucket's public URL. Allowed external images load directly from their hosts. Neither is proxied.
- Safe README rendering: raw HTML is shown as text, relative links that leave the share or point at hidden files are disabled, and external images are blocked unless their domains are configured.
- Open Graph metadata for link previews: `og:type`, `og:site_name`, `og:title`, `og:url` and, when the README shows one, `og:image` with its `og:image:alt` from the first visible README image.
- Optional streaming ZIP of a whole share (STORE, no compression), turned off by default.
- One dark "Tactical HUD" theme, self-hosted fonts, readable from 360 px wide.

**Non-goals**

- No uploads, file deletion, user accounts, passwords or download limits. Visitors only read; the admin page can only rewrite the rules file.
- Short URLs are not secret. Anyone can turn a token back into the folder path, and every request is still checked against the rules.
- No access control on the bucket. The share rules only control what this site lists and zips. **Every object stays directly reachable on the bucket's public URL**, including hidden files and the rules file itself, for anyone who knows or guesses the URL. Don't put anything secret in the bucket.

## How it works

```text
GET /s/hxR19djQFNp3SS7mNmos88qd/
  → decode the token to `releases/project-a`   (not Base58, bad UTF-8, `..`, control characters, … → 404)
  → read the rules file from R2   (missing or invalid → nothing is shared)
  → is `releases/project-a` an allowed share root?   no → 404
  → list `releases/project-a/` with R2 list(), following the cursor
  → drop excluded objects, build the tree, render README.md (or .README.md)
  → HTML response (Cache-Control: no-store, strict CSP)
```

| URL | What it does |
| --- | --- |
| `/s/<token>/` | Share page for the bucket folder that the token encodes, for example `/s/hxR19djQFNp3SS7mNmos88qd/` for `releases/project-a`. Copy it from the admin page, or print it with `npm run share-url`. Without the trailing `/` the server responds with a `308` redirect to it. |
| `/api/share-zip?token=<token>` | ZIP of the same share. Gives `404` unless `ENABLE_ZIP_DOWNLOAD` is `"true"`, and also for any share that the page would `404` on or that has no files. The archive is named after the folder (`project-a.zip`). |
| `/admin/` | The [admin page](#admin-page). Only reachable through Cloudflare Access. |
| `/api/admin/rules`, `/api/admin/folders` | The admin page's API. Every request needs a valid Cloudflare Access token, or it gets `403`. |

Every share that doesn't exist, isn't allowed, is excluded, or has an invalid token gets the same `404` page, so a visitor can't tell which reason applied. R2 errors and invalid settings get a generic error page (`500`). The details are only written to the Functions log. Methods other than `GET` and `HEAD` get `405`.

## Requirements

- Node.js 22.12.0 or newer (`engines` in `package.json`) and npm.
- A Cloudflare account. The Workers Free plan works, but read [Limits](#limits-workers-free).
- An R2 bucket that already has a public HTTPS URL: a [custom domain](https://developers.cloudflare.com/r2/buckets/public-buckets/#custom-domains) or the bucket's `r2.dev` URL. This project does not make the bucket public. It only links to that URL.

## Configuration

In production, every setting lives in the Cloudflare dashboard, allowing deployment of this repository without editing any file in it. [`wrangler.toml`](wrangler.toml) is for local development only (see [Dashboard settings](#dashboard-settings)).

| Setting | Required | Meaning |
| --- | --- | --- |
| R2 binding `BUCKET` | yes | The bucket to share from. The binding name must be exactly `BUCKET`. |
| `R2_PUBLIC_BASE_URL` | yes | The bucket's public base URL, such as `https://files.example.com` or `https://pub-….r2.dev`. A value without a scheme, such as `files.example.com`, gets `https://` added, because custom domains and r2.dev always use HTTPS. Any other scheme (`http://` included) is rejected. The URL must not contain credentials, a `?query` or a `#fragment`. A path prefix is allowed (`https://cdn.example.com/bucket`) and trailing slashes are ignored. Object URLs are built as `<base>/<key, each segment percent-encoded>`. If the value is missing or invalid, every request gets the generic error page. |
| `ENABLE_ZIP_DOWNLOAD` | no | Only the exact string `"true"` turns on the "Download all" button and `/api/share-zip`. Any other value (`"TRUE"`, `"1"`, empty) leaves it off. Default `"false"`. |
| `README_IMAGE_DOMAINS` | no | Comma-separated exact DNS hostnames for external Markdown images, e.g. `images.example.com,cdn.example.org`. Whitespace and empty entries are ignored; names are case-insensitive and deduplicated. Empty or unset blocks all external Markdown images. Images must use HTTPS without credentials or a nondefault port. Subdomains are not included automatically. Use bare hostnames, without schemes, ports, paths or wildcards; invalid entries produce the generic configuration error page. The CSP also permits these HTTPS image sources, including images in trusted footer HTML. Visitors contact these hosts directly, so allow only trusted hosts. Redeploy after changing this variable. |
| `SHARE_RULES_KEY` | no | Object key of the rules file, relative to the bucket root. Default `.r2-share-rules` (also used when the value is empty). |
| `FOOTER_HTML` | no | One line of HTML rendered **unescaped** in a `<footer>` on every page, including 404 and error pages. Every page's footer ends with `Powered by Simple R2 Share`, linking to this project; when `FOOTER_HTML` is set, it comes first, followed by ` • `. Empty or unset means only the credit shows. Treat it as code: only the site admin should be able to set it. The page's Content-Security-Policy still applies, so inline `<script>` and scripts from other sites don't run, `<style>` elements and external stylesheets are blocked, fonts load only from this site, and images load only from this site, the `R2_PUBLIC_BASE_URL` origin or HTTPS hosts in `README_IMAGE_DOMAINS`. Inline `style="…"` attributes and ordinary links work. Cloudflare limits a variable to 5 KB. |
| `BRAND_NAME` | no | Text of the brand in the top-left corner, also used as the page title suffix. Plain text, escaped. Default `SIMPLE R2 SHARE` (also used when the value is empty). |
| `BRAND_URL` | no | Link target of the top-left brand, such as `https://example.com/`. Empty or unset means the brand is not a link. |
| `ACCESS_TEAM_DOMAIN` | for the admin page | Your Cloudflare Zero Trust team domain, `<team-name>.cloudflareaccess.com`, optionally prefixed with `https://`. Used to fetch Access signing keys over HTTPS and to check the token issuer. Unset means every admin API request gets `403`. |
| `ACCESS_AUD` | for the admin page | The Application Audience (AUD) tag of the Access application that protects the admin page. Unset means every admin API request gets `403`. |

### Dashboard settings

Open **Workers & Pages**, select the Pages project, then go to **Settings**:

- **Bindings** > **Add** > **R2 bucket**: variable name `BUCKET`, then pick the bucket.
- **Variables and Secrets** > **Add**: add `R2_PUBLIC_BASE_URL` and any optional variables as plain-text variables.
- **Runtime** > **Compatibility date**: `2026-10-23` or later.

Production and Preview deployments have separate settings. Fill in both when preview deployments are enabled, or Preview will get the generic error page. Changes to bindings and variables take effect on the next deployment, so redeploy after editing them.

The committed `wrangler.toml` deliberately has no `pages_build_output_dir` key, so Pages ignores it and the dashboard stays editable ([docs](https://developers.cloudflare.com/pages/functions/wrangler-configuration/#projects-with-existing-wrangler-file)). Don't add that key. Once it's there, the file becomes the project's source of truth and its local placeholder values would be deployed ([docs](https://developers.cloudflare.com/pages/functions/wrangler-configuration/#source-of-truth)).

### Local settings

`wrangler pages dev` reads the binding and `[vars]` from `wrangler.toml`. Leave its placeholder values as they are. Put local overrides in a `.dev.vars` file next to it (git-ignored), for example `ENABLE_ZIP_DOWNLOAD="true"`, or pass them as `--binding KEY=VALUE`.

Changes to R2 objects and to the rules file **do not** need a deployment. The next request sees them.

## Admin page

![Admin page: folder tree with a rule button group per folder, a pending change marked before and after, and the Save bar](docs/admin-page.png)

`/admin/` shows the bucket's folders as a tree, loading one level at a time. Each folder has four rule buttons:

| Button | Rule written | Meaning |
| --- | --- | --- |
| Inherit | none | Decided by the folder's ancestors |
| Share | `folder/` | The folder gets a share page |
| Share + subfolders | `folder/**` | The folder and every subfolder not excluded get share pages |
| Exclude | `!folder/` | The folder and everything in it are hidden |

Changes stay in the browser until you press **SAVE**: the buttons show the saved state, what changes (outlined) and the new state (amber), and the folder icons show the result. The copy button next to a shared folder puts its short URL on the clipboard. The page writes the rules file in a fixed, sorted format; rules it can't show as a button (globs such as `!**/*.tmp`, rules without a trailing `/`) are listed in a warning and **removed on the next save**. If someone saved in the meantime, saving is refused and the page asks you to reload.

Every admin API call checks the Access token on the server, so the admin page only works behind a Cloudflare Access application:

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Applications**, select **Create new application**, then **Self-hosted and private** ([docs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)).
2. Select **Add public hostname** and add these public hostnames and paths for **every hostname that serves the site**: the custom domain, `<project>.pages.dev`, and `*.<project>.pages.dev` for preview deployments. For each hostname, add the paths `admin`, `admin/*` and `api/admin/*`.

   ![Public hostnames of the Access application: the custom domain, the pages.dev domain and its wildcard subdomain, each with three admin paths](docs/access-public-hostnames.webp)

3. Under **Access policies**, select an existing policy or create a new one. Access applications deny everyone by default, so use an **Allow** policy that matches only the people who may edit the rules, for example their emails.
4. Choose the identity providers to enable. If only one is enabled, you can turn on **Apply instant authentication** to skip the Access login page and go straight to that provider.
5. Adjust **Session Duration** if needed, then select **Create**.
6. Back in **Applications**, select **Edit** for the application, then copy the **Application Audience (AUD) Tag** from **Additional settings** ([docs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/#get-your-aud-tag)).
7. Set `ACCESS_TEAM_DOMAIN` (your Zero Trust team domain, `<team-name>.cloudflareaccess.com`, with or without `https://`) and `ACCESS_AUD` in the Pages project's Production and Preview variables, then redeploy.

**Sign out** goes to `/cdn-cgi/access/logout`. The Access identity only decides whether a request may use the site's own R2 binding. It doesn't grant any R2 permission, and the API can only write the rules file.

Without these two variables the admin API answers `403` to everything, which is also what happens under `npm run dev`. Use `npm run share-url -- <folder>` locally to get a share URL.

## Rules file

`.r2-share-rules` (or the configured `SHARE_RULES_KEY`) is one UTF-8 text object at the bucket root, normally maintained with the [admin page](#admin-page). Nothing is shared until a rule allows it. The full syntax below still applies when you write the file by hand, but the admin page removes rules it can't represent the next time it saves.

```gitignore
# Share exactly this folder (with everything below it on one page)
releases/project-a/

# Share project-b, and let each of its subfolders have its own page too
releases/project-b/**

# Hide project-b/private and everything in it, from every page and ZIP
!releases/project-b/private/
```

With this file:

| Share URL of the folder | Result |
| --- | --- |
| `releases/project-a` | Page listing every file under `releases/project-a/`, at any depth |
| `releases/project-a/docs` | `404`. An exact rule doesn't give subfolders their own page. |
| `releases/project-a2` | `404`. Rules compare whole path segments, so `project-a` doesn't match `project-a2`. |
| `releases/project-b` and `releases/project-b/sub` | Pages, without anything under `private/` |
| `releases/project-b/private` | `404` |

**Syntax**

- One pattern per line. Blank lines are ignored. A line starting with `#` is a comment. A leading `!` makes an exclusion rule. Write `\#` or `\!` to match a literal `#` or `!` at the start.
- `\r\n` line endings and a UTF-8 BOM are accepted. Trailing spaces and tabs are dropped unless escaped (`name\ ` keeps one space).
- One leading `/` is allowed and changes nothing, because every pattern is anchored at the bucket root anyway.
- A trailing `/` makes the rule match directories only. A trailing `/**` matches the directory itself and everything below it.
- Inside a path segment: `*` matches any run of characters except `/`, `?` matches one character except `/` (one UTF-16 code unit), `[abc]`, `[a-z]`, and `[!a]` or `[^a]` match one character from a set, and `\x` matches `x` literally. A segment that is exactly `**` matches zero or more whole segments (`a/**/b` matches `a/b`, `a/x/b`, `a/x/y/b`). `a**b` means the same as `a*b`.
- Matching is case-sensitive, and dotfiles are ordinary names. `{a,b}`, extglobs such as `@(x)`, and quotes are taken literally (no brace expansion). POSIX classes such as `[[:digit:]]` are rejected.

**Semantics**

- **Share roots.** A folder can have a page if the last rule that matches it is an allow rule and no ancestor folder is excluded. An exact rule (`dir/`, or `dir` without the slash) allows only that folder. `dir/**` allows the folder and every descendant folder. The bucket root can never be shared.
- **Content.** Inside an allowed share, every object is listed and zipped unless it, or one of its ancestor folders, is excluded. The last matching rule wins, so a later rule overrides an earlier one for the same path.
- **No re-opening.** Once a folder is excluded, nothing below it can be shared or listed again, whatever later rules say.
- **Always hidden.** The rules object itself, and object keys this site can't link safely: keys with empty, `.` or `..` segments, backslashes, or control characters, plus directory-marker keys ending in `/`.
- R2 has no real folders, so a folder appears in the tree only if a visible file lies below it. An allowed share with no visible files shows "No files in this share yet." without a Download button.

**Deliberate differences from `.gitignore`**

1. **Fail closed.** If any line can't be parsed with certainty, the **whole file** is invalid and every share returns `404`. Problems include leading whitespace, control characters, an empty pattern (`!` or `/`), `a//b`, `.` or `..` segments, a dangling `\`, `\/`, unclosed or reversed `[...]`, `/` or POSIX classes or non-BMP characters inside `[...]`, invalid UTF-8, or a file larger than 64 KiB. Skipping one bad line could silently drop an exclusion. The reason (with the line number) goes to the Functions log as `share rules are invalid: line N: …`, never to visitors. A missing rules file also shares nothing.
2. **Every pattern is anchored at the bucket root.** `*.tmp` matches only `.tmp` objects at the root. Write `**/*.tmp` to match at any depth, for example `!**/*.tmp`.
3. **The trailing `/` decides files vs. directories.** With a trailing `/` a rule matches directories only. Without one it matches files and directories of that name. So `!secret` hides a file *or* a folder named `secret`, and `!secret/` only a folder. For share roots, `dir/` and `dir` are the same exact rule. Use `dir/**` to open subfolders too.

Upload or replace the rules file with Wrangler (`--remote` for the real bucket):

```sh
npx wrangler r2 object put <bucket-name>/.r2-share-rules --file ./r2-share-rules.txt --remote
```

## Deploy

Deploying requires no edits to any file in this repository. The project name, the bucket and the variables are all set in the Cloudflare dashboard.

The build (`npm run build`) runs two scripts. `scripts/build-fonts.mjs` downloads the pinned Jim Mono TC web font release from GitHub, checks its SHA-256 (a mismatch fails the build), and writes `public/fonts/` together with Chakra Petch from `@fontsource/chakra-petch`. `scripts/build-admin.mjs` bundles the admin page script into `public/admin/app.js` with esbuild and collects the licenses of the bundled packages into `public/admin/THIRD_PARTY_LICENSES.txt`. These generated files are git-ignored. The Pages Functions in `functions/` are bundled by Pages itself.

### Option A: Git integration

1. Fork this repository to your GitHub account.
2. In the dashboard, go to **Workers & Pages** > **Create application** > **From Git repository** > **Continue with GitHub**.
3. This project uses the Pages workflow: select the small **Continue to Pages** link at the top, then **Import an existing Git repository** and pick your fork.
4. Build settings: framework preset *None*, **build command** `npm run build`, **build output directory** `public`.
5. Save and deploy. This first deployment has no bucket yet, so its share pages show the generic error page.
6. Fill in the [dashboard settings](#dashboard-settings), then go to **Deployments** and retry the latest deployment (or push a commit) so they take effect.

Each push to the production branch redeploys. Other branches get preview deployments that use the Preview settings.

### Option B: Direct upload with Wrangler

```sh
npm ci
npm run build
npx wrangler login
npx wrangler pages project create <project-name> --production-branch master   # first time only
```

Fill in the [dashboard settings](#dashboard-settings) for the new project, then deploy:

```sh
npx wrangler pages deploy public --project-name <project-name>
```

Wrangler prints a warning that `wrangler.toml` has no `pages_build_output_dir` and is used for local development only. That is expected. Add `--branch <name>` to deploy a preview. Note that Cloudflare doesn't let a project switch between Git integration and direct upload later.

### After the first deploy

1. Set up [Cloudflare Access for the admin page](#admin-page), then open `/admin/` and save the first rules. Uploading a rules file with Wrangler (see [Rules file](#rules-file)) works too.
2. Go through the [post-deploy checklist](#post-deploy-checklist).

## Local development

```sh
npm ci
npm run build            # fonts → public/fonts/ (cached in node_modules/.cache/), admin script → public/admin/
npm run dev              # wrangler pages dev → http://localhost:8788
```

`npm run dev` uses a local, simulated R2 bucket stored in `.wrangler/state/`, named after `bucket_name` in `wrangler.toml`. Seed it with `--local`:

```sh
npx wrangler r2 object put <bucket-name>/.r2-share-rules --file ./rules.txt --local
npx wrangler r2 object put <bucket-name>/releases/project-a/README.md --file ./README.md --local
```

Then print the folder's local share URL and open it:

```sh
npm run share-url -- releases/project-a      # → http://localhost:8788/s/hxR19djQFNp3SS7mNmos88qd/
```

File links and README images still point at `R2_PUBLIC_BASE_URL`, because the local bucket isn't served publicly. Use `.dev.vars` to change variables locally (for example `ENABLE_ZIP_DOWNLOAD="true"`). The admin API answers `403` locally because there is no Cloudflare Access; there is deliberately no switch to turn that check off. After a change to `src/admin/`, run `npm run build` again.

Behind an HTTP proxy that Node's `fetch` doesn't pick up, run the build with `NODE_USE_ENV_PROXY=1` (Node ≥ 22.21).

```sh
npm test                 # Vitest
npm run typecheck        # tsc for the Functions and, with DOM types, for the admin page
```

`functions/` holds the thin Pages Functions entry points, `src/` the logic (`rules`, `paths`, `short-url`, `listing`, `readme`, `html`, `zip-stream`, the route handlers, `access` and `admin-api`), `src/admin/` the admin page script, `public/` the static theme and admin page, `scripts/` the build scripts, `test/` the tests and `docs/` the design specs.

## Limits (Workers Free)

The Workers Free plan allows **10 ms of CPU time per request**, 128 MB of memory, and 1,000 subrequests to Cloudflare services such as R2 per request ([limits](https://developers.cloudflare.com/workers/platform/limits/)). Time spent waiting on R2 doesn't count as CPU time.

- **Share pages.** Typical shares (up to about 100 files) render well within the CPU budget. Decoding the token adds little: about 2 ms for the longest folder path R2 allows (measured in Node.js), far less for typical paths. A README larger than 64 KiB is skipped, so the page has no README panel. As a safety net, a share whose listing exceeds 10,000 objects or 100 `list()` pages gets the generic error page, and the site never shows a partial tree. These caps are intentional and final.
- **ZIP downloads** stream STORE entries (no compression) with data descriptors and ZIP64 when needed, and a `Content-Length` computed up front. Memory stays small, but **CRC-32 is computed in JavaScript over every byte**. On the Free plan's 10 ms budget that probably limits a ZIP to a few MB. Past that the download fails partway (it never ends looking complete). **The real limit has to be measured after deployment** (see the checklist). If it's too low, keep `ENABLE_ZIP_DOWNLOAD` off or move to Workers Paid.
- **ZIP subrequests.** One ZIP may plan at most 900 R2 calls (1 for the rules, plus one per `list()` page, plus one per file). A bigger share gets the generic error page before any bytes are sent.
- An object that changes size or disappears between listing and download aborts the ZIP. There is no snapshot across objects.
- R2 allows a file `a` and a folder `a/` side by side. Both go into the ZIP, but such an archive may fail to extract on Windows and with some other tools.

## Post-deploy checklist

1. **Admin access.** Open `https://<site-domain>/admin/` and sign in through Access. Open `https://<project>.pages.dev/api/admin/rules` in a private window: Access should ask you to sign in, and a request without a valid token should never get anything but `403`.
2. **Save and share.** Share a folder in the admin page, save, copy its short URL and open it. Check the tree, sizes, README, and that a file link opens on the R2 public URL.
3. **Conflicts.** Open the admin page in two tabs, save in one, then save in the other. The second tab should show the "changed somewhere else" banner. On the very first save (no rules file yet) do the same, to confirm R2 refuses to create the file twice.
4. **Sign out.** Press **Sign out**, then open `/admin/` again. Access should ask you to sign in again.
5. **404.** Open the short URL of an unlisted folder, a subfolder of an exact rule, and an excluded folder (`npm run share-url -- <folder> https://<site-domain>`). All three should show the same "Share not found" page, and so should any old `/share/…` URL.
6. **Live updates.** Upload a file and change a rule, then reload the share page. The changes show up without a redeploy.
7. **ZIP off/on.** With `ENABLE_ZIP_DOWNLOAD = "false"` there is no "Download all" button and `/api/share-zip?token=…` returns `404`. Set it to `"true"` in the dashboard, redeploy, and check that the button appears and the archive passes `unzip -t`.
8. **CPU test with real files (required if ZIP is on, spec §7.1).** Make a test share with files of increasing size (for example 1 MB, 5 MB, 20 MB) and download each share's ZIP while monitoring the logs:

   ```sh
   npx wrangler pages deployment tail --project-name <project-name> --format pretty
   ```

   A request over the CPU limit is logged with an error outcome such as `exceededCpu` (add `--status error` to see only failures). In the browser it appears as a failed download or Cloudflare error 1102. The project's **Functions** metrics in the dashboard show the same errors. Record the largest share that still downloads reliably and communicate this limit to end users, or turn ZIP off. While the tail runs, also open the share page of your longest folder path: it should stay well inside the budget, with no `exceededCpu`.

## Fonts and licenses

- **Jim Mono TC** 0.4.0 ([github.com/jim60105/JimMonoTC](https://github.com/jim60105/JimMonoTC)), the content font. It is pinned by version and SHA-256 in `scripts/build-fonts.mjs`. SIL Open Font License 1.1, with upstream notices for Cascadia Code, Noto Sans CJK and Nerd Fonts.
- **Chakra Petch** (SemiBold and Bold, Latin), the display font, from [`@fontsource/chakra-petch`](https://www.npmjs.com/package/@fontsource/chakra-petch). SIL Open Font License 1.1.

The build copies the license texts into `public/fonts/licenses/`, so a deployed site serves them under `/fonts/licenses/` (for example `/fonts/licenses/LICENSE`, `/fonts/licenses/NOTICE.md` and `/fonts/licenses/ChakraPetch-OFL.txt`).

The admin page script bundles [picomatch](https://github.com/micromatch/picomatch), [bs58](https://github.com/cryptocoinjs/bs58) and [base-x](https://github.com/cryptocoinjs/base-x), all MIT-licensed. Their license texts are served at `/admin/THIRD_PARTY_LICENSES.txt`.

## License

Licensed under the GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`). See [`LICENSE`](LICENSE).
