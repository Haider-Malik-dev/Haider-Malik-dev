<img src="banner.svg" alt="Malik Haider, AI Engineer" width="100%">

<div align="center">

AI engineer building LLM features into real products, mostly for insurance. I've spent over three years shipping production platforms on Laravel, React and TypeScript, and most of my work now is on the model side: assistants, AI-driven CRM workflows, and the evaluation and validation that keep them reliable.

[![Portfolio](https://img.shields.io/badge/Portfolio-17202b?style=for-the-badge)](https://haider-malik-dev.github.io)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0a66c2?style=for-the-badge)](https://www.linkedin.com/in/haider-malik-dev)

</div>

## Open-source projects

<table>
<tr>
<td width="50%" valign="top">

### [docqa-rag](https://github.com/Haider-Malik-dev/docqa-rag)

Ask questions about your own documents and get answers that cite the file and page. Hybrid retrieval with an optional reranker, and questions the documents don't cover are refused.

`Python` `FastAPI` `Claude` `fastembed`

</td>
<td width="50%" valign="top">

### [mcp-policy-server](https://github.com/Haider-Malik-dev/mcp-policy-server)

MCP server that gives Claude Desktop or Claude Code read-only access to insurance policies, claims, quotes and policy wording, with PII masking and an audit log.

`Python` `MCP SDK` `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [smog-forecast](https://github.com/Haider-Malik-dev/smog-forecast)

Forecasts tomorrow's PM2.5 for Lahore, Karachi, Islamabad and Peshawar at 6 pm the evening before, with a range and the chance of a very unhealthy day. Average error is 12% lower than assuming the last 24 hours repeat.

`Python` `scikit-learn` `pandas`

</td>
<td width="50%" valign="top">

### [scam-triage](https://github.com/Haider-Malik-dev/scam-triage)

Sorts reported scam texts by type, names the pressure tactics and says what to do next. Gets the type right for 80.7% of texts from campaigns it has never seen, against 60.0% for keyword rules.

`Python` `scikit-learn` `SciPy`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [complaint-wait](https://github.com/Haider-Malik-dev/complaint-wait)

Tells you whether a complaint to New York's 311 line is taking unusually long, and what to expect from here. Its "nine in ten are closed by then" figure held for 86.0% of 52,089 later complaints.

`Python` `scikit-learn` `pandas`

</td>
<td width="50%" valign="top">

### [voice-notes](https://github.com/Haider-Malik-dev/voice-notes)

Searches a folder of voice messages by the words said in them, offline, and gives the file, the minute and the sentence. The right recording out of 100 came first for 92% of 257 searches.

`Python` `Whisper` `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [roman-urdu](https://github.com/Haider-Malik-dev/roman-urdu)

Writes Urdu typed in English letters in Urdu script, and finds a word however it was spelled. Word error rate is 15.9% on 4,880 sentences, against 49.8% for the best simple method.

`Python` `NumPy` `NLP`

</td>
<td width="50%" valign="top">

### [claim-frequency](https://github.com/Haider-Malik-dev/claim-frequency)

Predicts motor insurance claims on 678,013 French policies. Compares a Poisson GLM with gradient boosting, including a version that never predicts fewer claims for a worse driving record.

`Python` `scikit-learn` `pandas`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [leaf-check](https://github.com/Haider-Malik-dev/leaf-check)

Tells bean rust, angular leaf spot and healthy leaves apart from one phone photo, offline. Says "cannot tell" when the photo is bad or shows another plant.

`Python` `DINOv2` `ONNX Runtime`

</td>
<td width="50%" valign="top">

### [pii-redactor](https://github.com/Haider-Malik-dev/pii-redactor)

Swaps personal data in insurance text for placeholders before an LLM call and restores it in the reply. Checksum-validated regex plus optional spaCy.

`Python` `spaCy` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [injection-guard](https://github.com/Haider-Malik-dev/injection-guard)

Checks emails, documents and tool results for hidden instructions before an LLM reads them. Named rules, decoding of disguised text and an optional classifier.

`Python` `scikit-learn`

</td>
<td width="50%" valign="top">

### [sql-agent](https://github.com/Haider-Malik-dev/sql-agent)

A tool-using agent that answers plain-English questions about a SQLite database with guarded, read-only SQL.

`Python` `Claude tool use` `sqlglot`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [llm-gateway](https://github.com/Haider-Malik-dev/llm-gateway)

Proxy for the Anthropic API with response caching, retries, per-key daily token budgets and a cost log.

`Python` `FastAPI` `httpx` `SQLite`

</td>
<td width="50%" valign="top">

### [llm-trace](https://github.com/Haider-Malik-dev/llm-trace)

Records an LLM app's model and tool calls in a local SQLite file and shows each run as a tree or an HTML timeline. Prompts are not stored by default.

`Python` `SQLite` `Anthropic SDK`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [intent-classifier](https://github.com/Haider-Malik-dev/intent-classifier)

Banking intent classification on BANKING77: TF-IDF baselines, a BERT-Tiny fine-tune, and a confidence threshold that sends unsure messages to a person.

`Python` `scikit-learn` `Transformers`

</td>
<td width="50%" valign="top">

### [invoice-extractor](https://github.com/Haider-Malik-dev/invoice-extractor)

Structured data from invoice PDFs and images, checked against accounting rules and flagged for review when they fail.

`Python` `Claude` `Pydantic` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [llm-evals](https://github.com/Haider-Malik-dev/llm-evals)

Tests prompts and models from YAML suites, with cost tracking, run comparison, and pass-rate and per-case baseline gates for CI.

`Python` `asyncio` `Jinja2`

</td>
<td width="50%" valign="top">

### [agent-skills](https://github.com/Haider-Malik-dev/agent-skills)

Four Claude Code skills that check README numbers against result files, score retrieval, review agent inputs and look for real personal data in test files.

`Python` `Agent Skills`

</td>
</tr>
</table>

## Websites

Twelve concept designs, drawn entirely in code. Noonmark is an invented apartment tower ([code](https://github.com/Haider-Malik-dev/apartment-tour-3d)). The other eleven are each built around one movement: three are there to be played with, and eight are for invented businesses. [See those eleven](https://haider-malik-dev.github.io/react-motion-sites/) or [read their code](https://github.com/Haider-Malik-dev/react-motion-sites).

<table>
<tr>
<td colspan="2" valign="top">

<a href="https://haider-malik-dev.github.io/apartment-tour-3d/"><img src="https://haider-malik-dev.github.io/apartment-tour-3d/share.jpg" alt="A slim apartment tower on a headland by the sea, in late afternoon light" width="100%"></a>

### [Noonmark](https://haider-malik-dev.github.io/apartment-tour-3d/)

A 3D apartment tower you can walk through. Turn the tower, open a floor to see the home from above, then walk through its rooms. Set the hour and the month, and the sun moves to where it would really be near Karachi. Each room says when direct sun reaches its floor.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/namesake/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/namesake.jpg" alt="An orange flower growing through the name Oscar" width="100%"></a>

### [Namesake](https://haider-malik-dev.github.io/react-motion-sites/namesake/)

A flower for every name. Type a name and its flower opens in real-time 3D. The letters decide the petals and the colours, so the same name always grows the same flower. Up to twelve names make a bunch you can save as a picture or send as a link.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/roost/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/roost.jpg" alt="Thousands of birds spelling hello over a lake at sunset" width="100%"></a>

### [Roost](https://haider-malik-dev.github.io/react-motion-sites/roost/)

Ten thousand starlings. They scatter from your pointer and fly into the letters of any word you type. Each bird steers by the seven nearest to it.

</td>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/nonpareil/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/nonpareil.jpg" alt="The word Nonpareil in marbled ink, with a line dragged through it" width="100%"></a>

### [Nonpareil](https://haider-malik-dev.github.io/react-motion-sites/nonpareil/)

A tray of marbling ink. Drop ink, comb it into patterns, then lay the paper on it and keep the print.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/norrvik/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/norrvik.jpg" alt="A steel gear in 3D beside the words The gear that works by bending" width="100%"></a>

### [Norrvik](https://haider-malik-dev.github.io/react-motion-sites/norrvik/)

Gears for robot joints. Scrolling takes a strain wave gear apart in real-time 3D, goes in close on its teeth and ends inside a robot arm. Then you size a joint, and the arm changes to match.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/pinfold/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/pinfold.jpg" alt="A padlock cut open, with a key lifting six coloured pins" width="100%"></a>

### [Pinfold](https://haider-malik-dev.github.io/react-motion-sites/pinfold/)

Brass padlocks. Scrolling takes the front off a padlock, slides the key in and turns it. Then you cut a key for a new lock.

</td>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/swayne/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/swayne.jpg" alt="A golden ball on cables with pistons round it, inside the top of a tower" width="100%"></a>

### [Swayne](https://haider-malik-dev.github.io/react-motion-sites/swayne/)

Dampers for tall buildings. Scrolling climbs a swaying tower in a storm to the 400&nbsp;tonne ball that steadies it. Then you tune the ball, and the same tower without one sways beside it.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/pellam/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/pellam.jpg" alt="A camera lens in 3D beside the words Six pieces of glass, one sharp point" width="100%"></a>

### [Pellam](https://haider-malik-dev.github.io/react-motion-sites/pellam/)

A camera lens. Scrolling opens the lens, sends light through its six pieces of glass and closes the iris. Then you focus on a harbour at night, choose an aperture and keep the picture.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/skerry-line/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/skerry-line.jpg" alt="A nautical chart with a ferry at the island of Ansey" width="100%"></a>

### [Skerry Line](https://haider-malik-dev.github.io/react-motion-sites/skerry-line/)

An island ferry. Scrolling sails the boat along a nautical chart and stops at each port. The timetable finds your next boat.

</td>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/cone-nine/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/cone-nine.jpg" alt="A glowing pot in a kiln at 1,000 degrees" width="100%"></a>

### [Cone Nine](https://haider-malik-dev.github.io/react-motion-sites/cone-nine/)

A pottery studio. Scrolling fires a pot from 20 to 1,280&nbsp;°C, and the page takes its colours from the kiln. Then you pick a glaze.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/loose-strings/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/loose-strings.jpg" alt="The words Loose Strings hanging on strings" width="100%"></a>

### [Loose Strings](https://haider-malik-dev.github.io/react-motion-sites/loose-strings/)

A puppet festival. The title hangs on twelve strings you can pull. Choose a show and a marionette acts it out.

</td>
<td width="50%" valign="top">

<a href="https://haider-malik-dev.github.io/react-motion-sites/dry-bunting/"><img src="https://haider-malik-dev.github.io/react-motion-sites/previews/dry-bunting.jpg" alt="A crowd in the rain under a yellow and white umbrella" width="100%"></a>

### [Dry Bunting](https://haider-malik-dev.github.io/react-motion-sites/dry-bunting/)

Weather cover for events. The umbrella is as wide as the cover you choose, and the rain lands on whoever is left outside it.

</td>
</tr>
</table>

`React` `TypeScript` `GSAP` `Three.js` `Vite`

## At work

Private company code, so not on this profile:

- **Insure123 AI CRM:** classifies email, WhatsApp and live-chat messages, drafts replies from each contact's history and suggests next actions on deals, with an approval step for AI actions
- **Insure123 broker platform:** ten quote journeys, client and affiliate portals and a staff CRM, on Laravel 12 and React with TypeScript
- **i23.ai partner sites:** event insurance with live quotes and Stripe checkout, and agency sites whose quote journeys feed a staff CRM

## Tools

<div align="center">

![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-b85c3e?style=for-the-badge&logo=claude&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-0f7a5f?style=for-the-badge)
![Gemini API](https://img.shields.io/badge/Gemini_API-4f6fd8?style=for-the-badge&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-9a6700?style=for-the-badge&logo=huggingface&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-b45309?style=for-the-badge&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00796b?style=for-the-badge&logo=fastapi&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-d92d20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-0e7490?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-35637f?style=for-the-badge&logo=mysql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-23805a?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1d63ed?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1f6feb?style=for-the-badge&logo=githubactions&logoColor=white)

</div>
