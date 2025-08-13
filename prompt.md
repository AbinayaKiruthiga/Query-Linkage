You are given a BigQuery stored procedure.

Your task:

1. Identify all base tables/views and CTEs used in the procedure.

2. For each CTE:
   - Extract all join relationships as described in the SQL.
   - Represent each join as an edge between two tables or CTEs, preserving join keys and join types.
   - Allow join edges to branch or connect non-linearly if a table joins to a previously joined table (not necessarily the last in sequence).

3. For each CTE, generate Mermaid flowchart syntax using this approach:

   - Base tables as circle nodes `((name))` under `%% --- Base Tables ---`.
   - CTEs as rectangles `[name]` under `%% --- CTEs ---`.
   - Final output table as a double rectangle `[[name]]` under `%% --- Final table build ---`.
   - For each join, draw a directed edge labeled with join type and join keys, e.g.:
     ```
     tableA -- "JOIN_TYPE\join keys" --> tableB
     ```
   - Connect all base tables that participate in the CTE to the CTE node with edges (use `-->`).
   - Use Mermaid comments to separate base tables, CTEs, join edges, and final output table.

4. Ignore SELECT columns, WHERE clauses, filters, and aggregations.

5. Use these Mermaid styles:

   - Tables: fill:#d4f0ff,stroke:#006699,stroke-width:2px
   - CTEs: fill:#ffe9cc,stroke:#cc6600,stroke-width:2px
   - Final output table: fill:#d1ffd4,stroke:#006600,stroke-width:3px

Example for join branching:

```mermaid
flowchart LR

%% --- Base Tables ---
table1((table1)):::table
table2((table2)):::table
table3((table3)):::table
table4((table4)):::table
table5((table5)):::table

%% --- CTEs ---
cte1[cte1]:::cte

%% --- Join Relationships ---
table1 -- "JOIN\nt1.id = t2.t1_id" --> table2
table1 -- "JOIN\nt1.id = t3.t1_id" --> table3
table1 -- "JOIN\nt1.id = t4.t1_id" --> table4
table3 -- "JOIN\nt5.t3_id = t3.id" --> table5

%% --- Connect to CTE ---
table2 --> cte1
table3 --> cte1
table4 --> cte1
table5 --> cte1

%% --- Final Table ---
cte1 --> final_table[[final_table]]:::output

classDef table fill:#d4f0ff,stroke:#006699,stroke-width:2px
classDef cte fill:#ffe9cc,stroke:#cc6600,stroke-width:2px
classDef output fill:#d1ffd4,stroke:#006600,stroke-width:3px

the query is :