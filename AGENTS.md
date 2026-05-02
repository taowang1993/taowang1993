# AGENTS.md

Instructions for regenerating and maintaining this profile README.

## What this repo is

GitHub profile README repo `gitprofile` for Tao Wang (`taowang1993`). Lives at `/Users/max/projects/gitprofile`. Single file: `README.md`. Renders on `https://github.com/taowang1993`.

## Style direction

**Bold personal brand.** Capsule banner, compact HTML table project cards, tokyonight stats, and a green accent.

Brand color: `#6FB950`. Card label background: `#1a1b27`.

## Structure (top-to-bottom)

1. **Banner** — `capsule-render` SVG, name + tagline
2. **Action chips** — GitHub, GitFs, TockDocs, Tocksite (`shields.io` `for-the-badge`)
3. **Who Am I** — 1 paragraph, founder pitch
4. **What I do** — 4 project cards in a 2×2 HTML table
5. **Stats** — project-count badge + 5 `github-profile-summary-cards`
6. **Footer** — one-line brand statement + inline links

## Card template

Public repo cards should use this pattern:

```md
### [Name](https://github.com/taowang1993/<repo>)
One-line pitch. Past period.

![stars](https://img.shields.io/github/stars/taowang1993/<repo>?style=flat&color=6FB950&labelColor=1a1b27) ![stack](https://img.shields.io/badge/<Stack>-<hex>?style=flat&labelColor=1a1b27)
```

For the private Tockbot card, keep the heading unlinked unless a public surface exists. Use a status badge such as `private workspace` instead of a public repo link.

Wrap pairs of cards in `<table><tr><td width="50%" valign="top">…</td><td width="50%" valign="top">…</td></tr></table>`.

## Updating content

### Add or swap a public project card
Replace one `<td>` block in the `What I do` table. Keep the 2-column 2-row grid (4 total cards).

### If Tockbot becomes public
Replace the plain Tockbot card with the public URL and keep the same card layout.

### Refresh the stats section
- Keep the `taowang1993` username in all summary-card URLs.
- Keep the `utcOffset=-7` productive-time setting unless the owner’s timezone changes.
- The `4 projects in motion` badge is intentionally static; update it only if the project count changes.

### Change tagline / banner desc
Edit the `desc=` fragment in the `capsule-render` image URL near the top of the README. URL-encode spaces as `%20`; keep punctuation encoded as needed.

### Change theme
Search-replace `tokyonight` with another supported theme name if you want a different stats look. Use the same theme value across all 5 summary-card URLs.

## External services used

| Service | Purpose | Notes |
|---|---|---|
| `capsule-render.vercel.app` | Header banner SVG | Params: type, color, height, text, desc, animation |
| `img.shields.io` | Action chips and card badges | `for-the-badge` for chips, `flat` for card metadata |
| `github-profile-summary-cards.vercel.app` | 5 stats cards | Theme `tokyonight` |

## Verification checklist before committing

```bash
# All image URLs return 200
grep -oE 'https?://[^"\)]+' README.md | sort -u | while read u; do
  printf '%s -> %s\n' "$u" "$(curl -sIL -o /dev/null -w %{http_code} --max-time 10 "$u")"
done
```

Then open `https://github.com/taowang1993` in a browser and confirm:
- Banner renders with no broken-image icon
- Chips resolve
- All project card titles are readable and the public ones click through
- Stats cards load
- Mobile viewport still stacks the tables cleanly

## Don't do

- Don't add emoji to section headers.
- Don't reintroduce GitHub template boilerplate.
- Don't switch to plain pin cards.
- Don't hardcode raw star counts inside the descriptions.
- Don't link the private Tockbot card to a 404 page.
