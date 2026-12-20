# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Elii, the recipient: a private gift from Davii (David). She opens it mostly on her phone to read the letter, listen to their song, tick off the shared list, redeem vouchers, spin the wheel, answer the question and write on the message wall. Davii edits all content from `#editar` (email/password login).

## Product Purpose
A private, personal love-story page for one couple. Success: Elii feels it was made only for her, comes back to it, and uses its interactive parts (list, vouchers, wall).

## Positioning
Not a template product: one couple's real photos, words, places, song and shared state, saved live so both see the same thing from any device.

## Operating Context
Opened from a shared link (GitHub Pages), usually on a phone, often privately. The owner edits from desktop or phone. Supabase stores content and state; a GitHub Actions keepalive pings it every 3 days.

## Capabilities and Constraints
- Static HTML/CSS/JS on GitHub Pages; Supabase (table `pagina`, `mensajes`, storage `media`, RPCs for visitor actions). Local-storage fallback without keys.
- Sections: opening gate, title + live counter, song player, letter, "what I love most", places, checkable list, vouchers, date wheel, final question with answer, message wall, closing line.
- All copy and data are the owner's; the design must never change content, information or purpose.
- Spanish UI. Up to 6 photos and one song.

## Brand Commitments
Names "Davii & Elii" / "Elii". Binding visual reference supplied by the owner (2026-12-20): a dark, cinematic romantic look (near-black, burgundy glow, warm gold, script titles, glowing hearts, framed photos, boxed countdown). Use it for design and structure only; no added "Capítulo" numbering.

## Evidence on Hand
Six real phone photos (stadiums in Madrid, Huelva, Sevilla; dinners; selfies), song "Te Voy A Esperar" (Juan Magán), letter, list, vouchers, places, wheel options, question, wall messages, all in Supabase. No testimonials, prices or claims exist; do not invent any.

## Product Principles
1. Her content leads; chrome recedes.
2. Every interaction saves reliably and says so.
3. Private and personal: nothing generic, nothing that reads like a template.
4. Phone first.

## Accessibility & Inclusion
Readable contrast on dark surfaces, reduced-motion respected, keyboard and screen-reader access for all actions.
