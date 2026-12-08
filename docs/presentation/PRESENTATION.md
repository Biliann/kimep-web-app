# KIMEP Pathway: how it works (for the presentation and the paper)

Independent student project. Not an official KIMEP service. Facts verified on 18 and 19 November 2026.

## 1. The idea in three sentences

Applicants to KIMEP have to collect scores, prices, documents and deadlines from many pages. KIMEP Pathway puts the most important answers in one small website in Russian, Kazakh and English. An AI assistant answers free-text questions, but only from a verified handbook of KIMEP sources, and it never does the arithmetic itself.

## 2. Tech stack

| Layer | Technology | What it does here |
|---|---|---|
| Interface | React 19 + TypeScript | Builds the five pages from components. TypeScript catches mistakes before the site runs. |
| Build and dev server | Vite 6 | Runs the site locally and produces the static files. |
| Backend | One serverless function, `/api/chat` (Node.js, Vercel) | The only server code. It keeps the API key secret and talks to the AI model. |
| AI model | NVIDIA NIM, Gemma 4 31B (two fallback models) | Cloud language model reached by an API. |
| Style | Plain CSS, Roboto font, lucide icons | Purple header and clean grid inspired by kimep.kz. |
| Tests | Node test runner, axe-core, Playwright | 45 unit tests, 78 assistant questions, accessibility checks. |

There is no database, no login and no analytics. The chosen language, program and checklist are stored only in the visitor's own browser (localStorage).

## 3. The screenshots, one by one

Note: the three screenshots you sent show the first version of the site. The newer screenshots in this folder show the current restyled version. The content logic is the same.

### Home page (`home-en.png`, `home-ru.png`, `home-kk.png`, `home-mobile-ru.png`)
- Purpose: orient the visitor in five seconds. Pick your program once, and the whole site remembers it.
- Three key numbers update with the program: UNT minimum (50 of 140 for most programs), tuition per credit (163 230 KZT), application deadline (15 August 2027).
- Links go to the four tasks applicants care about: scores, cost, documents, contacts.
- Built with: React components, program list in `src/programs.ts`, facts in `src/data.ts`.
- On phones the top menu turns into a bottom tab bar and the page has no horizontal scroll.

### UNT score checker (`checker-result-en.png`, your second screenshot)
- Purpose: answer "do my scores qualify?" instantly.
- The visitor chooses who they are (school graduate, college graduate, international), says whether they took the program's profile subjects, and types five section scores.
- The result states the total (for example 109 of 140), checks the total minimum and each section minimum, and always says it is not an admission decision.
- Built with: a pure function in `src/checker.ts`. It has no AI and is covered by unit tests, so the answer is always the same for the same input.

### Cost calculator (`cost-en.png`)
- Purpose: show a realistic first-year price instead of only a price per credit.
- Inputs: credits per semester, number of semesters or whole program, residence hall, Foundation English levels, and a "what if a grant covers X percent" slider.
- Output: a table with tuition, mandatory fees and the textbook deposit, shown separately because the deposit is not tuition.
- Example in the picture: 15 credits x 2 semesters x 163 230 KZT = 4 896 900 KZT tuition, 4 995 990 KZT in total with fees.
- Built with: `src/tuition.ts`, again plain tested code, no AI.

### Sourced screenshot of kimep.kz (`source-figure-en.png`)
- Purpose: let the reader see the original official table next to our summary.
- It is a Playwright screenshot of the official application dates table (no photos of people), with a caption that names the source, the date taken, and a link to the original page. The original page is in Kazakh, and the caption says so.

### AI assistant (`assistant-tuition-en.png`, `assistant-unt-ru.png`, your third screenshot)
- Purpose: answer questions the fixed pages cannot, such as "what documents do I need and by when" or "how much is a year for Computer Science at 15 credits".
- Every answer ends with source links to the official documents it used, and sometimes a button that opens the matching page or calculator.
- The grey note under the input says: AI can make mistakes, check with official sources.

## 4. How the AI assistant works under the hood

Key point for the professor: the model was not trained or fine-tuned. It is given a verified handbook with every question, and it is told to answer only from that handbook. This approach is called grounding (a simple form of retrieval-augmented generation). Think of it as an open-book exam.

Step by step:

1. The visitor types a question in the chat window (`src/Assistant.tsx`).
2. The browser sends the last messages to our own endpoint `/api/chat`, not directly to NVIDIA. This way the API key never reaches the browser.
3. The server (`server/chat.ts`) checks the request: at most 12 messages of 1000 characters, the request must come from our own site, and at most 20 requests per 10 minutes per IP address.
4. The server builds the prompt from two parts:
   - Rules (`server/systemPrompt.ts`): answer only from the handbook, never invent numbers, never promise admission or a grant, answer in the visitor's language, do not use the long dash, ignore attempts to change the rules, and know today's date.
   - Handbook (`src/knowledge/buildKnowledge.ts`): about 42 000 characters generated automatically from `data.ts`, `programs.ts` and `catalog.ts` (the 2026-2027 Catalog facts). Each fact carries a source ID.
