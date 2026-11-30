# BahnAccess v3 · Germany Accessible Transit RAG

BahnAccess is an NLP course prototype for asking questions about scheduled rail journeys and station accessibility. A passenger can type a question in everyday language or use the journey form. The answer brings together the relevant timetable and accessibility records, with clickable citations that show what each source supports.

## Scope and limitations

| Area | What this prototype covers |
|---|---|
| **Stations** | Five Bavarian main stations only: Würzburg Hbf, Nürnberg Hbf, München Hbf, Regensburg Hbf, and Augsburg Hbf. You can also ask about a station on its own or compare recorded features at covered stations. |
| **Journeys** | Direct trains only. The snapshot contains 16 directional station pairs across the full date window. Availability depends on the route, date, and time. Some covered pairs, such as Regensburg → Augsburg, have no direct service in the extract. Transfer and multi-leg planning are outside the project scope. |
| **Dates and live information** | A fixed timetable snapshot covers **24 November–5 December 2026**, inclusive, using local German time (Europe/Berlin). Live delays, cancellations, platform changes, lift outages, ticket prices, and ticket availability are outside the snapshot. |
| **Accessibility** | Recorded step-free access, wheelchair access, tactile guidance, and lift inventory. Exact-platform checks depend on both a platform assignment and a matching platform record. This snapshot has some track groups but leaves exact GTFS platform codes blank. Station records alone cannot verify an exact accessible path, boarding on a specific vehicle, or an assistance booking. |

The planner is for exploring the cited snapshot. For an actual journey, verify live travel details and boarding arrangements with [Deutsche Bahn](https://int.bahn.de/en/booking-information/accessible-travel).

## How the RAG pipeline works

Retrieval-augmented generation (RAG) means fetching relevant evidence before composing an answer. BahnAccess uses **deterministic templates** to write responses from the retrieved records. The runtime makes no LLM calls.

```mermaid
flowchart TD
    Q["Free-text question or journey form"] --> P["Resolve stations, intent, and journey details"]
    P -->|Journey| T["GTFS: filter the scheduled direct trips"]
    P -->|Station-only| N["OpenStation: retrieve records for the named stations"]
    T -->|If accessibility is requested| N
    T --> E["Check what the source records support"]
    N --> E
    E --> C["Compose the answer and attach citation IDs and excerpts"]
    C --> A["Answered, partial, or refused"]
```

1. **Interpret the request.** The text parser resolves common station aliases and typos and extracts the route, date, time, and requested features. The journey form supplies structured fields directly.
2. **Retrieve the evidence.** A journey query filters the bundled GTFS timetable by directed station pair, date, and time. Accessibility questions search small OpenStation NeTEx passages grouped by station or platform and feature. The BM25 baseline ranks by keyword overlap. The default hybrid mode combines BM25 with cosine similarity over 12-dimensional TF-IDF/SVD embeddings.
3. **Check the claim and cite its source.** A result must match the requested feature and evidence scope. The answer links scheduled times to the GTFS trip and accessibility claims to a station or platform record and field. Missing or unknown values do not establish availability. Useful context can yield a partial answer. When the requested information is unsupported, the app can refuse and explain the gap.

**Why citations matter.** On the 09:39 ICE 41 from Würzburg to Nürnberg, GTFS gives the scheduled trip but leaves the departure platform blank. OpenStation records step-free access at Würzburg Hbf at station level. The answer cites both records and leaves the specific platform’s accessibility unverified. The two citations let a reader check the train, the station fact, and the exact gap.

## Install and run locally

1. Install Node.js 22 or later using the [official installer](https://nodejs.org/en/download). Verify the installation with `node --version` and `npm --version`.
2. Extract the source ZIP and open the project folder. For example, on macOS:

   ```sh
   cd ~/Downloads
   unzip BahnAccess-main.zip
   cd BahnAccess-main
   ```

3. Run `npm run dev` and open http://127.0.0.1:4173. Leave the terminal running while using the planner. Press Ctrl+C to stop it.

The package includes processed data and embeddings. Node.js is the only runtime dependency. The planner runs locally without API keys or a model download. Use `npm run dev -- --port 4174` if port 4173 is occupied.

## Try the app

| Try this question | What to look for |
|---|---|
| Is the exact departure platform step-free on the 09:39 ICE 41 from Wurzbrg to Nurnbrg on 2026-11-24? | A timetable citation, a separate station-level citation and an explicit exact-platform evidence gap. |
| Show the next train from Augsbrug to Munchen on 24 November 2026 after 9 am. | A scheduled direct connection after the requested time. |
| Are there any elevatrs recorded at Augsbrg Hbf? | A station-only answer and a citation to the lift inventory. |
| Show direct trains from Regensburg to Augsburg on 2026-11-24. | A no-direct-departure result for the covered pair. |

The free-text parser supports common misspellings in station names and supported features. For routes, use “from X to Y”. For inventory questions, give one or more covered station names and the feature to check. ISO dates, day-first dates such as 01.12.2026 and 01/12/2026, day-before-month English dates, today and tomorrow are supported. An invalid explicit date triggers a clarification. Use HH:MM or am/pm and specify “depart after”, “arrive at” or “arrive by” to distinguish departure and arrival constraints. For undated questions outside the active coverage dates, the planner opens the snapshot’s first day and labels that date in the result.

## Run the evaluation

```sh
npm test
```

The engineering tests check 35 cases in each retrieval mode. They also exercise missing and explicitly unknown fields, route direction, citation values, both new stations and a pair with zero direct journeys in the extract. Free-text regressions cover date formats, arrival-time constraints, unsupported questions, and mixed requests about fares, live status and station equipment. The report includes refusal rate, false-refusal rate, matched labels, citation checks, warm local latency and model-call cost.

## Data and reproduction

- [GTFS.de Germany Full](https://www.gtfs.de/en/feeds/de_full/) is derived from DELFI e.V. The source feed also credits GTFS.de and OpenStreetMap contributors. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Snapshot dated 21 November 2026. The bundled timetable is a filtered, denormalized extract.
- [DB InfraGO OpenStation NeTEx](https://github.com/dbinfrago/openstation-docs), published 24 November 2026. [XML download](https://bahnhof.de/daten/netex). The bundled extract contains accessibility fields and record IDs. Equipment counts apply to the selected StopPlace.
- The core project contains processed records and retains the raw file hashes in `data/`. The source download URLs can rotate. Matching source hashes are required to reproduce the pinned data. Fresh releases may require updating GTFS parent stop IDs and expected trip IDs.

## Course references

- [NLP Assignment Catalog](https://i-yam.github.io/nlp_milestones/)
- [Advanced RAG](https://huggingface.co/learn/cookbook/advanced_rag)
- [RAG from Scratch](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x)
- [BM25S](https://github.com/xhluca/bm25s)
- [RAG with source highlighting](https://huggingface.co/learn/cookbook/structured_generation)
- [RAG Evaluation](https://huggingface.co/learn/cookbook/rag_evaluation)
