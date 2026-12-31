# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## 1.7.1 - 2026-12-31

### Fixed

- The list of feeds in the sidebar scrolls only when its entries do not fit. FreshRSS ends it with 18em of invisible room, so the scrollbar appeared while there was still space below the last entry. The list now reaches to the bottom of the window, or to the previous and next buttons where they are shown.
- A click in the empty space beside a feed name in an article row opens the article. The link of the feed name was as wide as the whole line, so it opened the feed instead. Where only the name is shown, without the feed's icon, a long name is cut at the end of the free space instead of at 150px. By Inverle, in FreshRSS.

## 1.7.0 - 2026-12-31

### Changed

- Text is larger: 15px instead of 14px where it carries the content, such as article titles and menus, and 13.1px instead of 12.25px in most other places. Mapco had taken its share off the browser's size twice. Buttons, fields and spacing are set in the same unit and grow along, by about 7%.
- Table headings, date separators, tags and remarks in small print are 12.2px. They were between 10 and 10.5px.

### Fixed

- The toolbar above the articles no longer slides under the sidebar button in a narrow desktop window with the sidebar open. Its groups wrap onto a second row.
- Pages fit on a phone. The table of article icons in the display settings scrolls on its own instead of widening the page, the cards of the global view keep the same distance to both edges, a long button label in a form wraps, and notifications stay inside the window.
- The last row of an article in the reader view, with its icons and date, takes a second line where it does not fit on one.
- With a large browser font, the filters above the articles move closer together on a phone instead of running past the edge.
- The row with the primary actions of a form no longer covers part of the focused field when it takes more lines than expected, as with a large browser font or a long label. In return it stays in view for longer where it takes fewer. As before, this needs a browser that supports scroll-driven animations.
- "Logout" has the same weight as the entries around it in the sidebar of the settings, too.

## 1.6.4 - 2026-12-31

### Changed

- Hover and selection are easier to see in the dark scheme. The surface behind both stood 1.1:1 against the card, less than half the step the light scheme takes; it is at about 1.25:1 in both now, and article rows, which use a softer mix of it, follow along.
- The panel with the settings of a feed, category or extension opens in 180ms instead of 320ms and closes in 140ms instead of 240ms.
- The primary actions of a settings form, such as saving, stay at the bottom of the window while their section is in view, as in FreshRSS's own themes. Rows that only hold other actions, such as deleting feeds, and the one that manages a user stay in their place. In browsers that support scroll-driven animations, the row gives way when it would cover the focused field. Elsewhere, extra scroll margin helps keep fields reached with the keyboard visible.

### Fixed

- More controls answer the pointer. The settings button in the header, "Subscription management" and the add button beside it had the same surface at rest and under the pointer, the FreshRSS logo opted out of any change, and on the desktop the read, favourite, label, share and link icons of an article row changed a color their images do not follow.
- The icons in an article row sit in the middle of their buttons. FreshRSS's side padding pushed them 3.5px to the right, which showed as soon as the button had a surface. The gear of a feed and the button that closes a notification were off by up to 2px and are centered as well.
- The icons in the account menu and in the sidebar of the settings line up with their labels; they sat up to 1px low. Menu entries that are buttons, such as "Logout" or "Mark all as read", have the same weight as the links around them.
- The gear of a feed or category in the subscription management no longer turns into a light box with an invisible icon in the dark scheme, and neither does the key button while a password is shown. Mapco fills both with the primary color, which is light there.
- The bars that close the sidebar, a menu or a panel on small screens are no longer the brightest surface on the page in the dark scheme.
- The search button in the header stays inside the frame of its field under the pointer.
- A field and the button joined to it share one frame: passwords, addresses, the new label in an article's label menu. The field had a border of its own inside the fainter one of the group, and the pair stood 2px taller than a field alone.
- Articles at the end of the stream can be marked as read by scrolling. The theme had removed the room FreshRSS leaves below the big "Mark all as read" button, so the last screen of articles never left the top of the window. The room is back wherever that button is shown, in the normal and reader views below the card and in the panel of the global view, and is left out in print.
- The feed name in the row of an article keeps the contrast of its color. It was dimmed a second time, to 3.8:1 on a read article under the pointer in the dark scheme.
- In right-to-left languages the shade behind a settings panel fades out when the panel closes instead of vanishing at once.
- The release checks hold the dark scheme to its contrast limits again. Since 1.5.0 they had skipped its colors without saying so; the released ones pass.

## 1.6.3 - 2026-12-30

### Changed

- The theme picker's preview of `Atelier` is the smaller file FreshRSS ships since it took the theme in: the same picture at 90 KB instead of 245 KB.

### Fixed

- Feed names in the sidebar use the room they have. FreshRSS's base sheet narrows a category heading by 75px to leave space for its counter, on a selector that also matches the feed titles below it, so a name was cut short with a third of the row still empty beside it.
- The title and authors of an article no longer run under its date. In a row that shows the feed name but no summary, the title spanned the date's column as well; it now ends before the date and is truncated there, and in a narrow window it has the line to itself.
- A failing or muted feed keeps its row in the global view. The ⚠ or 🔇 in front of the name took the name's column, which pushed the name to the far edge and the counter onto a second line; it has a column of its own now. A long name without spaces wraps instead of running over the counter, in every feed row of that view.
- The reader view starts with the sidebar closed, unless the reader left it open earlier in the session. Atelier showed it on the desktop even while FreshRSS considered it closed, so the first press of the toolbar's sidebar button had no visible effect.
- Categories and feeds without unread articles are hidden again when FreshRSS is set to hide them. Atelier's own layout overrode that for categories in the sidebar and for feeds in the global view, so empty rows stayed on screen.
- Article rows stay readable in a narrow desktop window. The date never gave way, so with every topline control switched on it could squeeze the title or the feed name down to nothing. Up to 52rem of stream width the title now has a line to itself, with the date above it — beside the feed name where one is shown. Up to 46rem the date moves to a line of its own below the text in rows with a feed name, and a landscape preview takes the width of a square one.
- The unread counts of the main stream, important feeds, favourites and "My labels" follow along while you read. Atelier took them from an attribute FreshRSS writes once per page load, so they stood still until the next one.
- Long names under "My labels" end in an ellipsis before their unread count instead of running through it.
- The icon-only website column no longer reserves an empty space when favicons are switched off, on the desktop and on small screens.
- The statistics page shows one of its expand and collapse buttons at a time, as FreshRSS intends.
- "Mark as read" folds into its menu at 840px and below, as in FreshRSS's own themes, and the menu's trigger carries a check there. The action itself is the menu's first entry.
- Printing leaves out the toolbar, the sidebar and the article rows again, on any paper size, and an open mobile sidebar no longer darkens the page.

## 1.6.2 - 2026-11-24

### Fixed

