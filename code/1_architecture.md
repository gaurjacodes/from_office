```mermaid
flowchart TD
    U[User Question] --> A[Agent]

    A --> MW[SkillMiddleware.wrap_model_call]
    MW -->|"Appends skill list to system prompt"| M[Model Call]

    M -->|tool call| LS[load_skill]
    LS -->|Command update| ST[(CustomState: skills_loaded)]
    LS -->|ToolMessage: schema content| M

    M -->|tool call| RSQ[run_sql_query]
    RSQ --> G{skills_loaded not empty?}
    G -->|No| E1[Return error to model]
    E1 --> M
    G -->|Yes| V{validate_sql: SELECT only, no DML, single stmt, auto LIMIT}
    V -->|Fail| E2[Return error to model]
    E2 --> M
    V -->|Pass| DB[(PostgreSQL: sql_practice)]
    DB -->|rows| M

    M -->|final| OF[OutputFormat: answer + sql_query]
    OF --> U

    ST -.->|persisted via| CP[InMemorySaver / PostgresSaver]
```