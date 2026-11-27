---
name: Wispa Festival
description: A three-ink night bill for two days of indie, rock and alternative on the Jedermannswiese.
colors:
  poster-black: "#16120f"
  burnt-vermilion: "#e04e26"
  bill-cream: "#f2e6cf"
typography:
  display:
    fontFamily: "Big Shoulders Display, Impact, sans-serif"
    fontSize: "clamp(52px, 6.6vw, 112px)"
    fontWeight: 800
    lineHeight: 0.88
    letterSpacing: "0.01em"
  headline:
    fontFamily: "Big Shoulders Display, Impact, sans-serif"
    fontSize: "clamp(40px, 4.2vw, 72px)"
    fontWeight: 800
    lineHeight: 0.88
  title:
    fontFamily: "DM Sans, Arial, sans-serif"
    fontSize: "clamp(20px, 1.7vw, 28px)"
    fontWeight: 400
    lineHeight: 1.35
  body:
    fontFamily: "DM Sans, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Big Shoulders Display, Impact, sans-serif"
    fontSize: "clamp(15px, 1.5vw, 24px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "0.18em"
rounded:
  none: "0"
  emblem: "50%"
spacing:
  frame: "clamp(8px, 1.4vw, 24px)"
  sheet-edge: "clamp(16px, 3.4vw, 60px)"
  gutter: "3.4%"
  section: "clamp(40px, 6vw, 96px)"
components:
  emblem:
    textColor: "{colors.burnt-vermilion}"
    rounded: "{rounded.emblem}"
    size: "clamp(74px, 8.4vw, 132px)"
  date-plaque:
    backgroundColor: "{colors.bill-cream}"
    textColor: "{colors.poster-black}"
    rounded: "{rounded.none}"
    padding: "0.5em 1.1em 0.6em"
  button-follow:
    backgroundColor: "{colors.burnt-vermilion}"
    textColor: "{colors.poster-black}"
    rounded: "{rounded.none}"
    padding: "0.75em 1.1em"
  button-follow-hover:
    backgroundColor: "{colors.bill-cream}"
    textColor: "{colors.poster-black}"
  ticket-day:
    backgroundColor: "{colors.burnt-vermilion}"
    textColor: "{colors.poster-black}"
    rounded: "{rounded.none}"
  ticket-both:
    backgroundColor: "{colors.bill-cream}"
    textColor: "{colors.poster-black}"
    rounded: "{rounded.none}"
  lineup-slip:
    backgroundColor: "{colors.burnt-vermilion}"
    textColor: "{colors.poster-black}"
    rounded: "{rounded.none}"
---

# Design System: Wispa Festival

## Overview

**Creative North Star: "The Night Bill"**

Wispa is a hand-pulled concert poster for one night on the meadow: three flat inks, a centred composition, a spotlight beam fanning down onto the stage, lightning bolts striking in from the edges and a row of round emblems. It takes its grammar from mid-century and constructivist-influenced rock poster printing, the tradition of Shepard Fairey's Mothership poster, without borrowing any band's marks. The whole site is one sheet: a black poster printed inside a cream paper frame.

The poster is loud and symmetrical at the top and settles into readable panels below, each panel separated by a bolt divider with a vermilion star. The Wispa lettering stays the hero, in cream ink with a vermilion copy printed slightly out of register, exactly as a two-pass screen print would land.

**Key Characteristics:**
- Three inks only: Poster Black ground, Burnt Vermilion, Bill Cream.
- Centred, symmetrical hero on one axis: lettering, genres, date and place, emblems, spotlight stage, date plaque.
- Spotlight beam playing the real festival film as a black-and-vermilion duotone.
- Lightning bolts as rules and dividers; vermilion four-point stars as punctuation.
- Condensed Art Deco caps for headings and labels; DM Sans for reading text.
- Flat print: no gradients, glows, shadows or rounded cards.

## Colors

A three-ink screen print on black.

### Primary
- **Burnt Vermilion** (burnt-vermilion): the spotlight beam, emblems, prices, the follow button, the line-up slip, the misregistered lettering copy, bolt-divider stars and accents in headings. Black text sits on it (about 4.7:1); cream text never does.