- Atelier follows FreshRSS 1.31.0. Nothing the theme relies on broke: the base stylesheet and Mapco are unchanged, and of the markup changes only one reaches a selector here, which it puts back the way 1.29 had it. The README now names 1.31.0 as the version the theme is built against, with 1.29.1 and 1.30 still covered.
- "Mark as read" in the toolbar no longer draws a divider at the left edge of its group on FreshRSS 1.30. That release put the form's hidden CSRF field in front of the button, so the button stopped being the form's first child: it took the hairline meant for the dropdown beside it, inside the group's own border, and lost the rounded corner its hover surface needs. Both rules now look past a hidden field, which holds for 1.29, 1.30 and 1.31 alike.

## 1.6.1 - 2026-11-12

### Fixed

- Links in an article are underlined. FreshRSS's base sheet removes the underline from every link, and Atelier set its thickness and offset without ever drawing it, so a link in the article body differed from the text around it only by one shade of the same grey — 700 against 900 in the light scheme, 200 against 50 in the dark — and in reader mode it was easy to read straight past. The underline is drawn in the muted foreground tone at rest and in the link's own color under the pointer. The feed, title and author links around the article keep their look.

## 1.6.0 - 2026-10-09

### Changed

- A theme folder ships two stylesheets instead of seventeen. `atelier.css` pulled fifteen partials and the palette in through `@import`, each carrying `?v=` with the release version, because FreshRSS cache-busts only the sheets `metadata.json` names and a partial would otherwise keep its URL across releases. The build now writes those partials into `atelier.css` itself, in the order the imports gave them and each under a `/* src/… */` marker, so every sheet FreshRSS loads is one it names and refreshes by its own mtime, and the browser no longer finds the partials one round trip after the sheet that asks for them. The `?v=` workaround is gone, and with it the check that held it; `check_theme.py` instead rejects any `@import` in a shipped sheet. `src/` keeps the partials, and `metadata.json` is unchanged.
- `atelier-ui.css` stays a sheet of its own. It is the override layer and restates selectors of the structural layer on purpose, which FreshRSS's stylelint configuration accepts across two sheets and rejects inside one: folded in, it would have been fifty-three duplicate selectors.
- The palette is no longer a rule of its own. The build writes the ramp into the top of the first `:root` rule in `_variables.css`, since a second `:root` in one sheet is the same duplicate; a custom property resolves where it is used rather than where it is declared, so its place inside the block changes nothing.
- Mapco's two `.btn` rules, one in `_forms.css` and one in `_layout.css`, are one rule for the same reason. Where both set a property, the second rule's value is the one that stands, as it was before. No rule between the two positions matches a button at the same specificity, so moving them changes nothing on screen.
- **Updating by copying over an installed folder leaves the old partials behind.** Nothing loads them any more, so they are harmless, but the `_*.css` files in the folder can be deleted.

### Fixed

- Atelier follows FreshRSS 1.30.1, whose markup and base stylesheet changed in five places the theme relies on. Every fix below holds on 1.29.1 as well, and the README now names 1.30.1 as the version the theme is built against.
- Article rows on the desktop keep their layout. FreshRSS 1.30 gives the title cell a grid of its own, on a selector one class heavier than the rule that laid the cell out here, so its columns, areas and a half-rem column gap won: the summary stopped running under the date, and title and date moved apart. The rule carries the extra class now and sets the gap and alignment it had relied on getting by default.
- The end of the stream is styled again. FreshRSS 1.30 names the block by class instead of `#stream-footer`, so the centred column with bounded padding fell back to the base layer's 5em margin; the rule matches both names, at the weight of the id.
- A hidden unread count stays hidden. FreshRSS 1.30 lets a reader hide the count of a feed, a category or the whole tree and shows a faint dot in its place; Atelier wrote the number into the pill regardless for categories and the entries at the top of the tree, and drew FreshRSS's dot at half strength into feed pills only. Every hidden count is now a solid dot at full strength, centred where a pill would sit, so an entry with unread articles still reads as one and the dot lines up with the counts around it.
- The log filter, new in FreshRSS 1.30, sits on one row with a gap between label, field and button rather than running together as inline text.
- Logout carries its icon in front again, like every other entry, in the account menu and in the settings sidebar. FreshRSS 1.30 wraps the logout button in a form of its own, so the rules that matched it as a child of its menu entry stopped matching: the leading glyph was not drawn, and FreshRSS's own trailing icon was no longer hidden, which put the icon after the label. Those rules now find the button anywhere inside its entry, which holds for 1.29 and 1.30 alike and is how FreshRSS adapted its own themes; the keyboard focus ring and the disabled state in dropdown menus follow the same way.
- The update page shows one button until it is pressed. FreshRSS pairs "Start update" with an "Updating…" note styled as a button, hidden until the first is clicked; `.btn` sets a display of its own and comes later in the cascade at the same weight, so the note was visible from the start, next to the real button, and pressing it did nothing. The note stays hidden until FreshRSS shows it.
- The troubleshooting entry for dark mode named the operating system as the only switch. Since 1.5.0, FreshRSS's *Automatic dark mode* setting comes first, and the entry says so.

### Development

- The lint tooling follows FreshRSS: `@stylistic/stylelint-plugin` 5.3.1 and `stylelint` 17.15. The plugin's new release indents the later entries of a selector list at the level of the first, and one selector in `atelier-ui.css` had them a tab deeper; it is the failure FreshRSS's CI reported once its own lockfile moved.
- A mirror is what rtlcss writes, byte for byte. rtlcss drops each ignore directive together with the blank lines in front of it, because postcss keeps that whitespace as part of the node it removes; the build dropped only the directive, so `atelier.rtl.css` carried one blank line after `@charset` that FreshRSS's own pass does not write, and the copy in FreshRSS had to come out of rtlcss rather than out of the build. Both now agree, and `check_theme.py` holds the mirrors to the same rule.
- The icons are optimised with svgo under a verbatim copy of FreshRSS's `svgo.config.mjs`. FreshRSS runs that pass over every SVG in its tree and fails on any change, and the bundled icons had never been through it: it would have rewritten all sixty. The configuration keeps comments, so each Lucide file still carries its license header, only without the spaces inside the comment; `npm run svgo` applies it, CI holds the icons to it, and `check_theme.py` expects the header in that spelling.
- `Atelier/` is in the lint scope again, which now means its assembled `atelier.css` — exactly the sheet FreshRSS lints — rather than a generated palette file.

## 1.5.0 - 2026-09-01

### Fixed

- Dark mode follows FreshRSS's setting for it, not only the operating system. FreshRSS carries an "Automatic dark mode" setting under Display and marks the choice with a `darkMode_auto` class on the root element; it also advertises this theme as supporting it, because `metadata.json` names a dark `theme-color`. Atelier read the system preference and nothing else, so a reader who had turned automatic dark mode off still got a dark page — the setting said one thing and the interface did another. Every rule behind `prefers-color-scheme: dark` is now gated on that class, matched inside `:where()` so the gate lends it no specificity and every weight in the sheet stays what it was written as. The setting ships as "Auto", so nothing changes for anyone who never touched it. `check_theme.py` rejects a dark rule that arrives without the gate.

