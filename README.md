# AI Royal Council

**Four AI advisors debate royal decisions and deliver a reasoned verdict to the throne.**

Live demo: https://ai-royal-council-raghavendra-dubeys-projects.vercel.app

## What it does
A ruler submits a dilemma and receives four distinct perspectives:
- **Strategist** — long-term strategy, alliances and opportunity.
- **Warlord** — security, threats and defensive readiness.
- **Treasurer** — economic impact, resources and cost.
- **Shadow** — hidden motives, uncertainty and political risk.

The **Council Conflict** section makes disagreement visible before the final recommendation. The ruler can accept, reject or override the verdict.

## Run locally
No build step or package installation is required.

1. Clone this repository.
2. Open `index.html` in a modern browser.
3. Enter a dilemma and select **Convene the Council**.

Without an API key, the app runs a labelled sample simulation. For live AI analysis, create a Gemini API key and paste it into the optional key field.

## AI integration and privacy
Live mode calls the Gemini 2.5 Flash generateContent API directly from the browser and requests structured JSON. One model response is orchestrated into four role-based perspectives and a verdict; these are not four independently running agents.

The key is not written to local storage or sent to this project's own server. However, a key entered in a browser is visible to that browser session and developer tools. Use a restricted, temporary key for demos; never embed a permanent secret in public source. For production, move API calls behind a secured backend.

## Tech
HTML5 · CSS3 · Vanilla JavaScript · Google Gemini API (optional) · Vercel

## Hackathon theme
An original fantasy-inspired exploration of power, alliances, betrayal and strategic choices. Not affiliated with any existing fantasy franchise.

## Responsible use
A creative decision-support prototype, not an authority for real military, financial or political decisions. AI outputs may be incomplete or incorrect. Human judgment remains final.

## License
MIT