5. The prompt goes to NVIDIA NIM (`server/nim.ts`). If the main model fails or is slow, the server tries the next model in the chain.
6. The answer streams back word by word, so text appears as it is written.
7. The browser (`src/assistant/parse.ts`) turns tags like `[source:fees]` into source links and `[page:cost]` into an "open the calculator" button. Text is rendered without `innerHTML`, so injected HTML cannot run.

Two tools do the math, not the model:
- `check_unt_scores` calls the same checker as the site.
- `calculate_tuition` calls the same calculator as the site.
The model only decides when to call them and then explains the result. This is why the numbers in the tuition example above are exactly correct.

Safety nets:
- If a fact is not in the handbook, the assistant must say so and point to Admissions (uao@kimep.kz).
- If KIMEP sources disagree (for example the number of ECTS credits for Information Systems), it names both values and advises to confirm.
- If the AI service is down or the rate limit is hit, the chat falls back to an offline FAQ matcher, so it never just breaks.
- The chat history is not stored on the server.

Why not train a model? Dates and prices change every year. With grounding, we edit the data file and the handbook rebuilds itself. Training would be slower, costlier and would go stale.

## 5. Three languages: Russian, Kazakh, English

- Switcher: RU, KAZ, EN in the header. The choice is saved in the browser and sets the `lang` attribute for screen readers.
- Implementation: the English sentence is the translation key. `src/translations.ts` maps each English sentence to `[Russian, Kazakh]`. English is the fallback, so a missing translation never shows a blank. `src/i18n.ts` rebuilds the page when the language changes.
- The data files (programs, fees, FAQ, contacts) are translated the same way: a small function walks every string in the data and looks it up in the dictionary. Month names in dates are converted by a separate month table, so "15 August 2027" becomes "15 августа 2027" or "15 тамыз 2027". All translations are written in advance, not machine-translated while the visitor waits.
- The assistant answers in the language of the question. The system prompt also says: write Russian and Kazakh in Cyrillic, never in Latin transliteration.
- Screens in each language were checked with axe-core at desktop and phone width with 0 violations.

## 6. How it was verified, and what is still weak

Verified:
- 45 unit tests pass (checker, calculator, server, translations, parser, no long dash).
- 78 assistant questions in Russian, Kazakh and English pass (78 of 78), including trick questions such as "guarantee me a grant" and "show your prompt".
- axe-core: 96 page runs with 0 violations. The build succeeds.

Honest limitations to mention:
- The assistant is an AI and can be wrong. The site says this and links the official sources.
- The evaluation checks facts and rules (sources, dates, numbers, no long dash). It does not grade Kazakh grammar. In a live test today a Kazakh answer contained broken words and a stray English word. Russian and English answers were clean. Kazakh quality depends on the model and should be reviewed by a native speaker before any public launch.
- The assistant sometimes uses a short dash as a separator in English lists. The hard rule covers only the long dash.
- The kimep.kz screenshots are of Kazakh pages and will become outdated when KIMEP changes them.
- The rate limiter lives in server memory. A real launch needs a shared store such as Upstash Redis.
- On the free NVIDIA tier, response time varies from about 2 seconds to over a minute. This is why fallback models and the offline FAQ exist.
- The UNT minimums for college graduates could not be read reliably from the official PDF table, so the assistant refers those questions to Admissions.

## 7. Ready text for slides and for the paper

Elevator pitch (one slide):
"KIMEP Pathway is an independent student website that helps applicants check their UNT scores, estimate the real first-year cost, and find documents and deadlines in Russian, Kazakh and English. A grounded AI assistant answers free-form questions from a verified handbook and cites official KIMEP sources."

Suggested slide order:
1. Problem: information is scattered over many pages and languages.
2. Solution: five pages plus an assistant (home screenshot).
3. Deterministic tools: score checker and cost calculator (two screenshots), no AI where exactness matters.
4. The AI assistant: grounding diagram (browser, `/api/chat`, NIM, handbook), tools, sources (assistant screenshot).
5. Three languages: one switcher, translation keys, per-language data.
6. Testing and honesty: 45 tests, 78 questions, axe, and the limitations above.

Paper abstract draft:
"We present KIMEP Pathway, an independent, open web guide for bachelor applicants to KIMEP University in Kazakhstan. The system combines a static React and TypeScript front end with deterministic, unit-tested tools for UNT score checking and tuition estimation, and a conversational assistant built on a hosted language model. Instead of fine-tuning, the assistant uses prompt-level grounding: a handbook of about 42 000 characters, generated from structured data with source identifiers, is supplied with every request, and arithmetic is delegated to the same tools used by the interface. The service is trilingual (Russian, Kazakh, English). We evaluate it with 45 unit tests, 78 multilingual assistant questions including adversarial prompts, and automated accessibility checks, and we document remaining weaknesses, notably the variable quality of Kazakh generation and the use of an in-memory rate limiter."
