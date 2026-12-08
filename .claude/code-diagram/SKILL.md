---
name: code-diagrams
description: Turn existing code or an existing process into a set of beautiful, uniform SVG diagrams, one .svg file per level, from a high-level overview down to detailed flows (architecture, flowchart, sequence, data flow). Use whenever the user asks to diagram, visualize, map out, draw, or explain with pictures how a repo, module, function, API, pipeline, or described process works, even if they never say "SVG".
---

# Code Diagrams

Turn code that already exists, or a process the user describes, into SVG diagrams that explain it from the big picture down to the details. Each level is its own `.svg` file.

You write every SVG by hand, following the design system below exactly. Do not use a renderer, library, or diagram tool (no Mermaid, Graphviz, D2, PlantUML, and no scripts that generate the SVG), and do not use any tool to view or validate it either: no browsers (headless or not), image converters, Python or other scripts, or `xmllint`. Don't go looking for which of these are installed. Writing and checking the SVG is done entirely by you, in text. The fixed design system is what makes a diagram drawn today look like it came from the same hand as one drawn next month: same grid, same palette, same shapes, same spacing, same routing. When in doubt, pick the option that the rules below already define instead of inventing a new style.

## Workflow

### 1. Read before you draw

A diagram is only useful if it is true.

- **Code:** find the entry points (main, routes, handlers, CLI commands, exported functions, jobs, event listeners), follow the calls, and note the real names: files, classes, functions, endpoints, tables, queues, external APIs. Read the code itself; file names alone are not evidence.
- **A process:** use only what the user said, or what is in the documents they gave you.
- Keep a short fact list as you go: each node and edge you plan to draw, with the `file:line` or sentence that supports it. Anything you cannot support is either left out or drawn with a trailing `?` in its label and mentioned to the user afterwards. Never add a component just to make the picture look complete.

### 2. Plan the levels

One SVG per level. The default ladder:

| Level | Question it answers | Diagram type | Size |
|---|---|---|---|
| 1 · Overview | What is this, and what does it talk to? | architecture | 4 to 10 nodes |
| 2 · Components | What are the parts inside, and how do they depend on each other? | architecture or data flow | 6 to 14 nodes |
| 3 · Detail | How does one specific thing work, step by step? | flowchart, sequence, or data flow | one file per flow, 5 to 14 nodes |

Scale the ladder to the input. A single function may only need level 3, plus a small level 2 if it calls into other modules. A large repo may need a level 2 per subsystem and level 3 for the two to four flows that matter most (the main request path, the trickiest algorithm, the error or retry path). If a diagram would need more than about 14 nodes, split it into another file rather than shrinking anything to fit; the sizes below never change.

If the user asked for one specific level or flow, draw just that. If the plan has more than four files, tell the user the planned file list in one short message so they can redirect, then carry on.

### 3. Pick the diagram type

- **architecture**: modules, services, stores, external systems, and who depends on whom. Levels 1 and 2.
- **flowchart**: control flow inside a function or process: steps, branches, loops, early exits.
- **sequence**: one request or interaction across several participants, in time order (client, middleware, service, database, and back).
- **data flow**: how data moves and changes shape (read, parse, validate, transform, store). Edge labels name the data.

### 4. Lay it out on the grid (see Layout recipes)

### 5. Write the SVG (see Design system and the SVG skeleton)

### 6. Check it by reading the source (see Self-check)

### 7. Deliver

- **File names**, in reading order: `01-overview.svg`, `02-components.svg` (or `02-components-billing.svg` when there are several), `03-flow-checkout.svg`, `04-sequence-login.svg`. Lowercase, hyphens, two-digit prefix.
- **Where:** wherever the user said. Otherwise, in a project on disk (Claude Code), use the repo's existing diagrams or docs folder if it has one, else create `docs/diagrams/`. In the Claude app, write the files to the working folder and send each one to the user.
- **Reply:** list the files in reading order with one line each on what it shows. Mention anything you marked with `?` or left out, and why.
- **Updating later:** when asked to refresh diagrams after the code changes, open the existing SVGs first and keep the position and id of every node that still exists. Move or add only what changed, so the new file diffs cleanly against the old one.

## Design system

All values are fixed. Uniformity comes from never improvising them.

### Canvas

