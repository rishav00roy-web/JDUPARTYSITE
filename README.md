# JD(U) Assam website

Website for Janata Dal (United), Assam Pradesh. A single static page (`index.html`) with no build step: open it in a browser to view it.

## Features
- Language switcher: English, हिन्दी, অসমীয়া (remembers the visitor's choice)
- Featured Assam leader with photo and name, plus the National President
- JD(U) in numbers: MLAs, MPs, Union ministers and Bihar ministers, each with its source and date
- The 85 JD(U) MLAs in Bihar, searchable by name or constituency
- About, vision, news, join form and contact sections
- Assam office: Gonesh Ghat, Near DC Office, Tezpur, Sonitpur 784001 · +91 99547 99728 · jduasom@gmail.com

## Setting the Assam leader
1. Save the leader's photo as `assets/assam-leader.jpg` (portrait, about 4:5).
2. In `index.html`, edit the `LEADER` object at the top of the `<script>` block: name, place and quote in each language.
3. To change the role label, edit `leaderRole` in each language inside `T`.

Until the photo is added, the party logo stands in for it. While the `LEADER` names are empty, the role (State President) is shown as the heading.

## Updating the numbers
The four figures are in the `STATS` object in the `<script>` block. Each has a `value`, an `asOf` date (YYYY-MM-DD) and a source link (`url`). Change all three together, and the matching sentence in `T` (`sMlaD`, `sMpD`, `sBiharD`) in all three languages.

The MLA list is the `MLAS` array: constituency number, constituency, name, and `1` for a woman member. Source: Know Your MLA on vidhansabha.bihar.gov.in. Raw data is kept outside the repo.

## Editing text
All page text is in the `T` object in `index.html`, with one entry per language (`en`, `hi`, `as`). Change the same key in all three.

## Still to fill in
- Leader's name and photo
- Assam unit's own map pin and social media accounts (the map shows the office address; social links are the national accounts)
- Assam news and press releases
- Assam unit history and social media accounts
- Native-speaker review of the Hindi and Assamese text

## Sources
General party text (history, about, national president's profile), and the photos of the national president come from jdu.org.in. Assam contact details come from the Assam unit's letterhead. Numbers: Bihar Vidhan Sabha (MLAs, party position as of 14 Oct 2026), jdu.org.in and the Election Commission of India (MPs), PM India (Union ministers), All India Radio News, 7 May 2026 (Bihar council of ministers).

The page's sharing tags use https://jdu-one.vercel.app. If the site moves to its own domain, update `og:url`, `og:image` and `canonical` in the `<head>`.