## 1.4.1 - 2026-09-01

### Changed

- The stylesheets are held to FreshRSS's own stylelint configuration, which every theme under `p/themes/` is linted with. Atelier is meant to be installable there, and being lintable by that configuration is what makes a folder copyable into it, so the rules now run over `src/` here rather than at the door of a pull request: `.stylelintrc.json` is a verbatim copy of the one FreshRSS publishes, `npm run stylelint` checks against it, and CI runs the same step. Roughly six hundred declarations moved to satisfy `order/properties-order`; the cascade is untouched, because the only shorthand that changed places with a longhand is `border` against `border-radius`, and `border` does not reset a radius.
- The sixteen `-webkit-mask-*` declarations are gone. Unprefixed `mask` has been in Safari since 15.4 and the theme asks for 17.2, so the prefix was carrying nothing. The six `-webkit-backdrop-filter` declarations stay, each with a stylelint exemption above it: there the prefix is still load-bearing, since Safari only dropped it in 18.
- Every sheet is wrapped in rtlcss's ignore directives, and a mirror is now the source minus exactly those two lines. Atelier answers writing direction inside one stylesheet, with a `:dir(rtl)` rule beside each declaration it mirrors, which is why a mirror can be a copy at all. FreshRSS instead generates its `*.rtl.css` files by running rtlcss over the theme folder and holds the result in CI; unguided, that pass would flip both halves of every `:dir()` pair and hand a right-to-left reader a sheet that is wrong twice over. `check_theme.py` now insists on the directives, because a sheet that loses them is silent here and broken there.

## 1.4.0 - 2026-08-18

### Changed

- The Neutral palette ships as Atelier itself. Its folder is `Atelier` rather than `Atelier-Neutral`, and the theme picker lists it as **Atelier**, with the palette named in the description underneath — it is the theme, and the other eight are the palettes it also comes in. Nothing about the design changed: the folder holds the same ramp, grey without a hue, and the same rules as before. **Anyone using Atelier-Neutral has to pick the theme again after updating.** FreshRSS stores the folder name as the identity of a selection, so a renamed folder reads as a theme that is no longer installed and the account falls back to the default. Copy the new `Atelier` folder into `p/themes/`, select it once, and remove the old folder.
- The folder a scheme is built into is stated in `palettes/ramps.json` instead of derived from its title, and both scripts read it through one function. A folder name is what FreshRSS remembers about a user's choice, so it is a fact the repository states once rather than a string two scripts each rebuild from the palette's name.
- The assets in `src/` are authored in Neutral, the palette Atelier ships as itself, rather than in Mist. The build re-renders every icon into the ramp of the folder it writes, so this is invisible in all nine — but the folder most people install is now the one whose icons are carried over verbatim, with no conversion between an authored color and a shipped one.

### Fixed

- An alert fills the width it is given. The base theme sizes every alert at `width: 90%` with automatic side margins, so each one sat a tenth narrower than whatever held it, and the gap grew with the window. Where Atelier had replaced those margins with a fixed inset, the whole leftover tenth collected on one side — visibly lopsided in a wide stream card. Alerts size to their container now, which also settles a subtler case: a loose alert inside a settings row is a grid item spanning both columns, and an automatic margin suppresses the stretch such an item would otherwise get, so an alert that asked for no particular width would have shrunk to the length of its own sentence.
- An empty stream reads as a state rather than a warning. FreshRSS renders "There are no articles to show" with the same alert component it uses for problems, which made an unread list that is simply empty — or a favourites list nobody has filled yet — the loudest surface on the page. Inside the stream that box now drops the alert's tint, border and shadow and becomes an empty state: an inbox icon, one line of text in the page's own voice, and the room around them. It stays an alert everywhere else, because everywhere else it is one.

## 1.3.2 - 2026-08-17

### Fixed

- The preview card holds its own edge. A screenshot of an interface brings its own pale margins, so a light preview dissolved into a white card, which in turn sat on a page barely darker than itself. The picture fills the card to the edge now — leaving no card around the margins is what keeps them from dissolving — and the card is bounded by `--input` rather than `--border`, the same tone a field's boundary uses and for the same reason: it has to hold against the surfaces on both sides. That edge reads at 3.18:1 against the page at worst across the nine palettes, where the old one reached 1.11:1. The card lifts on the shadow every other card in the theme uses, and the caption sits on one even inset.
- The caption under the preview is a solid plate in the palette's dark tone rather than a pale strip: `--primary`, the darkest solid the theme fills with, carrying the light foreground that belongs to it. It is a role and not a step, so in the dark scheme, where `--primary` inverts to a light neutral, the plate becomes the page's own surface — a step below the card, with a hairline, because that step alone is a quiet boundary. The description sits one dimming below the title on that plate, 6.74:1 at worst across the nine palettes, and the gate carries the pairing.
- The preview in the theme picker is no longer distorted. FreshRSS pins that box to 640 by 320 and stretches each image across it, so any preview that is not exactly 2:1 is squeezed — Atelier's are 701 by 427. The image keeps its own proportions now and the card takes the height it asks for, which also means the description sits under the picture instead of covering its lower third.
- The Display page fetches one preview instead of nine. FreshRSS renders an entry per installed theme, stacked in that one box, and marks the saved one `.picked`; no script in 1.29.1 ever moves that class, so the other eight were downloaded and painted to be invisible — with hand-drawn previews that is over a megabyte for a picture nobody sees. Only the picked entry renders. Should a later FreshRSS switch previews on selection, it toggles the same class and this follows, as a swap rather than a cross-fade.
- A theme that is no longer on disk says so. FreshRSS renders its alert into the same caption, whose tone would have swallowed it; it keeps the alert pairing instead — a folder renamed or removed is a live possibility with nine of them.

### Changed

- The preview in the theme picker belongs to the palette, not to the build. Each folder's `thumbs/original.png` is drawn by hand now, and the build neither writes nor prunes it — it had been generated by re-tinting one canonical screenshot along the ramp, which approximates what a palette looks like rather than showing it, and that is the one question a preview exists to answer. `check_theme.py` still insists every folder has one. With it went the PNG decoder and encoder the re-tinting needed, and with those the question of whether two zlib versions pack a preview identically.

## 1.3.1 - 2026-08-17

### Changed

- The side panel slides in instead of shooting in. FreshRSS animates it by growing it from zero to 750px in 100ms on an ease-in curve — the same 100ms its mobile sidebar uses for a drawer that covers a fraction of the distance — so a panel seven times as wide crossed the screen at the same speed and accelerated into its stop. Two things changed. It keeps its width from the start and arrives by transform, which means the form inside is laid out once instead of being re-wrapped on every frame of the way in. And it enters over 0.32s on a decelerating curve and leaves over 0.24s on an accelerating one, since a surface that size should settle into place and then get out of the way briskly. The page behind it darkens with it rather than in one step: the base layer paints that scrim at `#0007` in the same frame it moves it under the panel, which lands as a jolt and is a harder value than anything else in the theme dims with, so it carries the tint and blur of the mobile overlay and fades over the panel's own duration — on the way out the fade runs first and the scrim steps aside only once it is invisible. The closed panel rests a little further out than its own width, far enough that its shadow clears the edge instead of resting against it. Reduced motion still removes all of it.