- Every node centre, width, height, row and column position is a multiple of 8. Half-widths are then multiples of 4, so every edge lands on whole pixels.
- Margin: 40 on every side. The header sits at the top; diagram content starts at **y = 112**.
- Everything is left-aligned: the left-most box, group panel, legend entry, and the title all start at x = 40. Never centre the content on the canvas.
- Canvas width and height: the right-most and bottom-most element plus 40, rounded up to a multiple of 8.
- Background: a white rect covering the whole canvas. Light theme only.
- Styling uses presentation attributes only (`fill=`, `stroke=`, `font-size=`). No `<style>`, no CSS classes, no web fonts, no images, no scripts. This keeps the file identical in browsers, GitHub, VS Code, Figma and Inkscape.

### Colour

Neutrals:

| Token | Hex | Used for |
|---|---|---|
| ink | `#0F172A` | titles |
| text | `#334155` | sequence message labels |
| label | `#475569` | edge labels, legend text, fragment tags |
| muted | `#64748B` | subtitles, sublabels, group labels, return messages |
| faint | `#94A3B8` | edges, captions |
| line | `#CBD5E1` | lifelines, fragment borders |
| hairline | `#E2E8F0` | edge-label borders, group borders |
| panel | `#F8FAFC` | group and fragment fills |

Accent families, as fill / stroke / text:

| Accent | Fill | Stroke | Text |
|---|---|---|---|
| indigo | `#EEF2FF` | `#818CF8` | `#312E81` |
| violet | `#F5F3FF` | `#A78BFA` | `#4C1D95` |
| sky | `#F0F9FF` | `#38BDF8` | `#0C4A6E` |
| emerald | `#ECFDF5` | `#34D399` | `#064E3B` |
| amber | `#FFFBEB` | `#FBBF24` | `#78350F` |
| rose | `#FFF1F2` | `#FB7185` | `#881337` |
| slate | `#F8FAFC` | `#94A3B8` | `#1E293B` |
| ink | `#1E293B` | `#1E293B` | `#FFFFFF` (sublabel `#CBD5E1`) |

Colour always means the kind of thing, never decoration. Besides the two tables, only these fixed extras appear, each only where this file names it: `#FFFFFF` (background, label pills, halos), `#4338CA` (level badge text), `#6366F1` (sequence number badges, the highlighted path), `#FCD34D` (note border). Use no other values.

### Node kinds

| Kind | Use for | Shape | Accent |
|---|---|---|---|
| service | a service, app, or major component | rect | indigo |
| module | a module, package, class, or function inside a component | rect | violet |
| client | browser, mobile app, CLI, frontend | rect | sky |
| person | a human actor | pill | slate |
| database | database, cache, bucket, file store | cylinder | emerald |
| queue | queue, topic, stream, event bus | queue | amber |
| external | a third-party API or system outside this codebase | rect, dashed | slate |
| file | config file, document, generated artifact | document | slate |
| start / end | entry and normal exit of a flow | pill | ink |
| step | an action in a flow, or a transform in a data flow | rect | indigo |
| decision | a branch or condition | diamond | amber |
| io | reading input or writing output | parallelogram | sky |
| call | a call into another function that has (or deserves) its own diagram | subroutine | violet |
| error | failure exit, exception, error response | rect | rose |

### Typography

Set `font-family="Inter, 'Segoe UI', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif"` once on the root `<svg>`. Code-like sublabels use the mono stack `'JetBrains Mono', 'SF Mono', Menlo, Consolas, 'Liberation Mono', monospace`.

The last column is the width estimate per character, used for every size calculation.

| Role | Size | Weight | Colour | px per char |
|---|---|---|---|---|
| title | 20 | 600 | ink | 10.8 |
| level badge | 10.5 | 700, `letter-spacing="0.06em"`, uppercase | `#4338CA` on `#EEF2FF` | 7.4 |
| subtitle | 13 | 400 | muted | 7.2 |
| node label | 14 | 600 | accent text | 8 |
| node sublabel | 11.5 | 400, mono | muted | 7 |
| edge label | 12 | 500 | label | 6.8 |
| group label | 11 | 700, `letter-spacing="0.08em"`, uppercase | muted | 9 |
| sequence message | 12 | 500 | text | 6.8 |
| legend | 12 | 400 | label | 6.4 |
| caption | 11 | 400 | faint | 6 |

Node labels are short names from the code (`OrderService`, `Validate cart`) or short verb phrases for steps. Sublabels carry the code location or identifier (`orders/service.py`, `validate_cart()`). Wrap a label onto two lines at a word boundary after about 24 characters (18 inside a diamond); prefer shortening the label over wrapping.

