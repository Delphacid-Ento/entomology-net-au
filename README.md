# entomology.net.au

See [HOW-TO-UPDATE.md](HOW-TO-UPDATE.md) for the edit, commit and push routine.

Website for the Entomology Lab at Southern Cross University. Built with [Hugo](https://gohugo.io/) and the [Hugo Blox](https://hugoblox.com/) academic kit. Pushing to `main` builds and publishes it to GitHub Pages.

## Where things live

| To change | Edit |
|---|---|
| Homepage sections | `content/_index.md` |
| A research project | `content/projects/<name>/index.md` (add `featured.jpg` beside it for the card image) |
| A lab member | `data/authors/<name>.yaml`, photo at `assets/media/authors/<name>.jpg` |
| Alumni | `content/alumni/_index.md` |
| Menu | `config/_default/menus.yaml` |
| Site name, colours, SEO | `config/_default/params.yaml` |

## Local preview

Needs Hugo extended **0.162.0** (pinned in `hugoblox.yaml`), Go, and Node with pnpm.

```bash
pnpm install
hugo server
```