### Fixed

- A feed that failed to refresh reads on its own row. FreshRSS writes that feed's name in the error color on a tint mixed from the same color, and the pair had never been checked against each other: it fell to 4.63:1 on Slate and 4.36:1 on Olive's dark row, below the 4.5:1 of WCAG 1.4.3. The tint carries less of the accent now — 5% in light, 12% in dark — and the pair clears 4.84:1 and 4.82:1 at worst. The alert surfaces that share the tint keep more than 8:1 either way.
- Every theme folder describes the palette it actually ships. The override layer's file header still read `Tailwind 4.3 "Mist"` from before the split, so eight of the nine folders introduced themselves as Mist.
- The theme picker shows a real em dash in each description instead of two hyphens. The `--` convention belongs in source comments, not in a sentence FreshRSS renders to a reader.
- A segment inside a toolbar group keeps its label too. The same trap sat one rule deeper: segments were held to a fixed 40px, and extensions put their own controls into these groups, so a segment pairing an icon with a label would have been clipped exactly like the error filter was. The comment above the rule had described the minimum it was supposed to use since 1.2.3, while the rule set a fixed width. An icon-only segment measures the same 40px as before.
- The error filter above the subscription list keeps its label. "Show only feeds in error" was cut to a 40px square showing the three letters that happened to fall in the middle. It is the bug 1.2.3 fixed for the statistics toolbar, one rule further up: `:only-child` counts elements and not text, so a button pairing an icon with a label matches the icon-only selector, and that selector set a fixed width. The square is a minimum now wherever a button carries an icon, not only inside the toolbar — an icon-only button still measures exactly 40px, since a 1rem icon between two 0.5rem flanks stays under the floor. The toolbar's own rule for that case was the same geometry stated twice and is gone.

### Development

- The contrast gate covers the surfaces that were only assumed to be fine. It ran 33 pairings; it runs 42, or 756 checks across the nine palettes and both schemes. The new ones are the pairs that exist in the interface but had never been stated: text on the tint a row takes under the pointer, the sidebar's active entry, and each feedback state's text on the stronger of its two tints — including the error row that this release fixes. Three further pairings were measured and deliberately left out, because the surfaces they would guard do not meet: `--secondary` carries only the sidebar's segmented button and a badge, so no star and no field boundary ever lands on it.
- An `@import` is recognised in both spellings CSS allows. The scripts read only `@import "…"`, so `@import url(…)` was copied by no one and reported by no one — the same silent 404 the release had just closed, reachable by writing a valid import a different way. Both scripts share one reader now, which requires quotes or `url()` and refuses a bare word, since matching one would find the `@import` in a sentence about imports — as it did, briefly, while this was being written. The check inside a folder walks every stylesheet rather than the three FreshRSS names, so a partial that imports a partial is followed too.
- The list of partials a theme folder ships is read from `atelier.css` instead of restated in the build. It had been a second copy, and a copy that nobody would have noticed going stale: a partial added to `atelier.css` was imported by every shipped theme and copied into none of them, and both scripts stayed green while the folders 404ed. As a second line, each folder's `@import` chain is now resolved inside the folder it ships in, which is the file FreshRSS actually loads.
- A value the theme does not own has to say what it is worth without FreshRSS. `--frss-padding-top-bottom` and `--frss-padding-flux-items` are defined in FreshRSS's own `frss.css`, which this repository does not contain, and eight of their uses sit inside `calc()` — where an undefined property does not fall back to nothing but invalidates the whole expression, dropping the declaration and the layout it carried. They carry the upstream values now, 0.5rem and 0.75rem, the way `--width-aside` already carried 300px, and a check holds every reference to a foreign property to that. It counts references and not names, because one call site losing its fallback is the entire failure and a sibling that still has one says nothing about it.
- A preview is compared by what it shows, not by how it was packed. `--check` held the generated PNGs to byte equality, and deflate output is not identical across zlib versions — the folders are built on one machine and verified by CI on another, so the first mismatch would have been reported as a stale preview with nothing stale about it.
- A comment holding one line is checked now, not just intended. The convention 1.2.3 established was one nobody could see being broken, and the palette header generated in 1.3.0 promptly came back hand-wrapped across nineteen lines. `check_theme.py` rejects a `/* */` comment that spans lines in any stylesheet, a run of consecutive `#` lines in any script, and a docstring that spans lines — a docstring is a string to the parser and a comment to the reader, and the reader is who the rule is for, so the fourteen that were still wrapped hold a line each now. The one exception is a banner at the very start of a file — it introduces the whole sheet and is a structure rather than a wrapped sentence, which is what the twenty-section table of contents at the top of the override layer is. The generated palettes are held to it too, since no source file stands in for them.
- Explanations do not stack either. Unwrapping the palette header left three of them under each other, which is the same wall of text with the wrapping moved, so a second check rejects consecutive comment lines that carry an explanation rather than a label. Length is what tells the two apart: a section banner and its rule of equals signs are short and stack legitimately, an explanation runs past 80 columns. The header is one comment now, and the paragraph on how roles pick their step is gone from it — `_variables.css` states that at the declaration it applies to, which is where it belonged.

## 1.3.0 - 2026-08-17

### Added

- Atelier ships in nine neutral palettes — slate, gray, zinc, neutral, stone, taupe, mauve, mist and olive, the full set of Tailwind 4.3 neutrals. Each is its own folder, `Atelier-Slate` through `Atelier-Olive`, and each is a complete theme: FreshRSS has no notion of a variant inside a theme, so a palette can only be a folder of its own. They are identical apart from the ramp, which means installing several and switching between them in the settings costs nothing but disk.
- Every palette is held to the same contrast bars as the one that came before it. The 33 role pairings the theme guarantees now run against all nine ramps in both schemes — 594 checks — which is what turned three roles from "correct" into "correct on a cool grey": see the note on `--input`, `--at-quiet-foreground` and the dark error red under Fixed.

### Changed

- **Installing means copying a folder, not the repository.** The repository root is no longer a theme; it holds the nine, plus the shared source they are built from. Copy the `Atelier-*` folders you want into `p/themes/` and pick one in the settings.
- The quiet surface of every feedback state follows the folder's neutral. The tints and borders behind an error, a warning, a success or a favorited article were picked by hand against a cool grey, which reads as a foreign body on a warm one; they are mixed from their accent and the ramp now, so they take the hue of whichever neutral the folder ships. The accent hues themselves stay literal — an error is the same red in all nine, because that is what carries the meaning.
- The rows of an extension column join into one list. Each extension was its own card, so a column of twenty read as twenty separate objects; the rows share their hairline now, and only the top and bottom of a column are rounded. Columns keep their gap, so they stay legible as columns. Which tiles carry the rounding follows from the column count — the first n children open the columns, the last n close them — which holds for any number of extensions, including an incomplete last row.