### Neutral
- **Poster Black** (poster-black): the sheet's ground and all text on vermilion or cream. It's also the browser theme colour.
- **Bill Cream** (bill-cream): the paper frame around the sheet, all text on black, lightning bolts, rules, the date plaque, the two-day ticket and the map panel.

### Named Rules
**The Three Inks Rule.** Every surface uses only Poster Black, Burnt Vermilion and Bill Cream. Photography and film are printed in two of those inks, never shown in full colour.

**The Hot Ink Rule.** Vermilion marks what is loud or actionable: price, action, emblem, beam. It is never used for long reading text.

## Typography

**Display Font:** Big Shoulders Display (self-hosted, with Impact, sans-serif)
**Body Font:** DM Sans (with Arial, sans-serif)

**Character:** Tall, condensed Deco caps do all the shouting: headings, emblems, plaques, labels and ticket names. DM Sans carries every sentence a visitor actually reads. No third voice.

### Hierarchy
- **Display** (800, clamp(52px, 6.6vw, 112px), 0.88, uppercase): section headings such as "Auf der Wiese." and "Dabei ab 3 €."
- **Headline** (800, clamp(40px, 4.2vw, 72px), uppercase): headings of the information panels.
- **Title** (DM Sans 400, clamp(20px, 1.7vw, 28px), 1.35): the lead paragraph of a story block.
- **Body** (DM Sans 400, 1rem, 1.55): running German copy, about 51–54ch.
- **Label** (Deco 700, uppercase, 0.12–0.18em tracking): place line, genres, emblem captions, plaque sub-line, ticket stubs.

### Named Rules
**The Lettering Is Not Type Rule.** The Wispa name always appears as the supplied lettering, never set in a font. In the hero it is inline SVG so its letters can move; in the mast and footer it is `media/wispa-logo-cream.svg`.

**The Sentence Case Rule.** Longer German copy stays in sentence case. Only headings and short labels are set in caps.

## Layout

The page is a cream frame (clamp(8px, 1.4vw, 24px)) around a black sheet capped at 1840px with inner edges of clamp(16px, 3.4vw, 60px).

The hero is one vertical axis, centred: the lettering (up to 760px wide), genres, the date-and-place line ("Mai 2027" in vermilion), four emblems in a row, then the stage. Nothing sits above the lettering; a label there would read as a kicker. The stage is clamp(300px, 36vw, 600px) tall. Below the hero, bolt dividers separate two-column panels (8% gap, clamp(40px, 6vw, 96px) vertical padding).

Below 680px everything stacks: the emblems shrink but stay in one row of four, the beam widens, the date plaque sits in the middle of the beam and the film pause button sits under it.

## Elevation & Depth

Flat. Depth comes only from printing order: the beam behind the bolts, the plaque on top of the beam, ink over paper. Nothing has a shadow; the one exception is the film pause button's focus ring, a vermilion ring outside a cream outline.

## Shapes

- **Corners:** square everywhere, except the emblems, which are perfect circles with a vermilion ring.
- **Spotlight beam:** a trapezoid, narrow at the top (14% of the stage width on desktop) and full width at the base, standing on a stepped base of thin vermilion and black stripes under a cream line.
- **Lightning bolts:** long horizontal wedges with a two-notch zigzag, drawn in cream. The right-hand bolt is its own mirrored shape.
- **Stars:** the four-point sparkle from the Wispa lettering, in vermilion. It punctuates dividers, sits in the Foodtrucks emblem and drifts in the background.
- **Rules:** 2px cream lines above the information panels and the footer.

## Components

### Emblems
Four round vermilion badges in a row under the genres, each holding one confirmed fact: **2 Tage · 1 Bühne · ab 3 € · Foodtrucks**. A big Deco numeral or price with a small caps caption; the fourth uses the star. Use emblems only for confirmed facts.

### Spotlight Stage
The hero's centrepiece. The beam plays the festival film (`media/stage-loop.mp4`, 568×320, 1.6 MB, on screens up to 800px; `media/stage-loop-540.mp4`, 960×540, on larger screens), muted and looping, turned greyscale and multiplied onto vermilion, so it prints as a black-and-vermilion duotone. `media/buehnenblick.webp` is its poster frame. The film only loads and plays when the visitor allows motion and hasn't turned on data saving, and it pauses whenever the stage is off screen. A cream "Film anhalten / Film abspielen" button on the beam pauses and resumes it. Bolts strike in from both sides at the top, a stepped base sits at the bottom, and the date plaque sits on the beam. There is no separate film section.

