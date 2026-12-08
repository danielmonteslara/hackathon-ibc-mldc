# LocalFit Lab
Hackathon app · MNG304 Topic 10 · area: AI-Supported Innovation and Prototyping (I4: A product the new country doesn’t want)

## Who it is for
The marketing or expansion lead of a company whose product sells well at home and is about to open in a new country, and wants to test cheaply whether it fits local habits before launching at full scale.

## The problem
Companies launch products in new countries at full scale before testing local habits. Starbucks entered Australia in 2000; Australians had a strong café culture and found its coffee too sweet and too expensive, and in 2008 it closed 61 of its 84 stores, over 70% (Starbucks 2008 Annual Report; CNBC, July 2018). Young customers try a new brand first and share their verdict online within days, so they are the fastest and cheapest group to test with.

## What the app does
- **Main feature:** a guided market-fit test. The company enters its product once (Step 1) and clicks **Analyze my market**. The app then shows:
  - where the product clashes with local habits (Rogers' compatibility score, 0–100);
  - three ways to position the same product (4Ps of innovation: Control, Local adaptation, Low-friction trial);
  - the full cost, tax and break-even picture;
  - a **GO / PIVOT / KILL** verdict with its evidence, what is still uncertain and the next test.
- **Second feature:** one-tap photo polls for local Gen Z (Pro, test-mode checkout).
  - The riskiest assumptions become this-or-that photo cards, translated into the local language and exported as 1080×1920 story images.
  - Locals answer them on a one-tap voting screen with no account, and results appear by city and age.
  - The pass mark is fixed before voting and locks with the first vote, and break-even is recalculated at the price locals actually pick.

## How to try it
1. Open the live link (works on a phone, no login).
2. Click **Load demo: Starbucks in Australia**, then **Show my results**.
3. Unlock the photo polls with the test-mode checkout (no real payment). The verdict changes from WAIT to **PIVOT**.
4. Or type your own product, home country and target country in Step 1 and click **Analyze my market**.

## Live link
https://mellifluous-blancmange-718a98.netlify.app

## Where the course models are in the app
| Course model | Where the user sees it |
|---|---|
| Rogers – compatibility | Step 2: five habit-fit ratings → 0–100 score; the two weakest are flagged “Clash → poll” |
| 4Ps of innovation – Position | Step 3: A Control · B Local adaptation (fixes the weakest fit) · C Low-friction trial, each with its margin |
| Rogers – trialability · Houde & Hill (role prototype) | Step 4: photo polls test what the product means to locals, with no store and no stock |
| Cheap experiments · say vs do | Step 4: the pass mark is set before posting and locks once voting starts; Step 5 shows the capital protected |
| Jagged frontier | Steps 2–5: the engine drafts estimates, variants and translations; every estimate is labelled and locals decide |

## Built with
- One file, `index.html` (HTML, CSS and JavaScript, no framework, no build step)
- Free public APIs without keys: World Bank (inflation, GDP, population), Frankfurter (ECB exchange rates), REST Countries
- AI tools used to write the code: Claude Code (Anthropic), Gemini (Google)
- Hosted on Netlify

## Data and honesty
- All data in this app is invented example data, clearly labelled. A real analysis starts with zero votes.
- Data is saved only in the browser (localStorage). There is no server, no login and no automatic sync. Votes from other phones are merged with a project file and a votes file.
- The analysis engine inside the app is rule-based: no language model runs in the app.
- The checkout is a test-mode simulation and nothing is charged. Social-media posts are previews.
- No API keys or passwords in this repository.

## Team
Builders: Leonas, Daniel · Product lead: Kristupas · Researcher: Dovilė · Tester and video lead: Justė, Ūla