### Fixed

- A field boundary stays visible in every palette. `--input` mixed step 500 into step 400 at 60%, which clears the 3:1 of WCAG 1.4.11 on a cool grey and lands at 2.99:1 on Olive, whose step 500 is the lightest of the nine. It mixes at 70% now, worst case 3.18:1.
- The quiet label tone clears WCAG AA in every palette. It fades `--muted-foreground` toward the surface, and at 90% four of the nine dropped below 4.5:1 on their accent surface — 4.35:1 at worst. It fades at 94% now, worst case 4.62:1.
- Error text stays readable on a dark card. `--destructive` is painted on step 800, and against Olive's — the lightest of the nine — the dark red read at 4.48:1. It is a shade lighter now, and clears 4.81:1 at worst.

### Development

- The shared stylesheets live in `src/`, and the nine theme folders are generated from them by `scripts/build_themes.py`. They are committed rather than built on install, because a FreshRSS theme is installed by copying a folder, not by running a build — so the repository holds the artifact people actually use. `--check` rebuilds into memory and compares, which is what CI runs; editing a theme folder by hand is caught there and overwritten by the next build.
- A palette is data now. `palettes/ramps.json` holds the nine ramps as the OKLCH triples Tailwind publishes, and the build converts them to sRGB hex — the space WCAG contrast is defined in — writing the source beside each step so the conversion stays auditable. The conversion is verified against the eleven Mist values 1.2.3 shipped by hand: it reproduces all eleven exactly.
- The icons and the theme picker's preview are re-rendered per palette. Neither can hold a token — an external SVG cannot inherit the page's `currentColor`, and a PNG has no tokens at all — so both are authored in Mist and translated step by step into each folder's ramp, the star's gold and the preview's white excepted. The build refuses any asset color that is neither a step of the canonical ramp nor one of those fixed colors, rather than guessing what it should become.
- `scripts/generate_rtl.py` is gone. It existed to copy two direction-neutral sheets to their `.rtl.css` names; the build writes those mirrors into each folder, and the direction guard that made the copy safe was always `check_theme.py`'s. CI runs `build_themes.py --check` in its place.
- The override layer is navigable again. Its section 9 had grown to 178 rules and a third of the file, holding everything the first eight sections did not cover; it is nine sections now — segmented groups, disclosures, sign-in, settings forms, cards and tables, manage lists, panels, statistics, article typography — and the table of contents lists all twenty.
- Comments hold one line each, in every CSS, Python and Markdown file. They had been wrapped by hand at anything between 60 and 81 columns, which reads as arbitrary breaks on top of whatever the editor wraps itself. Four pairs of comment blocks that had drifted apart from their rule were merged back, and three labels the new section headings already carry were dropped.
- `check_theme.py` recognises whole comment blocks when it looks for an `rtl-safe:` marker. It used to decide line by line — "starts with `/*` or ends with `*/`" — and stopped one line short of a marker whenever a comment wrapped, which is how re-wrapping a comment could fail the direction check for a rule that had not changed.

## 1.2.3 - 2026-08-16

### Added

- `--at-quiet-foreground`, one step greyer than `--muted-foreground`, for a label whose state is carried by a control next to it. It is mixed 90% toward the surface, which is where the ramp stops: 4.75:1 on a card and 4.71:1 on that card's hover surface, with the next step down falling below the 4.5:1 of WCAG 1.4.3 in both schemes. The contrast guard covers it on both surfaces.

### Fixed

- Pointing at a switch no longer fades a glyph in behind its knob. FreshRSS paints the state as a background image on the track and resets it inside an `@supports selector(.switch::before)` block — but only for the resting states, so both hover states kept theirs. Here the knob carries the state, in every state.
- A toolbar button keeps its label. `:only-child` counts elements and not text, so a button pairing an icon with a label — "Manage" on the statistics filter bar — matched the icon-only rule and was cut to a 40px square with its label clipped. Segments inside a group keep the exact square; a standalone button treats it as a minimum.
- The statistics filter bar starts on the page's text axis instead of floating centred above the title. It says which feed the numbers are about, so it belongs with them.
- The zoom toggle of a statistics card sits in its title row as a square button. The base layer pins it to the card's right edge with `position: absolute`, at the 17px width of its own "+" glyph, where it landed on the scrollbar of the content below.
- Charts are no longer wrapped in scrollbars. The base layer caps every card's content at 260 or 520px and scrolls the overflow, which is right for a list of feeds and wrong for a canvas; the chart cards size to their chart.
- Every page starts on the same rhythm. FreshRSS opens these views differently — Manage users with a section heading, Reading with a form, About with text — and each brought its own margin, so the same page title sat 7px, 14px or 17.5px above its content. One gap of 1.5rem below the title, whatever follows it, including the Shortcuts page, where a `<datalist>` of key names sits between the two and defeats a rule that goes by adjacency alone.
- About and Terms sit on the page inset like every other view, and in the interface size. They carry `class="post content"`, and `.content` is the article body elsewhere in FreshRSS, so they inherited its 10px inset and its 1.125rem reading size — 18px closer to the sidebar than the settings pages under the same sidebar, in a different voice.
- Section headings in forms are headings again. Rewriting the collapsible headers in 1.2.2 left `legend` attached to their selector, so every `<legend>` — the sections of Reading, Advanced Search, Sharing, Shortcuts and the feed, category and query forms — turned into a tinted bar spanning the form.
- A `<legend>` and an `<h2>` now read the same. FreshRSS uses both for the same thing, and several pages carry both: the feed configuration has seven legends beside two headings. They share one size, weight and rhythm, instead of a small uppercase idiom from the base layer on one side and a section heading on the other.
- An inactive switch stays identifiable while its row is hovered. The track is `--input`, and on `--accent` it read at 2.83:1 in the light scheme, below the 3:1 WCAG 1.4.11 asks of a control. Those rows hover on the softer row tint now, where it holds 3.20:1, and the contrast guard covers that pairing so it cannot slip again.

### Changed

- The extension list reads as a settings list and follows the width it is given. FreshRSS emits each row as switch, gear, name, which left the names behind a ragged column of controls. Each extension is its own surface now, the name on the reading edge and the controls collected on the trailing one, so the switches line up in a column of their own. The list takes two columns from 40rem and three from 64rem of container width, measured on the settings container rather than the viewport. Every list on the page shares that grid, so a section holding a single extension shows a tile the same width as the others rather than one stretched across the row. An enabled extension carries its name in semibold, a disabled one in `--at-quiet-foreground` at regular weight rather than in italics, since the switch beside it already carries that state.

## 1.2.2 - 2026-08-16

### Fixed