### Halftone Cone
Behind the hero, a wide spotlight cone falls from the top of the sheet through the lettering into the stage beam. It is drawn as a halftone of vermilion dots on black (two offset dot grids, 10px pitch), dense at the top and thinning out towards the bottom, so the light stays within the three inks. The genre line and the date-and-place line sit on small black label blocks so they stay readable over the dots. On load the cone opens from a thin line before the stage beam switches on; under reduced motion it is simply there.

### Date Plaque
A cream plaque with a black border and a cream outline, holding "Mai 2027" in Deco caps and "Genaues Datum folgt" as a small label while the exact day is open.

### Bolt Divider
A full-width row: cream bolt, vermilion star, mirrored cream bolt. It sits between every panel and replaces plain section rules.

### Follow Button
"Auf Instagram folgen ↗", square, Poster Black text on Burnt Vermilion; hover turns it Bill Cream. It appears in the Tickets intro and the Instagram panel only.

### Ticket Stub
Square tickets with a dashed perforation and a vertical "Wispa · 2027" stub. The one-day ticket is black on vermilion; the two-day ticket is black on cream with a vermilion price. Tilted -2° and 1.5°.

### Line-up Slip
A vermilion slip with black Deco caps ("Line-up folgt"), tilted -3°, for open facts that matter.

### Map Panel
A cream panel with black text and a black "Karte laden" button (vermilion on hover). The click replaces it with the Google Maps embed in greyscale. Keep this click-to-load pattern for every third-party embed.

### Arrows and Icons
Icons come from Lucide (lucide.dev, ISC licence), copied into the page sprite rather than loaded from a CDN: arrow-up-right for external links, arrow-down-right for jumps within the page, arrow-up for "Nach oben", instagram on the follow buttons, and play / pause on the film button. They are 2px round-capped strokes in the current text colour (vermilion on line links), about 0.9em. Every icon also carries `width` and `height` attributes in the markup, so it stays small even before the stylesheet arrives. Never use text glyphs or emoji as icons. The genre separators use the four-point star (`#s-spark`).

### Navigation
Cream text links in the mast (Tickets, Programm, Anfahrt, plus Instagram ↗ on desktop), weight 600, vermilion on hover. The cream lettering sits on the left.

### Motion
- **Hero entrance (the one authored moment):** WISPA is stamped on letter by letter, FESTIVAL flips up, the sparkles pop in and keep twinkling slowly (paused off screen), and the vermilion copy slides out of register. Then the spotlight switches on from a thin line to the full beam, the bolts strike in from both edges, the emblems are stamped on one by one and the date plaque drops into place. With a mouse, the lettering and its vermilion copy follow the pointer at different depths; clicking the lettering stamps it on again.
- **Scrolling:** below the intro, elements are pasted in once as they come into view (IntersectionObserver, then a slow CSS transition of opacity, translate, rotate and scale: about 1–1.4s, ease-out, small staggers). Headings and text rise in, tickets slide in rotated and settle at their tilt, the line-up slip slaps on, the map panel rises, panel rules draw from the left and bolt dividers strike in from their outer ends while their star turns in. Nothing is tied to scroll position, so nothing stutters or stays half-revealed.
- **Reduced motion and print:** no animation at all. Everything shows in its final state; print also hides background shapes and buttons.

## Do's and Don'ts

### Do:
- **Do** keep the composition centred and symmetrical in the hero.
- **Do** print every photo as a two-ink duotone inside a shape, the way the beam carries the stage.
- **Do** separate panels with bolt dividers, not plain lines.
- **Do** put only confirmed facts on emblems and plaques, and keep open facts marked "folgt".
- **Do** tie motion to scroll position and keep every element readable in its final state without animation.

### Don't:
- **Don't** copy marks from the reference poster or any band: no airships, band symbols, band lettering or "Rock / Roll" plaques.
- **Don't** add a fourth ink, gradients, glows, drop shadows or rounded cards.
- **Don't** set cream text on vermilion, or long text in vermilion.
- **Don't** re-set the Wispa name in a font.
- **Don't** use stock photography or illustrations in place of the real festival footage.
