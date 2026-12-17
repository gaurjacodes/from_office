Here's a self-contained handoff document you can paste into another AI chat. It captures the project state, what's built, what's pending, and the decisions made.

---

# Handoff: SQL Assistant with LangChain Skills Pattern

## Project Goal
Build a SQL assistant that answers natural-language questions over a PostgreSQL food-delivery database, using LangChain's **Skills pattern** (progressive disclosure of schema) with `create_agent`, middleware, and a checkpointer. Each day = one small git block with flow diagrams.

## Environment (already set up)
- macOS, Homebrew, `uv`, Python 3.12, project venv
- PostgreSQL 17 via Homebrew, database `sql_practice`
- DBeaver Community installed, connected to `sql_practice`
- LangChain v1 (`create_agent`), LangGraph, `langgraph-checkpoint-postgres`, `psycopg[binary]`, `python-dotenv`
- Model used: GPT-5 (`gpt-5-2025-08-07`) via OpenAI provider

## Database Schema (real, in `sql_practice`)
- `customers`: customer_id (PK), city, signup_date
- `restaurants`: restaurant_id (PK), cuisine, city, rating
- `menu_items`: item_id (PK), restaurant_id (FK), price
- `orders`: order_id (PK), customer_id (FK), restaurant_id (FK), order_time (timestamp), delivery_time (timestamp), status (e.g. 'Delivered', 'Late', 'Cancelled')
- `order_items`: order_id (FK), item_id (FK), quantity, price

DB connection URI:
```python
import getpass
DB_URI = f"postgresql://{getpass.getuser()}@127.0.0.1:5432/sql_practice?sslmode=disable"
```

## What Is Built

### 1. `SKILLS` list (2 skills)
- `order_analytics`: schema + business logic for customers, orders, order_items (revenue = SUM(quantity*price), late = status 'Late', exclude Cancelled)
- `restaurant_menu`: schema + business logic for restaurants, menu_items (avg price per cuisine, high-rated >= 4.0)

Each skill is a dict: `name`, `description` (shown in system prompt), `content` (full schema + example SQL, loaded on demand).

### 2. `load_skill` tool — returns `Command`
```python
@tool
def load_skill(skill_name: str, runtime: ToolRuntime[None, CustomState]) -> Command:
    skill = next((s for s in SKILLS if s["name"] == skill_name), None)
    if not skill:
        return Command(update={"messages": [ToolMessage(
            content=f"Skill '{skill_name}' not found. Available: {[s['name'] for s in SKILLS]}",
            tool_call_id=runtime.tool_call_id)]})
    loaded = runtime.state.get("skills_loaded", [])
    if skill_name not in loaded:
        loaded = loaded + [skill_name]
    return Command(update={
        "skills_loaded": loaded,
        "messages": [ToolMessage(
            content=f"Loaded skill: {skill_name}\n\n{skill['content']}",
            tool_call_id=runtime.tool_call_id)]})
```

### 3. `CustomState`
```python
class CustomState(AgentState):
    skills_loaded: NotRequired[list[str]]
```

### 4. `SkillMiddleware` (wrap-style, unchanged since before `skills_loaded`)
- `tools = [load_skill]` (class attribute — auto-registered by `create_agent`)
- `wrap_model_call` appends `## Available Skills` list to `request.system_message.content` via `request.override(system_message=...)`, then calls `handler(modified_request)`
- Does **not** touch `skills_loaded` — that's entirely `load_skill` (write) + `run_sql_query` (read)
- Does **not** declare `state_schema` (not needed unless middleware reads custom state)

### 5. `run_sql_query` tool (Option A: validation embedded)
```python
@tool
def run_sql_query(query: str, runtime: ToolRuntime[None, CustomState]) -> str:
    loaded = runtime.state.get("skills_loaded", [])
    if not loaded:
        return "Error: No skill loaded yet. Call load_skill first..."
    ok, result = validate_sql(query)
    if not ok:
        return result
    try:
        with psycopg.connect(DB_URI) as conn:
            with conn.cursor() as cur:
                cur.execute(result)
                rows = cur.fetchall()
                cols = [desc[0] for desc in cur.description]
                return str([dict(zip(cols, r)) for r in rows])
    except Exception as e:
        return f"SQL execution error: {type(e).__name__}: {e}"
```

`validate_sql` (regex):
- Must start with SELECT
- Blocks `INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE`
- Blocks multiple statements (more than one `;`)
- Auto-appends `LIMIT 5` if no `LIMIT` present

### 6. Agent assembly
```python
agent = create_agent(
    model=...,
    system_prompt="You are a SQL assistant for a food delivery database.",
    middleware=[SkillMiddleware()],
    tools=[run_sql_query],
    state_schema=CustomState,
    checkpointer=InMemorySaver(),
    response_format=OutputFormat,   # Pydantic: {answer: str, sql_query: str}
)
```
`load_skill` is **not** in `tools=[...]` — it comes from `SkillMiddleware.tools`.