- The two places FreshRSS opens with `<details>` share one header. The environment block on About was a card holding a second framed list, padded by 2rem on three sides from the base layer, and the advanced sections when adding a feed were a pair of hairlines that barely registered. Both carry the same header now — a surfaced row with a chevron that turns when the section opens — while what the header sits on still follows the content: a card around the environment list, nothing around the advanced sections, whose rows have to keep the form's label axis.
- The end of the stream closes the card instead of trailing off into it. FreshRSS separates the status line from the mark-as-read action with `<br>`, and the base layer adds 5em below the footer plus 100vh below the big button, which left roughly 60px of empty card under the last line. It is one centred column now, with the status as a quiet caption above the action, bounded padding, and a tick that matches its label in the small variant instead of overrunning it.
- The settings popover opens with a balanced inset. Every section header carries a margin that separates it from the section above, which the first one does not have — it stacked with the header's own padding into 30px of empty space above the first label, against 14px below the last entry. The first header sits 13px from the edge now, and the space between sections is unchanged.
- The QuickCollapse toggle no longer looks disabled. The extension ships one fixed-color asset per state, both drawn in `#bebebe`, and an external SVG cannot inherit `currentColor` — so its control sat greyed out between icons that follow the color scheme. The glyph is painted from a mask now, in the same foreground as its neighbours, with a bundled Lucide pair: chevrons meeting for "collapse", parting for "expand".

## 1.2.1 - 2026-08-16

### Fixed

- Updating the theme no longer leaves a browser with styling from the previous release. FreshRSS cache-busts only the sheets named in `metadata.json`, by their mtime; the partials `atelier.css` pulls in through `@import` keep their URL forever. That was harmless while the override layer only added rules, but 1.2.0 moved several controls into a single layer by *removing* rules from those partials — so a cached partial brought the old mark-as-read surface and the old search-field states back, next to an override layer that no longer counteracts them. Every `@import` now carries the release version, and `check_theme.py` fails a release whose imports do not.

## 1.2.0 - 2026-08-16

### Added

- `_palette.css` holds the neutral ramp on its own, as the eleven canonical Tailwind 4.3 "Mist" steps plus a derived rung for dark raised surfaces. It is the only file a color scheme changes; semantic roles, component rules and the accent hues for success, warning and destructive are shared. Steps 50 to 700 were already exactly Mist, so the light scheme keeps its values.
- `check_theme.py` verifies WCAG contrast. It resolves every semantic role through `var()` and `color-mix()` down to sRGB and checks it against the surfaces it is painted on, separately for the light and the dark scheme — 4.5:1 for text, 3:1 for control boundaries and focus rings. A role that cannot be reduced to sRGB is reported rather than skipped. The palette must also be complete, so a scheme cannot omit a step that a role depends on.

### Fixed

- The mark-as-read segment carries the toolbar's own surface. A rule left over from the structural layer outranked it and painted the segment in `--muted` instead of the group's card, with 16px of inline padding where every other segment uses 12.25px — a visibly greyer, wider control in an otherwise white toolbar. Its hover came from the same rule and diverged from `--accent` in the dark scheme.
- Below 840px the mark-as-read menu trigger keeps the theme's end-cap radius. A mobile rule from the structural layer set 5px through an ID selector and outranked the 7px inner radius of the group.
- Text typed into the header search uses the page foreground instead of the sidebar foreground, which the structural layer applied to that one field.
- A group an extension nests inside a toolbar group stays a wrapper instead of drawing a second card. QuickCollapse wraps the sort trigger and its own button in another `.stick`, which took the group styling: a hairline and an 8px radius mid-group, and a height 2px taller than the space between its parent's borders. Such a wrapper now stretches without a surface, and the segments at its ends carry the group's end caps.
- Extension buttons in the toolbar's hook group sit in the row like every other segment. Extensions fill `#nav_menu_hooks` with their own markup, and a control there often lacks FreshRSS' `.btn` class, so it kept its intrinsic size and height inside a group sized for 40px segments. Any interactive direct child of a toolbar group now gets the segment geometry, surface, and end-cap corners.
- The sidebar button on the mobile subscription view is the same 40px square as every other toolbar control. FreshRSS wraps it in a `.group` on the configuration view but in a plain `<div>` on the subscription view, so its `block-size: 100%` resolved against an auto height and the button collapsed to 16px tall. Standalone toolbar controls state the control height themselves now.
- That button also sits on the page's text axis. FreshRSS emits its own bar for it, which the base layer keeps at `display: block`, so it followed neither the centred toolbar nor the heading below it.
- The toolbar keeps its layout below 840px. The flex row was scoped to the desktop breakpoint, so the mobile bar fell back to centred inline blocks whose 8px margins collapsed differently per row, and kept the 3.75rem indent the desktop sidebar toggle used to need. It is the same row now, allowed to wrap, with one gap value and one set of edges.
- The header search keeps one silhouette across its states. The base layer greyed the field on hover and filled its submit button with the accent colour whenever the field was hovered or focused, so one control read as three; the button's white icon also kept its brightness filter on the light hover surface and nearly disappeared. The field now keeps its surface, focus is the only state the field itself shows, and the button takes a surface only under its own pointer.
- Settings rows that read out plain text — the version, the last update check, the article count under Maintenance — align their value with their label. The label carries an optical offset for the text inside a control, and a row without a control had nothing to offset against, so the label sat a third of a line below its own value.
- Toolbar and category menus open below their trigger instead of over it. FreshRSS leaves `.dropdown-menu` without a block offset and relies on its static position, which this theme invalidated by turning the wrapper into a flex or grid container.
- "Mark all as read" and its menu trigger fill their group. FreshRSS wraps that pair in the `<form>` that submits the action, and the toolbar treated the wrapper as a segment, so both controls sized to their text and floated in the middle of the group with a hover surface visibly shorter than the control.
- The hover and active surface of a segmented control follows the rounded corner of its group. End caps were rounded at `--at-radius-s`, one pixel short of the group's inner corner, which left a sliver of the surface visible; an end-cap dropdown trigger was not rounded at all, because the toolbar's flattening rule outweighed the cap rule.
- Enabled add and overflow-menu icons retain the same foreground weight as their neighboring controls in dark mode instead of resembling disabled actions.
- The sort menu retains FreshRSS' directional up/down glyph instead of replacing its state with a generic three-dot overflow icon.
- Toolbar overflow no longer clips dropdown menus, and ellipsis toggles keep a full 40px hit target with an explicitly rendered three-dot icon instead of appearing as an empty segment.
- Inset news rows subtract both horizontal margins from their actual width, so hover and current-state surfaces retain matching rounded corners on both sides instead of overflowing the trailing edge of the stream.
- Secondary text now uses ramp step 600 instead of 500. Step 500 met 4.5:1 only on the white card and missed it on `--background` (4.14:1) and `--muted` (4.44:1). This was not specific to Mist: step 500 misses the mark in eight of the nine Tailwind neutrals, step 600 clears it in all nine.
- Control boundaries meet the 3:1 of WCAG 1.4.11. `--input` was ramp step 300, which reached 1.47:1 against a white card. Since no step lands near 3:1 — 400 gives 2.19:1, 500 jumps to 4.14:1 and reads as a hard outline — the role is mixed from the two and lands at 3.16 to 3.52:1.
- The dark scheme no longer overrides the control boundary with a 20% blend of the foreground, which composited to 1.89:1 against a card and was the worst contrast in the theme. Both schemes share one contrast-checked value: a mid-grey works as the darker element on light surfaces and as the lighter one on dark surfaces.
- The favorite star is legible on a light row. `icons/starred.svg` was `#d99e04`, which reached only 2.13 to 2.37:1 against the row backgrounds it can land on — below the 3:1 that WCAG 1.4.11 asks of a graphical indicator. It is `#ad7d09` now, the one gold that clears the bar on light and dark rows alike; an external SVG cannot inherit `currentColor` and the star is deliberately exempt from the dark-mode icon filter, so a single value has to serve both. `--favorite` matches the asset and no longer differs per scheme, and the contrast guard compares the two so they cannot drift apart.
- `--frss-switch-accent-color` named `--success`, but Atelier paints `.switch.active` with `--primary` and has done all along. The token now names the color that is actually rendered.

