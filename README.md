# JD(U) Assam website

Website for Janata Dal (United), Assam Pradesh. A single static page (`index.html`) with no build step: open it in a browser to view it.

## Features
- Language switcher: English, हिन्दी, অসমীয়া (remembers the visitor's choice)
- Featured Assam leader with photo and name, plus the National President
- About, vision, news, join form and contact sections
- Assam office: Gonesh Ghat, Near DC Office, Tezpur, Sonitpur 784001 · +91 99547 99728 · jduasom@gmail.com

## Setting the Assam leader
1. Save the leader's photo as `assets/assam-leader.jpg` (portrait, about 4:5).
2. In `index.html`, edit the `LEADER` object at the top of the `<script>` block: name, place and quote in each language.
3. To change the role label, edit `leaderRole` in each language inside `T`.

Until the photo is added, a placeholder silhouette is shown.

## Editing text
All page text is in the `T` object in `index.html`, with one entry per language (`en`, `hi`, `as`). Change the same key in all three.

## Still to fill in
- Leader's name, role and photo
- Assam news and press releases
- Assam unit history and social media accounts
- Native-speaker review of the Hindi and Assamese text

## Sources
General party text (history, about, national president's profile), the rally photo and the national president's photo come from jdu.org.in. Assam contact details come from the Assam unit's letterhead.