### 7. `OutputFormat`
```python
class OutputFormat(BaseModel):
    answer: str
    sql_query: str
```
Structured output works — e.g. returned `{"answer":"There are 1,500 customers in total.","sql_query":"SELECT COUNT(*) AS total_customers FROM public.customers;"}`.

### 8. Checkpointer warning (unresolved)
On deserialization: `Deserializing unregistered type __main__.OutputFormat from checkpoint`. Fix identified but **not yet applied**:
```python
from langgraph.checkpoint.serde.jsonplus import JsonPlusSerializer
serde = JsonPlusSerializer(allowed_msgpack_modules=[("__main__", "OutputFormat")])
checkpointer = InMemorySaver(serde=serde)
```
(Alternative: move `OutputFormat` to a separate `schemas.py` module and register `("schemas", "OutputFormat")`.)

## Validation Done
8 natural-language questions (easy → hard) were run; all generated SQL was semantically correct:
1. Count customers; 2. Restaurants per city; 3. Highest-rated restaurant (used `WHERE rating = (SELECT MAX(rating))` — handles ties); 4. Count late orders; 5. Top 5 customers by order count; 6. Avg menu price per cuisine; 7. Revenue per restaurant (excluded Cancelled); 8. Top 10 customers by spend (3-table join, excluded Cancelled).

## Known Behaviors / Gotchas
- `NotRequired` in `TypedDict` is **type-level only** — no runtime error if key missing; use `.get()` fallback.
- `ToolRuntime[None, CustomState]`: first param = context type (`None` = unused), second = state type.
- Tool returning `Command` **must** include a `ToolMessage` with matching `tool_call_id` (`runtime.tool_call_id`), else `ValueError`.
- Direct `state['key'] = value` does not persist (channel model); use `Command(update=...)` for tools, return dict for node-style hooks.
- `wrap_model_call` signature: `(request: ModelRequest, handler: Callable[[ModelRequest], ModelResponse]) -> ModelResponse`; `handler` is the actual model call.

## Evaluation KPIs (read for manager's meeting)
Manager is evaluating existing solutions on two axes:
- **Accuracy**: GPT-4.1 → GPT-5.5, measured as "response quality and reliability" improvement
- **Cost**: GPT-6 Luna → GPT-5.5 via intelligent model routing; cost components: input price/1M tokens, output price/1M tokens, input cost (10k tokens assumed), output cost (1K tokens assumed), total cost per query

KPI framework to reference:
- Execution Accuracy (EX), Exact Match (EM), Valid Efficiency Score (VES)
- Semantic/business correctness (LLM-as-judge, business correctness vs executability)
- Trajectory metrics (tool selection, did `load_skill` run before `run_sql_query`)
- Efficiency: token usage, inference time, Expected Cost per Valid Query (CVQ), column-level precision
- Robustness: parsability, failed prediction rate
- Caveat: Beaver benchmark — public benchmarks have optimistic bias; real enterprise DW accuracy much lower without correct tables/JOINs

Open questions to raise: How was accuracy measured (golden set vs LLM-judge)? Sample size? Are 10k/1K token assumptions realistic? Accuracy trade-off of routing? Is routing overhead counted?

## Planned Additions (not yet built)
Two new layers (yellow in the "what to add" diagram):
1. **LLM SQL checker** (before execution): semantic validation — correct aggregation, filters, business logic (e.g. missing `WHERE status != 'Cancelled'`), join keys. On fail → error to model → regenerate.
2. **Semantic alignment check** (after execution): does the result answer the original question? On mismatch → error to model → regenerate.
Plus: failure re-retrieval loop (on SQL error, re-load schema and regenerate).

## Next Steps (for tomorrow)
1. Apply the `OutputFormat` serializer fix (`allowed_msgpack_modules`) or move to `schemas.py`
2. Commit the **current architecture Mermaid flowchart** to git README (small daily block)
3. Build a **golden evaluation set** (20–50 question + reference SQL + expected result triples)
4. Write an **evaluation script** — Execution Accuracy + trajectory check (`load_skill` before `run_sql_query`)
5. Add the **LLM SQL checker** (semantic validation layer)
6. (Stretch) Semantic alignment validator

## Key Reference: Middleware Concepts
- Node-style (`before_model`, `after_model`): fixed points, return dict to update state, `can_jump_to=["end"]` only if using `jump_to`
- Wrap-style (`wrap_model_call`, `wrap_tool_call`): wrap `handler`; can retry / switch model / short-circuit; state updates need `Command` or `ExtendedModelResponse`
- Order matters: `middleware=[M1, M2]` → wrap-style nests M1 outside M2; node-style runs sequentially
- Prebuilt: `ToolRetryMiddleware`, `ModelRetryMiddleware`, `ModelFallbackMiddleware`, `SummarizationMiddleware`, `HumanInTheLoopMiddleware`, `PIIMiddleware`

---

That's the full state — paste it into the other chat and it should pick up cleanly. Want me to also include the two Mermaid diagrams (current + planned) in the handoff, or is the text enough?