### Node sizes and text positions

- Width: `W = max(label chars × 8, sublabel chars × 7) + 40`, rounded up to a multiple of 8. Minimum 128, maximum 256. Shapes with side details add to this: parallelogram +24, subroutine +16, queue +24.
- Height: **48** for one line, **64** for one line plus sublabel or for two lines, **80** for two lines plus sublabel. Cylinders add 16 (so 64 / 80 / 96).
- Diamonds: `W = max(144, chars × 8 + 64)` rounded up to 8; height **72**, or **88** for two lines.
- All nodes in the same row of a sequence diagram share the tallest height. In other diagrams, nodes in a row share a centre line, not a height.

Text is centred: `text-anchor="middle"` at the node's centre x (queue: centre x − 6). Baselines, with `cy` = node centre y:

| Content | Baselines |
|---|---|
| one line | label `cy + 5` |
| one line + sublabel | label `cy − 4`, sublabel `cy + 14` |
| two lines | `cy − 4`, `cy + 14` |
| two lines + sublabel | `cy − 13`, `cy + 5`, sublabel `cy + 23` |

Cylinders shift every baseline down by 4; documents shift every baseline up by 3.

### Shape templates

With `x0 = cx − W/2`, `y0 = cy − H/2`, `x1 = cx + W/2`, `y1 = cy + H/2`. Every body uses the accent's fill and stroke, `stroke-width="1.5"`, and `filter="url(#shadow)"`. Wrap each node in `<g id="n-<short-name>">` with its shape and text.

```xml
<!-- rect (rx 10); pill uses rx = H/2; external adds stroke-dasharray="6 4" -->
<rect x="{x0}" y="{y0}" width="{W}" height="{H}" rx="10" fill="{fill}" stroke="{stroke}" stroke-width="1.5" filter="url(#shadow)"/>

<!-- diamond -->
<path d="M{cx},{y0} L{x1},{cy} L{cx},{y1} L{x0},{cy} Z" fill="{fill}" stroke="{stroke}" stroke-width="1.5" stroke-linejoin="round" filter="url(#shadow)"/>

<!-- cylinder: body, then the front rim of the lid -->
<path d="M{x0},{y0+8} A{W/2},8 0 0 1 {x1},{y0+8} V{y1-8} A{W/2},8 0 0 1 {x0},{y1-8} Z" fill="{fill}" stroke="{stroke}" stroke-width="1.5" filter="url(#shadow)"/>
<path d="M{x0},{y0+8} A{W/2},8 0 0 0 {x1},{y0+8}" fill="none" stroke="{stroke}" stroke-width="1.5"/>

<!-- queue (horizontal cylinder): body, then the inner rim of the right end -->
<path d="M{x0+12},{y0} H{x1-12} A12,{H/2} 0 0 1 {x1-12},{y1} H{x0+12} A12,{H/2} 0 0 1 {x0+12},{y0} Z" fill="{fill}" stroke="{stroke}" stroke-width="1.5" filter="url(#shadow)"/>
<path d="M{x1-12},{y0} A12,{H/2} 0 0 0 {x1-12},{y1}" fill="none" stroke="{stroke}" stroke-width="1.5"/>

<!-- document (wavy bottom) -->
<path d="M{x0+10},{y0} H{x1-10} Q{x1},{y0} {x1},{y0+10} V{y1-6} Q{cx+W/4},{y1-14} {cx},{y1-6} T{x0},{y1-6} V{y0+10} Q{x0},{y0} {x0+10},{y0} Z" fill="{fill}" stroke="{stroke}" stroke-width="1.5" filter="url(#shadow)"/>

<!-- parallelogram (io) -->
<path d="M{x0+12},{y0} H{x1} L{x1-12},{y1} H{x0} Z" fill="{fill}" stroke="{stroke}" stroke-width="1.5" stroke-linejoin="round" filter="url(#shadow)"/>

<!-- subroutine (call): rect with rx 6, plus inner side bars -->
<rect x="{x0}" y="{y0}" width="{W}" height="{H}" rx="6" fill="{fill}" stroke="{stroke}" stroke-width="1.5" filter="url(#shadow)"/>
<path d="M{x0+10},{y0} V{y1} M{x1-10},{y0} V{y1}" fill="none" stroke="{stroke}" stroke-width="1.5"/>
```

