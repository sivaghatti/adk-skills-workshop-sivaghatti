# ADK Skills Workshop

Executed notebooks (run on Google Cloud, outputs included) building up a multi-agent system with the Google Agent Development Kit (ADK), from a single weather agent to a deployed, multi-agent public safety assistant.

## Notebooks

| Notebook | Description |
|---|---|
| `challenge1-run.ipynb` | **Weather agent.** A single ADK agent answers US weather questions using the National Weather Service API (forecast) and Google Maps Geocoding API (place-name lookup), on Gemini via Application Default Credentials on Vertex AI — no API key needed for the model. Ends with a chatbot-style demo across several US cities and an interactive chat loop. |
| `challenge2-run.ipynb` | **Weather agent with logging & input-validation callbacks.** Builds on Challenge 1 and adds `before_model_callback`/`after_model_callback` hooks that log every prompt/response and block requests referencing non-US locations or containing prompt-injection patterns before they reach the model. |
| `challenge3-run.ipynb` | **Multi-agent system: weather + search.** Introduces a `search_agent` using ADK's built-in `google_search` tool, and a `root_agent` that routes each request to either the weather specialist or the search specialist. Demonstrates both ADK delegation mechanisms: `sub_agents` (LLM-driven transfer) for the weather agent, and `AgentTool` (function-call style) for the search agent — the latter needed because Vertex AI's `google_search` tool can't share a request with other tools, which rules out mixing it into a `sub_agents` transfer hierarchy. Includes an event-trace test harness and an interactive chatbot. |
| `challenge4-run.ipynb` | **Answer-team pipeline: search → critique → refine.** Replaces the weather domain with a research pipeline: `search_agent` drafts an answer via Google Search, a `critique_agent` reviews it, and a `refine_agent` rewrites it into a polished final answer — chained with ADK's `SequentialAgent` (a fixed, one-pass workflow, not LLM-driven delegation). A `greeter_agent` root handles small talk directly and routes real questions into the pipeline. |
| `challenge5-run.ipynb` | **Deploying to Vertex AI Agent Engine.** Takes the Challenge 4 agent system and deploys it as a managed, hosted service via `vertexai.agent_engines`, wrapping the root agent in `AdkApp`. Covers the practical deployment gotchas: pinning `google-adk`/`google-cloud-aiplatform` to the exact locally-installed versions (mismatched versions between notebook and deployed container cause runtime errors), and passing app-specific secrets through `env_vars` (the deployed container does not inherit the notebook kernel's environment variables). All testing runs against the deployed agent rather than a local copy. |
| `casestudy-run.ipynb` | **Capstone: Public Safety Assistant.** A `root_agent` coordinates three specialist teams — weather forecasts (NWS + Geocoding), news/disaster alerts (Google Search), and safe evacuation routes (Google Maps Directions API) — each wrapped in its own search/critique/refine `SequentialAgent` team for accuracy and clarity. Adds full audit logging across every agent in the tree, deterministic prompt-injection blocking, a **Model Armor** integration (Google Cloud's managed prompt/response safety screening) as both an input and output shield, and mission-scope refusal for off-topic requests. Deployed to Vertex AI Agent Engine with the same version-pinning and `env_vars` handling as Challenge 5. |

## Progression

```
Challenge 1  →  Challenge 2  →  Challenge 3        →  Challenge 4          →  Challenge 5        →  Case Study
(weather        (+ callbacks)   (+ multi-agent,        (+ SequentialAgent      (+ deploy to          (full system:
 agent)                           search agent)          critique/refine        Agent Engine)         3 domains,
                                                          pipeline)                                    Model Armor,
                                                                                                         deployed)
```

## Common requirements

- Google Cloud project with Vertex AI enabled; authentication via Application Default Credentials (no API key for Gemini).
- A Google Maps Platform API key (Geocoding API, and Directions API from Challenge 4 onward) — loaded from Colab Secrets or a masked prompt, never hardcoded.
- Challenge 5 and the Case Study additionally need a GCS staging bucket (created automatically if missing) and Vertex AI Agent Engine access.
- The Case Study's Model Armor integration needs a pre-created Model Armor template.
