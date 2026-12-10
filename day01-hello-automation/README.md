# Day 01 - Hello Automation (n8n)

A beginner n8n workflow: a manual trigger, input data, input validation with an
IF node, and a time-aware greeting built with a JavaScript Code node. Invalid
input is routed to a clean error message instead of producing a broken result.

## What it demonstrates
- Triggers, nodes, items (JSON) and expressions
- Conditional branching and graceful handling of invalid input
- A small JavaScript Code node with an India-timezone greeting
- Testing, including edge cases, and fixing a bug found during testing
- Inspecting execution history

## Screenshots
**Workflow canvas after a successful run**

![Canvas](screenshots/01-canvas.png)

**Success output (greeting)**

![Success output](screenshots/02-success-output.png)

**Error path (empty name)**

![Error path](screenshots/03-error-path.png)

## Architecture
See [architecture.md](architecture.md) for the diagram and data flow.

## How to run it
1. Install Node.js 22 or 24 LTS (n8n supports 20.19 to 24.x). Check with `node -v`.
2. If you use npm 12 or newer, allow the SQLite package to run its install script
   (see Troubleshooting), then start n8n:
   ```
   npx n8n
   ```
3. Open http://localhost:5678 and create the local owner account.
4. Import the workflow: open a new workflow, then use the workflow menu (three dots)
   and choose **Import from file**, and select `hello-automation.json`.
5. Click **Execute workflow**.

## Testing performed
| Test | Input | Result |
|---|---|---|
| Basic | name: Yaseer | Greeting built, true path |
| Real-world | name: Ravi Kumar, city: Mumbai | Greeting reflects new input |
| Invalid input | empty name | Error Message path, clean error |
| Failure | deliberately returned a number from the Code node | Red node, "Code doesn't return items properly" |
| Edge: symbols | O'Brien | Handled correctly |
| Edge: long name | 109 characters | Handled correctly, nothing cut off |
| Edge: spaces only | three spaces | **Bug found:** passed the "is not empty" check |

### Bug found and fixed
A spaces-only name counted as "not empty" and produced a broken greeting. The IF
condition now trims the value first: `{{ ($json.name || '').trim() }}`. Re-testing
sent the spaces-only name down the error path.

## Troubleshooting
**`SQLite package has not been found installed` when starting n8n with npx**
npm 12 blocks dependency install scripts by default, and the `sqlite3` package
needs one to set up its native binary. Fix:
```
npm config set allow-scripts=sqlite3 --location=user
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\npm-cache\_npx"
npx n8n
```
The npm package for n8n is deprecated from n8n 3.0, so later projects use Docker.

## Real-world use
The same pattern (validate input, then branch) is used in lead capture, ticket
intake and order checks.

## Tech
n8n Community Edition (local), JavaScript, Node.js

## Demo video
[Watch the 1-minute demo on YouTube](https://youtu.be/rgDT55jB_c4)
