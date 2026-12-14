# UXRD brand styles for Bootstrap 5.3

Brand overrides for the Engineering Portal mockups, split into one file per component.
They style Bootstrap's normal classes (`.btn`, `.table`, `.badge`, `.nav-tabs`, ...), so
your existing components and markup stay as they are.

## Condensed version

`uxrd-condensed.css` is the same styling in one file, about a third of the length:
no comments, only the tokens that are used, and the components in build-priority order
(numbered 1-5). Use it instead of `index.css`, not as well as it. The full files
are the reference copy.

## How it's organized

```
uxrd-styles/
  index.css                  <- load this after bootstrap.min.css
  tokens/
    uxrd-tokens.css          <- the ONLY file with raw values (fill these in)
    bootstrap-bridge.css     <- points Bootstrap's --bs-* variables at the tokens
  base.css                   <- headings, eyebrow label, icons, two helpers
  components/                <- one file per component, tokens only
  preview.html               <- every component in its states, for checking
```

Two rules keep the whole app on brand:

1. Raw values (hex colors, font names, pixel sizes) live only in `tokens/uxrd-tokens.css`.
2. Component files only use `var(--uxrd-*)` or Bootstrap's own component variables.
   To restyle one component, edit only its file.

## Step 1: fill in the tokens

Open `tokens/uxrd-tokens.css`. Every color is marked `FILL IN`. The values already
there are the ones used in the mockups, so the app works before you change anything.

- **The `-rgb` variables:** `--uxrd-color-primary-rgb` and the others must be the same
  color written as `R, G, B` (e.g. `205, 28, 47`). Bootstrap uses them for its
  transparency utilities.
- **Text colors:** anything used as text must stay at 4.5:1 contrast or higher on white.
  The tokens file notes each one's current ratio. `--uxrd-color-grey-600` is the lightest
  grey allowed for text.
- **Names that don't match the docs:** I only saw `--uxrd-spacer-3` and
  `--uxrd-font-weight-solid` in the UXRD docs, so the other names follow that pattern
  as a guess. If the docs use different names, rename them in the tokens file and
  search/replace across `components/`.

## Step 2: load it

Load the files globally, after Bootstrap. In `angular.json`:

```json
"styles": [
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "src/styles/uxrd-styles/index.css"
]
```

These are global styles on purpose. Angular's per-component style encapsulation
can't reach Bootstrap classes rendered inside child components without `::ng-deep`.
If your team does use `styleUrls`, keep the tokens and bridge global, and move a
component's file into that component, wrapping its selectors in `:host ::ng-deep`.

## Changing colors

Every color has a job, called a role, and components only use roles. To recolor the app, change role values in
the "COLOR ROLES" block of `tokens/uxrd-tokens.css` (section 1b of `uxrd-condensed.css`). No component
file needs to change.

| Role | Used for |
|---|---|
| `--uxrd-action-*` | Main button (one per screen) |
| `--uxrd-accent*` | Active nav/tab underline, stepper, progress, checked controls, selected card, focus |
| `--uxrd-link*` | Links and text buttons |
| `--uxrd-selected-*` | Selected toggle button, current page number |
| `--uxrd-alert-text` | Overdue dates, "Upcoming", validation messages |
| `--uxrd-danger*` | Delete buttons (`.btn-danger`, `.btn-outline-danger`) |
| `--uxrd-status-{success,warning,info,neutral,danger}-*` | Status badges |
| `--uxrd-type-highlight*` | The outlined Command Media badge |

Status badge classes: `.badge-status-success` (Approved, Active), `-warning` (Pending, On hold),
`-info` (In review, Requested), `-neutral` (Draft, Completed), `-danger` (Rejected). The older names
`-active`, `-hold`, `-requested`, `-done` and `-rejected` still work.

Rules when changing colors:
- Each `-rgb` role must be the same color written as `R, G, B`.
- Text on a background must stay at 4.5:1 contrast or higher.
- Badges always keep their text label. Never rely on color alone.

Two ready-made presets are at the bottom of the tokens file. To try one, add its class to `<html>`:
- `uxrd-preset-calm`: black main buttons and links, with red used only as the accent.
- `uxrd-preset-bootstrap`: Bootstrap's default blue, green, yellow and red for actions and statuses.

To keep a preset, copy its values into the `:root` roles block.

## Component files

| File | Covers | Classes |
|---|---|---|
| navbar.css | Black top bar, red active underline | `.navbar-uxrd`, `.brand-mark` |
| nav-tabs.css | Tabs with red underline | `.nav-tabs`, `.nav-pills` |
| breadcrumb.css | Breadcrumb | `.breadcrumb` |
| pagination.css | Pagination, black current page | `.pagination` |
| section-nav.css | Wizard B / admin side list, completion checks | `.section-nav`, `.check-done`, `.check-todo` |
| buttons.css | Primary, dark, outline, link, close | `.btn-*`, `.btn-close` |
| segmented-toggle.css | Upcoming/Past/All, List/Cards | `.btn-group` + `.btn-check` |
| forms.css | Labels, inputs, selects, checks, switches, invalid | `.form-*`, `.input-group-text` |
| select-card.css | Bulletin type picker cards | `.select-card` |
| filter-chips.css | Removable active-filter chips | `.chip`, `.chip-x` |
| cards.css | Flat cards, linked cards, tile icon | `.card`, `.tile-icon` |
| tables.css | Header, hover, selected, past rows, bulk bar | `.table`, `.row-past`, `.is-selected`, `.table-bulk-bar` |
| list-group.css | Feeds and lists | `.list-group` |
| accordion.css | "Organization" filter group | `.accordion` |
| badges.css | Type, skill, status, inactive | `.badge-type`, `.badge-skill`, `.badge-status-*`, `.badge-inactive` |
| avatar.css | Photo or initials, 32-64px max | `.avatar`, `.avatar-sm/-md/-lg` |
| date-block.css | Session date block, upcoming dot | `.date-block`, `.upcoming-dot` |
| progress.css | Milestone progress | `.progress`, `.progress-bar-muted` |
| stepper.css | Wizard A stepper | `.stepper` |
| offcanvas.css | Profile panel, mobile filter drawer | `.offcanvas`, `.offcanvas-footer` |
| modal.css | Session detail, delete confirm | `.modal` |

Custom classes such as `.chip`, `.avatar`, `.date-block` and `.stepper` aren't part of
Bootstrap. If your component library already has an equivalent, keep yours and copy
the token values from these files instead.

## Checking it

Open `preview.html` in a browser (it loads Bootstrap 5.3.9 from the jsDelivr CDN). It
shows every component in its states: default, hover, active, focus and disabled. Tab
through the page to check focus rings.
