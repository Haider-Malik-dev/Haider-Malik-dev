<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="header-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="header-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="header-wide-dark.svg">
  <img src="header-wide-light.svg" alt="I build LLM features into insurance software, and small AI projects that show their test results." width="100%">
</picture>

Full-stack engineer with over three years of shipping production platforms on Laravel, React and TypeScript. Most of my work now is on the model side: assistants, AI-driven CRM workflows, and the evaluation and validation that keep them reliable.

**[Portfolio](https://haider-malik-dev.github.io/)** &nbsp;&nbsp; **[LinkedIn](https://www.linkedin.com/in/haider-malik-dev)**

## AI projects

Each one is open source and comes with its tests. The second line is its measured result, or its hardest limit.

### Finding answers in documents and data

<table>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/docqa-rag"><b>docqa-rag</b></a></td><td width="76%">Answers questions about a folder of documents and cites the file and page.<br>Refuses <b>8 of 10</b> questions the documents don't cover, and wrongly refuses 1 of 30 they do.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/mcp-policy-server"><b>mcp-policy-server</b></a></td><td width="76%">MCP server that lets an assistant search insurance policies, claims, quotes and policy wording, read-only.<br><b>194 tests</b> pass, including sessions through the official MCP client.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/voice-notes"><b>voice-notes</b></a></td><td width="76%">Searches voice messages by the words said in them and gives the file, the minute and the sentence.<br>The right recording out of 100 came first for <b>92%</b> of 257 searches.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/sql-agent"><b>sql-agent</b></a></td><td width="76%">Answers plain-English questions about a SQLite database.<br>A read-only connection still let <code>VACUUM INTO</code> copy the database; <b>now blocked</b>.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/invoice-extractor"><b>invoice-extractor</b></a></td><td width="76%">Turns invoice PDFs and images into typed, checked data.<br>Property tests caught <b>three</b> amount-parsing bugs, such as Rs. 450.00 read as 45000.</td></tr>
</table>

### Predicting and sorting

<table>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/smog-forecast"><b>smog-forecast</b></a></td><td width="76%">Forecasts tomorrow's air pollution in Lahore, Karachi, Islamabad and Peshawar.<br>Average error <b>13% lower</b> than assuming the last 24 hours repeat.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/scam-triage"><b>scam-triage</b></a></td><td width="76%">Sorts scam texts by type, names the pressure tactics and says what to do next.<br>Names the type of <b>81.1%</b> of texts from campaigns it has never seen, against 61.7% for keyword rules.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/complaint-wait"><b>complaint-wait</b></a></td><td width="76%">Says whether a complaint to New York's 311 line is taking unusually long.<br>Its "nine in ten are closed by then" figure held for <b>86.0%</b> of 52,089 later complaints.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/claim-frequency"><b>claim-frequency</b></a></td><td width="76%">Predicts how many claims a motor policy will have in a year.<br>Gradient boosting reaches a Gini of <b>0.3368</b> against 0.2849 for a Poisson GLM, on 135,827 held-out policies.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/leaf-check"><b>leaf-check</b></a></td><td width="76%">Tells bean rust, angular leaf spot and healthy leaves apart from one phone photo, offline.<br>Answers 84.4% of 128 test photos and is right on <b>98.1%</b> of those; for the rest it says "cannot tell".</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/roman-urdu"><b>roman-urdu</b></a></td><td width="76%">Writes Urdu typed in English letters in Urdu script, and finds a word however it was spelled.<br>Word error rate <b>13.0%</b> on 4,880 sentences, against 49.6% for the best simple method.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/intent-classifier"><b>intent-classifier</b></a></td><td width="76%">Sorts banking support messages into 77 intents.<br>Routes 91.0% of messages at <b>95.3%</b> accuracy and sends the rest to a person.</td></tr>
</table>

### Keeping LLM apps safe and measured

<table>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/injection-guard"><b>injection-guard</b></a></td><td width="76%">Checks emails and documents for hidden instructions before an LLM reads them.<br>Catches <b>44 of 60</b> attacks in a public test set, with 0 of 56 harmless texts flagged.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/pii-redactor"><b>pii-redactor</b></a></td><td width="76%">Takes personal data out of insurance text before an LLM call and puts it back in the reply.<br>Name detection F1 <b>0.930</b> on a synthetic test set, not real data.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/llm-evals"><b>llm-evals</b></a></td><td width="76%">Scores prompt variants against test cases on every change.<br>CI fails when <b>any case</b> that passed in the baseline run fails now.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/llm-gateway"><b>llm-gateway</b></a></td><td width="76%">Proxy in front of the Anthropic API with caching, retries, token budgets and cost logs.<br>With 20% of upstream calls failing, retries raised success from 81.5% to <b>100%</b>.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/llm-trace"><b>llm-trace</b></a></td><td width="76%">Records an LLM app's model and tool calls and shows each run as a tree or a timeline.<br>Adds <b>0.06 to 0.13 ms</b> per recorded step.</td></tr>
<tr><td width="24%" valign="top"><a href="https://github.com/Haider-Malik-dev/agent-skills"><b>agent-skills</b></a></td><td width="76%">Four Claude Code skills that check an AI project before it goes public.<br><b>225 tests</b> pass; how reliably Claude picks the right skill is not measured.</td></tr>
</table>

## 3D and motion websites

Concept designs in React, TypeScript and three.js. No photos or stock models; everything is drawn in code.

<a href="https://haider-malik-dev.github.io/apartment-tour-3d/"><img src="https://haider-malik-dev.github.io/apartment-tour-3d/share.jpg" alt="A slim apartment tower on a headland by the sea, in late afternoon light" width="100%"></a>

**[Noonmark](https://haider-malik-dev.github.io/apartment-tour-3d/)** is an invented apartment tower with sixteen levels, and no two share a plan. Slide the floors apart, ride the glass lift from the parking to the roof garden, and see when the sun reaches each room. ([code](https://github.com/Haider-Malik-dev/apartment-tour-3d))

<table>
<tr><td width="50%" valign="top"><a href="https://haider-malik-dev.github.io/stadium-seats-3d/"><img src="https://haider-malik-dev.github.io/previews/amaltas-ground.jpg" alt="A full cricket ground under floodlights, with a clock tower on the pavilion" width="100%"></a><br><a href="https://haider-malik-dev.github.io/stadium-seats-3d/"><b>Amaltas Ground</b></a><br>Try any of 12,288 seats in an invented Lahore cricket ground: the view, the shade by the hour and a six. (<a href="https://github.com/Haider-Malik-dev/stadium-seats-3d">code</a>)</td><td width="50%" valign="top"><a href="https://haider-malik-dev.github.io/plot-to-house-3d/"><img src="https://haider-malik-dev.github.io/previews/plot-to-house.jpg" alt="A scale model of a courtyard house with an arched balcony" width="100%"></a><br><a href="https://haider-malik-dev.github.io/plot-to-house-3d/"><b>Plot to house</b></a><br>Choose a plot in marlas and a model of a house that fits it builds itself, with a plan you can print. (<a href="https://github.com/Haider-Malik-dev/plot-to-house-3d">code</a>)</td></tr>
</table>

<a href="https://haider-malik-dev.github.io/night-train-3d/"><img src="https://haider-malik-dev.github.io/previews/night-train-large.jpg" alt="A dark red sleeper train on a hill above the sea just after sunset" width="100%"></a>

**[The Saltarel](https://haider-malik-dev.github.io/night-train-3d/)** is an invented night train from the sea to the snow. Lift the roof off any of six carriages, stand on any of eight platforms, or lie in a berth and see what its window gets under that night's real sun and moon. ([code](https://github.com/Haider-Malik-dev/night-train-3d))

Eleven more, each built around one movement:

<table>
<tr><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/namesake/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/namesake.jpg" alt="An orange flower growing through the name Oscar" width="100%"><br>Namesake</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/roost/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/roost.jpg" alt="Thousands of birds spelling hello over a lake at sunset" width="100%"><br>Roost</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/nonpareil/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/nonpareil.jpg" alt="The word Nonpareil in marbled ink, with a line dragged through it" width="100%"><br>Nonpareil</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/norrvik/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/norrvik.jpg" alt="A steel gear in 3D beside the words The gear that works by bending" width="100%"><br>Norrvik</a></td></tr>
<tr><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/pinfold/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/pinfold.jpg" alt="A padlock cut open, with a key lifting six coloured pins" width="100%"><br>Pinfold</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/swayne/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/swayne.jpg" alt="A golden ball on cables with pistons round it, inside the top of a tower" width="100%"><br>Swayne</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/pellam/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/pellam.jpg" alt="A camera lens in 3D beside the words Six pieces of glass, one sharp point" width="100%"><br>Pellam</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/skerry-line/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/skerry-line.jpg" alt="A nautical chart with a ferry at the island of Ansey" width="100%"><br>Skerry Line</a></td></tr>
<tr><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/cone-nine/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/cone-nine.jpg" alt="A glowing pot in a kiln at 1,000 degrees" width="100%"><br>Cone Nine</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/loose-strings/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/loose-strings.jpg" alt="The words Loose Strings hanging on strings" width="100%"><br>Loose Strings</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/dry-bunting/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/dry-bunting.jpg" alt="A crowd in the rain under a yellow and white umbrella" width="100%"><br>Dry Bunting</a></td><td width="25%" valign="top"><a href="https://haider-malik-dev.github.io/react-motion-sites/">All eleven</a><br><br><a href="https://github.com/Haider-Malik-dev/react-motion-sites">Code</a></td></tr>
</table>

## At work

Private company code, so not on this profile:

- **Insure123 AI CRM:** classifies email, WhatsApp and live-chat messages, drafts replies from each contact's history and suggests next actions on deals, with an approval step for AI actions
- **Insure123 broker platform:** ten quote journeys, client and affiliate portals and a staff CRM, on Laravel 12 and React with TypeScript
- **i23.ai partner sites:** event insurance with live quotes and Stripe checkout, and agency sites whose quote journeys feed a staff CRM

## Tools

| | |
|---|---|
| **Models** | Claude API, OpenAI API, Gemini API, Hugging Face, scikit-learn |
| **Back end** | Python, FastAPI, PHP, Laravel, MySQL, Supabase |
| **Front end** | React, TypeScript, three.js |
| **Shipping** | Docker, GitHub Actions |
