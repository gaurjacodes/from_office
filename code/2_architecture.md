```mermaid
flowchart TD
    U[User Question] --> A[Agent]
    A --> MW[SkillMiddleware.wrap_model_call]
    MW --> M[Model Call]

    M -->|tool call| LS[load_skill]
    LS -->|Command update| ST[(skills_loaded)]
    LS -->|ToolMessage| M

    M -->|tool call| RSQ[run_sql_query]
    RSQ --> G{skills_loaded?}
    G -->|No| E1[Error to model]
    E1 --> M
    G -->|Yes| V1[Regex validator: SELECT-only, DML/DDL block, single stmt, auto LIMIT]
    V1 -->|Fail| E2[Error to model]
    E2 --> M
    V1 -->|Pass| V2["NEW: LLM SQL checker (semantic validation: correct aggregation, filters, business logic)"]
    V2 -->|Fail| E3[Error to model]
    E3 --> M
    V2 -->|Pass| DB[(PostgreSQL: sql_practice)]
    DB -->|rows| SA["NEW: Semantic alignment check (does result answer the question?)"]
    SA -->|Mismatch| E4[Error to model, regenerate]
    E4 --> M
    SA -->|Match| M

    M -->|final| OF[OutputFormat]
    OF --> U

    style V2 fill:#fff3cd,stroke:#d4a017
    style SA fill:#fff3cd,stroke:#d4a017
    style E4 fill:#f8d7da,stroke:#c0392b
```