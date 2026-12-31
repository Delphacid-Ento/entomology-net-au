# How to update this website

Every change follows the same loop: **edit a file → commit → push → the site rebuilds in about a minute.**
Only what is pushed to `main` goes live. Live site: https://entomology.net.au/ (test copy: https://delphacid-ento.github.io/entomology-net-au/).

## 1. Open the repo (GitKraken)

File → Open Repo → `/home/nige/sites/entomology-net-au`. Sign in to GitHub when asked.

## 2. Make a change

Edit files with any text editor (VS Code, Kate, etc.). Markdown files are plain text.

| I want to… | Edit this |
|---|---|
| Change homepage text, sections or order | `content/_index.md` |
| Add a news post | Create `content/blog/<short-name>/index.md` (see "Add a news post" below) |
| Edit a research project | `content/projects/<name>/index.md` |
| Add a research project | Copy a project folder, rename it, edit `index.md`. Add `featured.jpg` beside it for the card image. `weight:` sets the order. |
| Edit or add a lab member | `data/authors/<name>.yaml`. Photo goes in `assets/media/authors/<name>.jpg` (square, ~700px). The `user_groups:` field controls which heading they appear under. |
| Move someone to alumni | Delete their `data/authors/` file and add them to `content/alumni/_index.md` |
| Change the menu | `config/_default/menus.yaml` |
| Site name, description, colours | `config/_default/params.yaml` |
| Contact form address | `form_action:` under the `contact-info` block in `content/_index.md` |

### Add a lab member (example)

Create `data/authors/jane-smith.yaml`:

```yaml
schema: hugoblox/author/v1
slug: jane-smith
name:
  display: Jane Smith
role: PhD student
user_groups:
  - PhD Students
weight: 90
bio: |
  One paragraph about Jane.
interests:
  - Dung beetles
```

Then add `assets/media/authors/jane-smith.jpg`. The group name must match one listed in `content/people/_index.md`.

### Add a news post (example)

Create `content/blog/<short-name>/index.md`:

```markdown
---
title: "Title of the post"
date: 2026-12-31
summary: "One sentence shown on the news card."
tags:
  - Dung Beetles
---

Write the post in Markdown. Links look like [text](https://example.com).
```

Put images in the same folder. A file called `featured.jpg` becomes the card and top-of-post image. Show another image in the text with `![description](other-photo.jpg)`. The three newest posts also appear on the homepage. The 18 posts from the old GoDaddy blog are already here, and their old `/f/<name>` addresses redirect to `/blog/<name>/`.

## 3. Commit and push (GitKraken)

1. Changed files appear in the **Unstaged Files** panel. Click **Stage All Changes**.
2. Type a short summary ("Add Jane Smith to lab members") and click **Commit**.
3. Click **Push**.
4. Watch the build: https://github.com/Delphacid-Ento/entomology-net-au/actions. A green tick means it is live. A red cross means the build failed, so click it to see the error. The old site stays up until a build succeeds.

## 4. Undo a mistake

- Not yet pushed: right-click the commit in GitKraken → **Reset** (or **Revert**).
- Already pushed: right-click the commit → **Revert commit**, then push again. History is kept.

## 5. Preview before publishing (optional)

Needs Hugo **extended 0.162.0** (newer versions currently break this theme), Go, Node and pnpm. On this computer they are in `~/.local/bin`, `~/.local/go/bin` and `~/.hermes/tools`.

```bash
cd ~/sites/entomology-net-au
export PATH=$HOME/.local/bin:$HOME/.local/go/bin:$HOME/.hermes/tools/node-26.15.1-linux-x64/bin:$PATH
pnpm install      # first time only
hugo server       # then open http://localhost:1313/
```

## 6. Contact form

The form posts to [Formspree](https://formspree.io) in the background (script: `layouts/_partials/hooks/body-end/formspree-ajax.html`, so visitors stay on the site and see an inline thank-you) (free tier: 50 messages/month). Messages are emailed to the address on the Formspree account.

1. Sign in to Formspree and create a form. You get a URL like `https://formspree.io/f/abcdwxyz`.
2. In `content/_index.md`, under the `contact-info` block, set:
   ```yaml
   show_form: true
   form_action: https://formspree.io/f/abcdwxyz
   ```
3. Commit and push. Test it once from the live site, and confirm the first Formspree verification email.

## 7. Domain and hosting notes

- Hosting is GitHub Pages (free). The domain stays registered at GoDaddy. DNS points to GitHub (`A` records `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`).
- The custom domain is set in the repo under Settings → Pages.
- If a build fails after a long gap, check that `hugoblox.yaml` still pins the Hugo version used above.

## Using this for another site

Copy this repo, change the title and baseURL in `config/_default/hugo.yaml` and `params.yaml`, replace the content, and push it to a new GitHub repo with Pages set to "GitHub Actions".
