# yoDEV Sidebar Links

A Discourse theme component that puts **yoDEV Home** (the marketing site, yodev.dev) and the yoDEV apps — **Workplace**, **worX** and **Mail** — at the top of the community sidebar. Home was added in YOD-762 (2026-10-16): most readers arrive from search and would otherwise never see the marketing site.

It also carried a **yoDEV Decisions** sidebar link and a landing-page banner (YOD-659); both were removed in YOD-737 (2026-10-09), when Decisions stopped being promoted on the community.

## Features

- Adds yoDEV Home, Workplace, worX and Mail links, in that order, pinned above the core Community links
- Works with OIDC authentication (users logged into Discourse arrive already authenticated)
- Configurable URL, title, and icon per link
- The worX and Mail links can be switched off
- The Mail link goes to a different place per visitor (YOD-888, see below)
- Optionally shown to anonymous visitors

## Installation

1. Go to **Admin** → **Customize** → **Components**
2. Click **Install** → **From a git repository**
3. Enter: `https://github.com/yoDEV-dev/discourse-affine-sidebar`
4. Click **Install**
5. Add the component to your active theme

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `affine_url` | `https://workplace.yodev.dev` | URL to your AFFiNE instance |
| `affine_link_title` | `yoDEV Workplace` | Text shown in the sidebar |
| `affine_link_icon` | `cube` | Font Awesome icon name |
| `show_for_anon` | `true` | Show the links to anonymous visitors |
| `home_enabled` | `true` | Show the yoDEV Home link |
| `home_url` | `https://yodev.dev` | URL of the marketing site |
| `home_link_title` | `yoDEV Home` | Text shown in the sidebar |
| `home_link_icon` | `house` | Font Awesome icon name |
| `worx_enabled` | `true` | Show the worX link |
| `worx_url` | `https://worx.yodev.dev` | URL to worX |
| `worx_link_title` | `yoDEV worX` | Text shown in the sidebar |
| `worx_link_icon` | `briefcase` | Font Awesome icon name |
| `mail_enabled` | `true` | Show the yoDEV Mail link |
| `mail_link_title` | `yoDEV Mail` | Text shown in the sidebar |
| `mail_link_icon` | `envelope` | Font Awesome icon name |
| `mail_anon_url` | `https://yodev.dev/mail` | Not logged in: the homepage Mail section |
| `mail_member_url` | `https://yodev.dev/api/auth/start?return=%2Fmail` | Logged in, no mailbox: sign in to yodev.dev, then the address steps |
| `mail_inbox_url` | `https://webmail.yodev.dev` | Logged in and in forum group `mail`: the inbox |

## How It Works

Both links are added with `api.addCommunitySectionLink`, which appends them to the
Community section. Placement is then done in CSS: the section is made a flex column
and each item is given an `order` (`-103` yoDEV Home, `-102` Workplace, `-101` worX, `-100` Mail),
which lifts them above the core links and fixes their order relative to each other.
The token calculator (`yodev-token-calculator-theme`) sits at `-98`, below them.

YOD-659 moved Workplace and worX down from `-100`/`-99`: `order` is an integer, so there
was no slot between worX and the calculator, and renumbering this component's own links
keeps the change inside one repo.

**The links live in one component on purpose.** `order` is what decides position, so
two separate components would each pin themselves and their relative order would come
down to which stylesheet loaded last — a coin flip on every deploy. One component
owning both makes "worX sits below Workplace" a fact rather than a race.

### Where the Mail link goes

`yodev.dev/mail` only knows whether the visitor is signed in to yodev.dev, not to the
forum, so a forum member could be shown "create an account" there. The forum knows both
the login and the member's own groups, so the link is chosen here (YOD-888).

### Icons

Discourse ships a *subset* of Font Awesome and renders nothing at all for an icon
outside it — no error, no fallback, just a missing glyph. The icons this component uses
are therefore declared in `about.json` under `modifiers.svg_icons`, which is the
supported way for a theme to force an icon into the subset. **If you change an icon
setting, add the new name there too.**

### Authentication

When a user clicks a link:

1. If already authenticated via OIDC, they go straight through.
2. If not, the OIDC flow sends them via Discourse login first.

An anonymous visitor clicking through lands on the homepage app selector rather than a
login form. That is deliberate — these hostnames appear on public marketing assets, and
an anonymous arrival is a prospect who should see the product, not a credential prompt.

## Related

- [discourse-oidc-bridge](https://github.com/yoDEV-dev/discourse-oidc-bridge) — OIDC middleware for Discourse SSO

## License

MIT
