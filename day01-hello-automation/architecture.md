# Architecture: Day 01 - Hello Automation

## Purpose
A beginner n8n workflow that takes a name, validates it, and either builds a
time-aware greeting or returns a clear error message.

## Workflow diagram

```mermaid
flowchart LR
    A[Manual Trigger<br/>click Execute] --> B[Edit Fields<br/>Set Input: name, city]
    B --> C{IF: Name provided?<br/>trimmed name is not empty}
    C -- true --> D[Code: Build Greeting<br/>JavaScript]
    C -- false --> E[Edit Fields: Error Message]
    D --> F((Output JSON))
    E --> F
```

## Data flow
1. **Manual Trigger** starts the run and emits one empty item.
2. **Set Input** adds two fields to that item: `name` and `city`.
3. **Name provided?** (IF node) trims spaces off `name` and checks that the result
   is not empty, using the expression `{{ ($json.name || '').trim() }}`.
4. **True path:** **Build Greeting** (Code node) works out the current hour in
   India (Asia/Kolkata), picks morning, afternoon or evening, and outputs
   `name`, `city`, `hour` and `greeting`.
5. **False path:** **Error Message** outputs `error: "No name provided. Please enter a name."`

## Input and output
| Case | Input | Output |
|---|---|---|
| Valid name | `{ "name": "Yaseer", "city": "Vijayawada" }` | `{ name, city, hour, greeting }` |
| Empty or spaces-only name | `{ "name": "   ", "city": "Mumbai" }` | `{ error }` |

## Components
| Component | Type | Role |
|---|---|---|
| Manual Trigger | Trigger | Starts the workflow on demand |
| Set Input | Edit Fields (Set) | Supplies test input data |
| Name provided? | IF | Validates input and routes items |
| Build Greeting | Code (JavaScript) | Builds the personalised message |
| Error Message | Edit Fields (Set) | Returns a clean error for bad input |

## Error handling
- Invalid input is caught by the IF node and routed to a deliberate error response,
  so the workflow never produces a broken greeting.
- Execution history in n8n records every run for inspection.
- A bug found in testing: a spaces-only name passed the original "is not empty"
  check. It was fixed by trimming the value before the check.

## Technologies
n8n Community Edition (local), JavaScript, Node.js