Text inside a node:

```xml
<text x="{cx}" y="{baseline}" text-anchor="middle" font-size="14" font-weight="600" fill="{accent text}">{label}</text>
<text x="{cx}" y="{baseline}" text-anchor="middle" font-size="11.5" font-family="'JetBrains Mono', 'SF Mono', Menlo, Consolas, 'Liberation Mono', monospace" fill="#64748B">{sublabel}</text>
```

Escape `&`, `<` and `>` in all text as `&amp;`, `&lt;`, `&gt;`.

### Edges

| Meaning | Stroke | Dash | Marker |
|---|---|---|---|
| call, dependency, flow (default) | `#94A3B8`, 1.5 | none | `arrow` |
| async, event, optional | `#94A3B8`, 1.5 | `6 4` | `arrow-open` |
| return (sequence only) | `#94A3B8`, 1.5 | `5 4` | `arrow-open` |
| error or failure path (keeps the dash of its kind, so an error return is rose and dashed) | `#FB7185`, 1.5 | as its kind | `arrow-rose` |
| the one path the diagram is about (optional, at most one per file) | `#6366F1`, 2 | none | `arrow-indigo` |

```xml
<path id="e-<from>-<to>" d="..." fill="none" stroke="#94A3B8" stroke-width="1.5" marker-end="url(#arrow)"/>
```

Routing rules, so every diagram has the same line language:

- Lines are only straight runs joined by rounded corners of radius 8 (a `Q` curve). No diagonals, no free-form curves.
- An edge starts on the source's boundary and ends exactly on the target's boundary; the marker draws the tip there. For a cylinder the top boundary is `y0`; for a diamond use its vertices; a parallelogram's slanted sides cross its centre line at `x0 + 6` and `x1 − 6`.
- Edge labels are pills centred on a straight run of the edge, at least 8 px clear of any node: `<rect>` height 22, width `chars × 6.8 + 20` rounded up to a multiple of 4, `rx="11"`, fill `#FFFFFF`, stroke `#E2E8F0`; text 12 / 500 / `#475569`, `text-anchor="middle"`, baseline at the pill's centre y + 4. The edge runs behind the pill.
- Draw order: group panels, edges, nodes, then labels (edge labels and group labels). Nodes therefore cover edge ends cleanly and labels sit above lines.

### Groups