### Changed

- The structural layer no longer styles the header search, the mark-as-read segment, or the toolbar's mobile spacing. Those rules only survived because the override layer restated them; both sides are gone, so each control is described in one place. No rendering changes from this, verified by comparing computed styles across five rebuilt FreshRSS pages.
- Dark-mode separators and decorative outlines now use a quieter neutral step across the header, toolbar, sidebar, stream, cards, and menus. Inputs and focus indicators retain their stronger, contrast-checked boundaries.
- Feed action popovers now use a compact command-menu layout with a stable icon column, solid popover surface, 36px rows, and a semantic divider before refresh and mark-as-read actions. The styling follows FreshRSS link targets and classes, so it remains independent of the selected interface language.
- Article rows read as rounded chips inset from the card. Hover and current state use one continuous, softly tinted surface; the former leading marker, Mapco's current-row border, its compensating negative margin, and the rules between rows are gone. Unread rows remain distinguished typographically.
- Toolbar actions are true segmented controls: every group owns one card surface and one quiet outer boundary, while its actions are separated by hairlines and active state is communicated by fill. Icon-only actions are square at 40px; labelled buttons use the same height and grow inline.
- Inputs, selects, search, and buttons share a 40px control contract, aligned content, consistent radii, and the same focus-ring behavior. Input boundaries use `--at-field-border` uniformly on all four sides instead of combining a hairline box with a heavier bottom edge; toolbar and button boundaries use the quieter `--at-button-border` token.
- Date separators are compact full-width section headers. Their subtle surface and bottom divider replace the decorative trailing rule and establish a stable start edge for the first news row.
- Dark surfaces walk down the ramp instead of using hand-picked values: page 900, cards 800, raised states between 800 and 700, separators 700. The two values that were tuned by hand are derived now, so a new scheme does not have to supply them.
- The contrast guard covers the accent hues in the roles they are painted in: alert text on its own tint, `--destructive` as error text, and the favorite star on every row background. The border of an alert against its own tint is deliberately excluded — the tint and the text identify the alert, so the border delimits rather than informs.
- The feed eyebrow above an article title is flush with the title again. Mapco insets the first item of every horizontal list, which is a row inset only as long as that item sits in a column of its own. With the read and favorite controls switched off in the topline settings, the first item is `.item.website`, which shares its grid column with the title, so the eyebrow was indented by 7px against the title and summary. The row now carries the inset itself, where it shifts every column alike; layouts that do show those controls render identically to before.
- Notification toasts now derive their status marker from `--success` and `--destructive` instead of two literal colors. The toast paints itself in `--foreground`, so it inverts with the color scheme; the literals only held up in light mode and dropped the success dot to 1.68:1 and the failure dot to 2.66:1 against a dark-mode toast, which left the two variants — otherwise identical in background and text color — practically indistinguishable. The failure marker is now a diamond as well, so state no longer rests on hue alone.
- Fixed the hover state of a toast's close button, which used a near-white overlay and disappeared on the light dark-mode toast. It is now mixed from `--background`, the toast's own text color, so it inverts along with it.
- Removed a stray yellow fallback from the sidebar scrollbar. Every browser that supports the `:dir()`, `:has()` and subgrid rules this theme relies on also supports `color-mix()`, so the fallback only ever shadowed the intended value.
- The unread counter of the active feed no longer keeps the base theme's border, which made it the only pill in the tree with an outline.
- Drag-and-drop feedback follows the palette instead of the base theme's literal `#ff0`, which clashed with the Mist neutrals when reordering feeds.
- `metadata.json` now carries the version as the semver string `1.1.0`. FreshRSS accepts a string or a number, but a JSON number cannot express a patch release and made `1.1` and a future `1.10` the same value.
- Dropped the 15 `_*.rtl.css` partial mirrors. FreshRSS rewrites only the filenames listed in `metadata.json` to `.rtl.css`, so the partials — reached through `@import`, which resolves relative to the importing sheet — never needed a mirror. `atelier.rtl.css` now imports the same partials as `atelier.css` and is a verbatim copy of it.
- Removed the leftover `lato` font stack from `atelier.css` and `_forms.css`. Nothing has declared an `@font-face` for it since `_fonts.css` was emptied, and both declarations were already overridden by `--at-sans`.
- Removed the `.form-group::after` clearfix, which declared no `content` and so never generated a box.
- The release checks now anchor each layout invariant to the selector and at-rule context that is meant to carry it, rather than testing for a raw substring anywhere in the file. Declarations such as `flex-direction: column` occur up to eight times and a selector as short as `.btn` is a substring of a dozen others, so a third of the assertions passed no matter which rule was deleted.
- `check_theme.py` reads the expected theme version from the changelog, guards `atelier.css` for direction neutrality as well, and rejects partial RTL mirrors if they reappear.

## 1.1.0 - 2026-08-15

### Added

- Aligned the sidebar's category rows with its feed rows. The control column is now pinned, so a category's collapse button no longer widens it and staggers the chevrons and titles against the rows above.
- Added leading Lucide icons to every entry of the settings dropdown, the settings sidebar and the subscription sidebar, statistics included. FreshRSS emits no icons there, so each entry is keyed off its target URL and drawn as a mask tinted with `currentColor`, which follows the hover, active and dark-theme foreground without a second asset. Nine new icons join the bundle; the rest reuse existing glyphs.
- Added a system-controlled dark color scheme using the existing semantic shadcn/ui token layer and locally bundled dark variants for CSS background icons.

### Changed

