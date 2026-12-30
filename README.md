# Tarot Studio

![Preview](preview.png)

Live demo: https://tarot-studio-tool.pages.dev/

A tarot reading that runs entirely in your browser. Pick a topic, ask your question, shuffle the deck and flip your cards one by one. Every card comes with a plain-English reading, upright or reversed, and at the end you get a short summary that ties the whole spread together.

It is meant for fun and reflection. The app says so itself: tarot cannot predict the future, so treat it as a nudge to think.

## What it does

- Ten topics to choose from: general, love, future, career, study, money, health, self-growth, family and yes/no
- Three spreads: one card, three cards (past, present, future), or a full ten-card Celtic Cross
- A full 78-card deck, Major and Minor Arcana, with reversed meanings
- Pick the cards yourself from the fanned deck, or let it deal for you
- Optional name and time frame (today, this week, this month, this year) woven into the reading
- Same question on the same day deals the same cards, if you want it to
- Auto-flip mode, reveal-all, and a reading panel with every card explained
- Record your reading as a video, framed free, 9:16, 16:9 or 1:1
- Save the finished reading as a PDF

## How to use it

Open the live demo, hit New reading, choose a topic and type your question. Shuffle and deal, then tap each card to flip it. When you are done, save the PDF or record the whole thing to share.

To run it locally, just open `index.html` in a browser. There is no build step and nothing to install.

## Tech

One self-contained HTML file. Vanilla JavaScript, drawn on canvas, no dependencies and no server. Readings are generated on your device, so your questions never leave the browser.