A group is a light panel around nodes that belong together (a service's modules, a tier, a deployment boundary). One level of grouping only.

```xml
<!-- in the group panels section -->
<rect x="{gx}" y="{gy}" width="{gw}" height="{gh}" rx="16" fill="#F8FAFC" stroke="#E2E8F0" stroke-width="1"/>
<!-- in the labels section, so an edge entering the group passes cleanly behind it -->
<text x="{gx+16}" y="{gy+24}" font-size="11" font-weight="700" letter-spacing="0.08em" fill="#64748B" stroke="#F8FAFC" stroke-width="6" stroke-linejoin="round" paint-order="stroke">GROUP NAME</text>
```

- Padding from the members' boxes: 24 on the left, right and bottom, 40 on top (room for the label). Make the panel at least as wide as its label (`chars × 9 + 32`).
- A panel is a solid band: in every row it spans, no non-member may sit inside its x range. Lay the members out as their own sub-column first, then put the other nodes of those rows beside the panel.
- Keep 32 clear between a panel and anything outside it (other boxes, other panels). A row where a panel starts moves down until the panel's top is 32 below the previous row's bottom; the row after a panel starts at least 32 below the panel's bottom.

### Header, legend, caption

- **Title** at `x=40`, baseline `y=56`: the name of the system, component, or flow (`Order service`, `Checkout flow`).
- **Level badge** right after the title: `x = 40 + title chars × 10.8 + 12`, rounded to a multiple of 4; rect `y=39`, height 22, `rx="11"`, fill `#EEF2FF`, width `chars × 7.4 + 24` rounded up to 4; text centred in it, baseline 54. Text is one of `LEVEL 1 · OVERVIEW`, `LEVEL 2 · COMPONENTS`, `LEVEL 3 · DETAIL`.
- **Subtitle** at `x=40`, baseline `y=80`: one plain sentence saying what the diagram shows.
- **Legend**, only when the diagram uses two or more kinds or any non-default edge or message style: swatch centres sit 40 below the lowest content element. Each entry is a swatch in the kind's shape and colours, then the kind's name from the Node kinds table with a capital first letter (`Service`, `Start / end`, `Error`) at swatch right + 8, baseline swatch centre + 4, then 24 px to the next entry. Swatches: 20 × 14 rect `rx="3"` (dashed `3 2` for external), 20 × 14 pill `rx="7"`, 20 × 16 diamond, 16 × 18 cylinder with a lid of `ry` 4, 20 × 14 queue with ends of `rx` 4. Edge and message styles get a 24 px line sample with its marker (`Call`, `Return`, `Async event`, `Error path`). List kinds in the order they first appear, then line styles. If the row would run past the content's right edge, continue on a second row 28 lower.
- **Caption** 32 below the last legend row (or 40 below the content if there is no legend): `Source: <paths>`, plus the short commit hash if the project is a git repo. Leave dates out so a regenerated file stays identical.

## Layout recipes

The layout must be decided before you write any SVG. Work out the rows or columns, then every node's centre, then the edges.

### Architecture and flowchart (top to bottom)

1. **Rows.** Entry nodes (callers, clients, the start of a flow) go in row 0. Every other node goes one row below its lowest predecessor (longest path). Back edges, meaning loops and retries, don't count when assigning rows.
2. **Row positions.** Row 0's centre is `112 + H/2` for its tallest node. Each next row starts 64 below the previous row's bottom, or 96 below it if any label sits on an edge crossing that gap, and further if a group panel needs its 32 clear. Nodes in a row share the row's centre line.
3. **Order within a row.** Sort nodes by the x of their predecessors to avoid crossings. Keep group members next to each other.
4. **Column positions.** The main path (the happy path, or the main request path) runs straight down one column. A node with one predecessor sits directly below it. A node with several successors sits centred over them, unless a group panel rule says otherwise. Leave at least 48 between boxes in a row, 64 if an edge label sits between them. Put the left-most box or panel at x = 40.
5. **Edges, same x:** `M{cx},{y1} V{target y0}`.
6. **Edges, different x:** pick the middle of the vertical gap as `ym` (a multiple of 8), and with `s = +1` if the target is to the right, else `−1`:
   `M{x1},{y1} V{ym-8} Q{x1},{ym} {x1+8s},{ym} H{x2-8s} Q{x2},{ym} {x2},{ym+8} V{target y0}`.
   If the two x values differ by less than 16, move a node so they line up instead.
7. **Fan-out and fan-in** share one `ym` per gap, so branches leaving the same node overlap on the shared part and read as one trunk.
8. **Decisions:** the main or "yes" branch leaves the bottom vertex and goes straight down. The other branch leaves the side vertex horizontally (right by default): `M{x1},{cy} H{x2-8} Q{x2},{cy} {x2},{cy+8} V{target y0}`. Label each branch.
9. **Back edges (loops, retries):** leave the source's right side at its centre, run right to a lane 32 past the right-most box in the rows it spans (each extra lane another 16 further), go up, and enter the target's right side, arrow pointing left:
   `M{src x1},{src cy} H{lane-8} Q{lane},{src cy} {lane},{src cy-8} V{tgt cy+8} Q{lane},{tgt cy} {lane-8},{tgt cy} H{tgt x1}`.
   Put the loop's label on the vertical run of the lane.
10. **Edge labels** sit on a vertical run that belongs to that edge alone, so each label is clearly attached to one branch: normally the run into the target (between the elbow and the target's top), but the run out of the source when several edges merge into the same target. On a straight edge, centre the label between the two nodes.
11. **Groups:** plan the panels with step 4, since they decide where non-members may go. Draw each panel around its members with the padding above, then confirm it keeps 32 clear of every non-member.

### Data flow (left to right)

Same method rotated: ranks become columns and edges run from the source's right-centre to the target's left-centre.

- Column 0's left edge is at x = 40. The gap between two columns is the wider of 96 or the widest edge label crossing it + 48.
- Within a column, centre nodes on a shared x and keep at least 40 between boxes. The first node of every column has its top at y = 112.
- If source and target centres share a y, the edge is straight: `M{x1},{cy} H{target x0}`.
- Otherwise the edge has one elbow at `xm`, placed 24 from one end rather than in the middle, so one horizontal run is long enough for a label: `xm = x1 + 24` when the source fans out to several targets, otherwise `xm = target x0 − 24`. With `s = +1` if the target is lower, else `−1`:
  `M{x1},{cy1} H{xm-8} Q{xm},{cy1} {xm},{cy1+8s} V{cy2-8s} Q{xm},{cy2} {xm+8},{cy2} H{target x0}`.
- Label every edge with the data that moves along it (`raw rows`, `Order`, `JSON`), centred on its long horizontal run (the whole edge if it is straight). That run never overlaps another edge's, so labels never collide.

### Sequence

- **Participants** in order of first involvement, the caller on the left. Boxes use the node-kind colours and shapes, all with the tallest height, tops at y = 112. Each lifeline runs down from its box's centre x.
- **Spacing** between neighbouring centres: the largest of `W_left/2 + W_right/2 + 48`, `longest message label between them × 6.8 + 64`, and, if the left one has a self-call, `self-call label × 6.8 + 64`; rounded up to a multiple of 8. A message spanning several participants only needs its label to fit across its whole span. The left-most box starts at x = 40, or further right if a fragment needs room.
- **Lifelines** from the box bottom to 40 below the last row: `stroke="#CBD5E1" stroke-width="1.5" stroke-dasharray="4 6"`.
- **Rows:** the first message is 56 below the box bottom; each next one is 48 lower. Add 32 before the first message inside a fragment, 16 after a fragment's last message, 24 before an `else`. A self-call row takes 64. A note sits between two rows: its top is 16 below the previous row's line, and the next row's line is 48 below the note's bottom.
- **Calls** are numbered. A badge sits on the sender's lifeline at the row: `<circle cx="{xs}" cy="{y}" r="10" fill="#6366F1"/>` with the number at baseline `y + 3.5`, 10.5 / 700 / `#FFFFFF`, centred. The line runs from the badge edge (`xs ± 10`) to the receiver's lifeline: `M{xs±10},{y} H{xr}`.
- **Returns** are not numbered: dashed `5 4`, `arrow-open`, label in muted. Async messages: solid with `arrow-open`.
- **Message labels** are centred over the line's midpoint, baseline `y − 8`, 12 / 500 / `#334155`, with a halo so they stay readable across lifelines: `stroke="#FFFFFF" stroke-width="4" stroke-linejoin="round" paint-order="stroke"`. Inside a fragment the halo is the panel colour, `#F8FAFC`.
- **Order of drawing:** fragments, lifelines, messages (line, then badge, then label), participants, legend, caption.
- **Self-call:** badge as above, then `M{x+10},{y} H{x+32} Q{x+40},{y} {x+40},{y+8} V{y+16} Q{x+40},{y+24} {x+32},{y+24} H{x}` with `arrow`; label left-aligned at `x + 48`, baseline `y + 16`.
- **Fragments** (`loop`, `alt`, `opt`, `par`): a rect from 24 left of the left-most lifeline involved to 24 right of the right-most (or past a self-call's label), top 52 above its first message, bottom 16 below its last; `rx="8" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1.25"`. Widen it to the right if needed so the tag and condition fit with 16 to spare.
  - Tag in the top-left corner: rect at the fragment's top-left, height 18, width `chars × 7 + 16` rounded up to 4, `rx="4"`, fill `#E2E8F0`; text 10 / 700 / `#475569` / `letter-spacing="0.06em"` at left + 8, baseline top + 12.5 (`LOOP`, `ALT`, `OPT`, `PAR`).
  - Condition after the tag, at tag right + 8, baseline top + 13: `[for each item]`, 11.5, `font-style="italic"`, muted.
  - `else`: a dashed (`4 4`) `#CBD5E1` line across the full fragment width at that message's `y − 44`, with `[else]` (or `[else if …]`) at left + 8, baseline line + 14, same style as the condition.
  - A nested fragment sits 12 inside its parent on the left and right.
- **Notes:** rect `rx="6"` fill `#FFFBEB` stroke `#FCD34D` `stroke-width="1"`, height 40 (+18 per extra line), width `chars × 6.4 + 24` rounded up to 4 (at least 96); text 12 / 400 / `#78350F`, left-aligned at left + 12, first baseline top + 24. Centre it on one lifeline, or span from 24 left of the first lifeline to 24 right of the last.

## SVG skeleton

Start every file from this, unchanged except for the size, title and description. Write the sections in this order and keep the comments, so files are easy to diff and edit.

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}" role="img" aria-labelledby="title desc" font-family="Inter, 'Segoe UI', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif">
  <title id="title">{Title} · Level {n} · {Overview|Components|Detail}</title>
  <desc id="desc">{The subtitle sentence}. Source: {paths}.</desc>
  <defs>
    <filter id="shadow" x="-20%" y="-20%" width="140%" height="160%">
      <feGaussianBlur in="SourceAlpha" stdDeviation="2"/>
      <feOffset dy="1.5" result="blur"/>
      <feFlood flood-color="#0F172A" flood-opacity="0.08"/>
      <feComposite in2="blur" operator="in"/>
      <feMerge><feMergeNode/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path d="M1,1.5 L9,5 L1,8.5 Z" fill="#94A3B8"/></marker>
    <marker id="arrow-open" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path d="M1.5,1.5 L9,5 L1.5,8.5" fill="none" stroke="#94A3B8" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker>
    <marker id="arrow-rose" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path d="M1,1.5 L9,5 L1,8.5 Z" fill="#FB7185"/></marker>
    <marker id="arrow-indigo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path d="M1,1.5 L9,5 L1,8.5 Z" fill="#6366F1"/></marker>
  </defs>
  <rect width="{W}" height="{H}" fill="#FFFFFF"/>

  <!-- header -->
  <!-- group panels (sequence: fragments, then lifelines) -->
  <!-- edges (sequence: messages) -->
  <!-- nodes (sequence: participants) -->
  <!-- labels: edge labels, group labels -->
  <!-- legend -->
  <!-- caption -->
</svg>
```

## Self-check

Do all of these before delivering, by re-reading the SVG source you wrote. The fixed grid, sizes and formulas are what make this possible without seeing the picture, so no rendering or validation tools are needed. Fix and re-check until they pass.

1. **Arithmetic.** Recompute every node's `x0 / y0 / x1 / y1` from its centre and size, and confirm each edge's first and last points sit on those boundaries.
2. **Overlap.** No two boxes, groups, or labels overlap; every label fits inside its shape using the px-per-char estimates; every edge label pill is at least 8 px clear of nodes; no edge passes through a node it doesn't connect to.
3. **Picture it.** Walk the source top to bottom and trace the layout from the coordinates: look for cramped spacing, crossings that reordering a row would remove, and anything that breaks the rules above.
4. **Valid XML.** Every tag closed, attributes quoted, text escaped. Check this by reading.
5. **Truth.** Every node and edge maps to your fact list. Names match the code exactly.
6. **Uniformity.** Only palette colours, only the listed sizes, coordinates on the 8 px grid, header, badge, legend and caption present and in their fixed places.

## Example

A complete level-3 flowchart for a small login handler. Match this look exactly in every diagram you make: spacing, colours, header, legend, caption.

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="480" height="808" viewBox="0 0 480 808" role="img" aria-labelledby="title desc" font-family="Inter, 'Segoe UI', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif">
  <title id="title">Login handler · Level 3 · Detail</title>
  <desc id="desc">What happens when a user submits the login form. Source: auth/routes.py, auth/session.py.</desc>
  <defs>
    <!-- the filter and four markers from the skeleton, unchanged -->
  </defs>
  <rect width="480" height="808" fill="#FFFFFF"/>

  <!-- header -->
  <text x="40" y="56" font-size="20" font-weight="600" fill="#0F172A">Login handler</text>
  <rect x="192" y="39" width="144" height="22" rx="11" fill="#EEF2FF"/>
  <text x="264" y="54" text-anchor="middle" font-size="10.5" font-weight="700" letter-spacing="0.06em" fill="#4338CA">LEVEL 3 · DETAIL</text>
  <text x="40" y="80" font-size="13" fill="#64748B">What happens when a user submits the login form.</text>

  <!-- edges -->
  <path id="e-start-parse" d="M144,160 V224" fill="none" stroke="#94A3B8" stroke-width="1.5" marker-end="url(#arrow)"/>
  <path id="e-parse-valid" d="M144,288 V352" fill="none" stroke="#94A3B8" stroke-width="1.5" marker-end="url(#arrow)"/>
  <path id="e-valid-session" d="M144,424 V520" fill="none" stroke="#94A3B8" stroke-width="1.5" marker-end="url(#arrow)"/>
  <path id="e-valid-401" d="M248,388 H344 Q352,388 352,396 V528" fill="none" stroke="#FB7185" stroke-width="1.5" marker-end="url(#arrow-rose)"/>
  <path id="e-session-end" d="M144,584 V648" fill="none" stroke="#94A3B8" stroke-width="1.5" marker-end="url(#arrow)"/>

  <!-- nodes -->
  <g id="n-start">
    <rect x="80" y="112" width="128" height="48" rx="24" fill="#1E293B" stroke="#1E293B" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="144" y="141" text-anchor="middle" font-size="14" font-weight="600" fill="#FFFFFF">POST /login</text>
  </g>
  <g id="n-parse">
    <rect x="52" y="224" width="184" height="64" rx="10" fill="#EEF2FF" stroke="#818CF8" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="144" y="252" text-anchor="middle" font-size="14" font-weight="600" fill="#312E81">Parse request body</text>
    <text x="144" y="270" text-anchor="middle" font-size="11.5" font-family="'JetBrains Mono', 'SF Mono', Menlo, Consolas, 'Liberation Mono', monospace" fill="#64748B">parse_login()</text>
  </g>
  <g id="n-valid">
    <path d="M144,352 L248,388 L144,424 L40,388 Z" fill="#FFFBEB" stroke="#FBBF24" stroke-width="1.5" stroke-linejoin="round" filter="url(#shadow)"/>
    <text x="144" y="393" text-anchor="middle" font-size="14" font-weight="600" fill="#78350F">Valid credentials?</text>
  </g>
  <g id="n-session">
    <rect x="68" y="520" width="152" height="64" rx="10" fill="#EEF2FF" stroke="#818CF8" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="144" y="548" text-anchor="middle" font-size="14" font-weight="600" fill="#312E81">Create session</text>
    <text x="144" y="566" text-anchor="middle" font-size="11.5" font-family="'JetBrains Mono', 'SF Mono', Menlo, Consolas, 'Liberation Mono', monospace" fill="#64748B">session.create()</text>
  </g>
  <g id="n-401">
    <rect x="268" y="528" width="168" height="48" rx="10" fill="#FFF1F2" stroke="#FB7185" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="352" y="557" text-anchor="middle" font-size="14" font-weight="600" fill="#881337">401 Unauthorized</text>
  </g>
  <g id="n-end">
    <rect x="80" y="648" width="128" height="48" rx="24" fill="#1E293B" stroke="#1E293B" stroke-width="1.5" filter="url(#shadow)"/>
    <text x="144" y="677" text-anchor="middle" font-size="14" font-weight="600" fill="#FFFFFF">200 OK</text>
  </g>

  <!-- labels: edge labels, group labels -->
  <rect x="122" y="461" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#E2E8F0"/>
  <text x="144" y="476" text-anchor="middle" font-size="12" font-weight="500" fill="#475569">yes</text>
  <rect x="278" y="377" width="36" height="22" rx="11" fill="#FFFFFF" stroke="#E2E8F0"/>
  <text x="296" y="392" text-anchor="middle" font-size="12" font-weight="500" fill="#475569">no</text>

  <!-- legend -->
  <rect x="40" y="729" width="20" height="14" rx="7" fill="#1E293B"/>
  <text x="68" y="740" font-size="12" fill="#475569">Start / end</text>
  <rect x="163" y="729" width="20" height="14" rx="3" fill="#EEF2FF" stroke="#818CF8" stroke-width="1.5"/>
  <text x="191" y="740" font-size="12" fill="#475569">Step</text>
  <path d="M250,728 L260,736 L250,744 L240,736 Z" fill="#FFFBEB" stroke="#FBBF24" stroke-width="1.5" stroke-linejoin="round"/>
  <text x="268" y="740" font-size="12" fill="#475569">Decision</text>
  <rect x="343" y="729" width="20" height="14" rx="3" fill="#FFF1F2" stroke="#FB7185" stroke-width="1.5"/>
  <text x="371" y="740" font-size="12" fill="#475569">Error</text>

  <!-- caption -->
  <text x="40" y="768" font-size="11" fill="#94A3B8">Source: auth/routes.py, auth/session.py</text>
</svg>
```

How the numbers were reached: the widest main-column shape is the diamond (W 208), so the main column's centre is x = 40 + 104 = 144. Rows sit 64 apart (96 for the gap carrying the "yes" label). The "no" branch leaves the diamond's right vertex at x 248 and turns down into the error node, whose centre x = 352 keeps 48 clear of "Create session". The badge starts at 40 + 13 × 10.8 + 12 ≈ 192. The canvas is the right-most element (the error node at 436) + 40, rounded up to 480.