- Refined fully populated article rows into a dense, predictable desktop grid. Optional controls now share one action rhythm, feed names truncate cleanly, thumbnails retain their configured footprint including borders and a stable text gutter, and right-edge actions use a deliberate outer inset. Title, author, summary, and date retain a clear hierarchy without animating favicons on row hover. Feed names now sit above the title, giving every thumbnail a stable shared axis regardless of source-name length, while icon-only sources retain their compact inline placement. Rows without thumbnails keep the same separation between their actions and textual content, and source metadata shares one type scale with publication dates. Image rows without summaries no longer reserve an empty content line, keeping their thumbnails and text blocks vertically centered; rows with summaries align publication dates with their source metadata instead. Expanded article footers now anchor their publication date to the trailing edge instead of distributing it across FreshRSS's empty fixed-width option cells.
- Removed the redundant “Back to your RSS feeds” action from configuration, subscription, statistics, and authenticated error views. The FreshRSS logo remains the consistent route back to the feed list. Advanced Search now follows the subscription and statistics sections as the final sidebar entry.
- Unified article typography with Atelier's sans-serif hierarchy, including linked headings inherited from Mapco. Article titles now wrap predictably, keep a stable foreground color, and use a restrained underline on hover.
- Removed Mapco's nested title-only hover fill, which appeared as a second rectangle inside the article row. Hovered and open rows now retain their subtle full-row state without an additional color behind the title.
- Added a smooth, direction-aware sidebar reveal for explicit toggle actions. Persisted collapsed-state restoration remains transition-free, preventing the sidebar from flashing open during reloads and feed refreshes. Child controls retain their native sizing and spacing throughout the open state.
- Reworked statistics into a responsive full-width dashboard grid and gave informational text views a wide, readable content measure instead of fixed legacy box widths.
- Replaced direction-specific spacing, borders, and radii in the Atelier UI layer with CSS logical properties.
- Replaced view-specific form and fieldset sizing with unified responsive form systems for authentication, settings, administration, subscription, profile, search, and slider views, including consistent field widths, sections, help text, compound controls, and non-sticky action rows.
- Simplified RTL generation now that the UI source handles both directions.
- Consolidated duplicate alert rules and centralized their palette tokens.
- Added a semantic shadcn/ui token layer while preserving Mapco compatibility aliases and the existing Mist palette.
- Applied consistent shadcn-style states to native FreshRSS controls, forms, cards, tables, pagination, overlays, feedback, and utility surfaces.
- Standardized project-owned documentation, metadata, and code comments in English.

### Fixed

- Kept FreshRSS's mobile-only sidebar opener hidden on desktop configuration and subscription pages. The generic toolbar layout had exposed it outside its intended breakpoint, causing inconsistent placement and styling while requiring a first click merely to synchronize its mobile state.
- Prevented the About and Terms content column from collapsing to its min-content width or centering itself vertically when combined with the form container-query system.
- Fixed the desktop application header to one shared block size and normalized its item padding, so the sidebar and main content no longer shift vertically between views.
- Preserved the intended information-alert colors that were previously overwritten by a later generic alert rule.
- Prevented toast notifications from exceeding very narrow viewports.
- Replaced an invalid `rgba(var(--main-first), ...)` log-row color with a valid semantic error surface.
- Removed nested frames from search and toolbar groups, balanced the outer gutters, aligned the header controls, centered the toolbar rhythm, standardized control heights, increased outline contrast, standardized configuration select widths, and restored spacing around the sign-out icon.
- Replaced the folder-shaped sidebar toggle with the conventional Lucide `PanelLeft` icon.
- Centered button labels and replaced inconsistent native select arrows with a locally bundled Lucide chevron.
- Mapped the shared FreshRSS base-theme colors to Atelier's semantic tokens and corrected the current FreshRSS article-title selector so list titles remain legible in dark mode, with a matching adaptive surface for theme metadata.
- Softened dark outline controls and toolbar groups with translucent borders and a lighter control shadow while preserving the light-theme contrast.
- Restored dark-mode contrast for the main-stream, important-feed, category, label, and feed-action icons in the sidebar while preserving feed favicons and the gold favorite state.
- Replaced the sidebar's arbitrary grid-row span with an explicit two-row desktop layout so short article lists remain directly below the toolbar.
- Replaced inherited table, float, absolute-position, and fixed-width layout assumptions in the header, article rows, settings forms, sidebar rows, and global feed cards with intrinsic CSS Grid and container-query layouts.
- Kept the tick visible on disabled checkboxes and radios, whose muted fill previously covered the checked state.
- Rounded only the outer edges of button groups again, so middle segments no longer render as pills between flat end caps.
- Removed the sidebar dropdown toggle's inherited negative margins and inline padding, which pushed the button out of its grid row and off-center.
- Gave dropdown menus the settings sidebar's inset, so entries, section labels and icons share one rhythm across both. Mapco's 2rem left every entry indented past its own heading, and a second, redundant 2rem rule scoped to `.dropdown-section` restated the same value at a higher specificity; it was removed. Sort menus now draw their ✓ in a reserved slot instead of a negative margin, which at the smaller inset would have placed the glyph outside the entry's hover surface.
- Extended dropdown hover surfaces across the full menu width for button entries such as logout and the mark-as-read choices. A button stays content-sized at `display: block`, so the previous `width: auto` stretched only the link and span entries.
- Made the mobile sidebar's close icon visible. Its bundled SVG stroke is `#394447`, the exact light-theme `--primary` that Mapco paints the close bar with, so the icon was invisible against its own background; in dark mode the global icon inversion left it at 1.17:1 on the inverted bar. It now uses the primary foreground in light mode and its native stroke in dark mode.
- Restored sidebar feed names below 840px, where the hidden `.no-mobile` dropdown left the title auto-placed in the intrinsic grid column and collapsed it to a few characters. Feed rows in the global view had the same defect whenever favicons were disabled. Both now place their children explicitly.

### Development

- Expanded local checks for manifest order, imports, local Markdown links, runtime asset URLs, SVG validity, RTL token parity, and license files.
- Replaced the RTL blocklist with a parser-based direction check that flags physical properties, left/right keywords, horizontal translations and shadows, and asymmetric box and radius shorthands, exempting `:dir()` rules and declarations marked `rtl-safe`. The check ignores a trailing `!important`, matches property names case-insensitively, and covers shadow values held in custom properties.
- Converted the inherited Mapco partials to logical properties, so all 15 stylesheets are direction-neutral and every RTL counterpart is generated rather than hand-maintained. RTL parity is now asserted for all of them instead of only `_variables.css`.
- Added a FreshRSS 1.29.1 component coverage matrix and enforced the required semantic token contract in local checks.

## 1.0.0 - 2026-08-14

### Added

- Reproducible RTL generation and dependency-free local release checks.
- Public documentation, license attribution, and CI verification.
- Initial Atelier release based on the official Mapco theme.
- A dedicated shadcn/ui-inspired override layer using the Mist color palette.
- 44 adapted Lucide icons and a local system-font stack.
- An RTL counterpart for the Atelier override layer.

### Changed

- Reworked the desktop layout with CSS Grid so the sidebar stretches to the bottom of the page and animates cleanly when collapsed or expanded.
- Widened the date column for longer German date strings.
- Removed excessive whitespace below the “mark all as read” control.
