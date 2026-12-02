# Editorial design / 2026-12-02

Reading this as an editorial companion for curious players and developers, with paper/vermilion book language and generous whitespace. Native Georgia and platform Chinese serif typography echo a printed game essay; approved Frankie lockup supplies contemporary product identity. Design variance 6 / motion 1 / density 3. No framework or font dependency was added.

## Purpose

The deployed App already teaches interaction. This page's distinct contribution is a sourced explanation of card circulation as a state-design idea: a move changes both piece positions and future possibilities. Follow with compact original-game attribution and theme context, the two win conditions, actual coordinate/state logic, local search, heuristic limitations and implementation-specific variants.

## Composition

One genuine App visual at the opening, using existing `board-current.png` copied by the build to `media/board.png`. This is an existing November capture, not fresh evidence of deployed behavior. A direct App action sits in the opening and repeats at the close. No other narrative App images, GIFs, galleries, screenshot tabs, card/piece controls, gameplay embed or fictional UI. The sparse A/B/C/D/E circulation diagram is explicitly conceptual and static.

Responsive editorial columns collapse into reading order. Warm paper remains fixed under dark system preference, consistent with the App's established identity. Reduced motion disables smooth anchor scrolling; page has no animations. Focus outlines, skip link, descriptive figure text and EN/Chinese route links remain. All corners are square. Existing `#rules`, `#use`, `#screens` and `#start` anchors remain meaningful.

## Source and maintenance boundaries

`RESEARCH.md` records confirmed claims, interpretation and unknowns. Primary publisher links sit by attribution and rules; code links sit by implementation. No endorsement, asset-license or AI-performance claim is made. The advantage percentage is explicitly described as a logistic heuristic, not calibrated odds. Wind/dual behavior describes this App and does not assert tabletop expansion parity.

`landing.py` replaces the initial generated body while preserving canonical/hreflang/Open Graph metadata and the family navigation. `landing.css` is content-hashed. Legacy `content.json`, `cards.js`, `style.css`, screenshots and GIF remain build inputs/assets for compatibility, but no legacy demonstration or recording is rendered or executed in the final page. App behavior and dependencies are untouched.

## Review

Built with `python3 site/build.py --out _site`. Inspected local review hub in ego-browser at EN/ZH × 1440/390/320 px under dark preference and reduced motion. All six states reported no horizontal overflow or broken images, exactly one main-image element, zero gameplay/media controls and valid internal anchors. Native keyboard focus and link targets reviewed. Local screenshot review covers the initial capture and editorial reading layout, not live App gameplay or publisher-rulebook completeness.
