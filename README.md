# Dual AI Chat Client

[![Java 8+](https://img.shields.io/badge/Java-8+-007396.svg)](https://www.oracle.com/java/)
[![Swing](https://img.shields.io/badge/GUI-Swing-blue.svg)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![SQLite](https://img.shields.io/badge/DB-SQLite-003B57.svg)](https://www.sqlite.org/)
[![No dependencies](https://img.shields.io/badge/dependencies-JDBC%20driver%20only-brightgreen.svg)](#getting-started)

A desktop Java application that sends one question to **ChatGPT and Perplexity at the same time**
and shows both answers side by side, so you can compare how two different models handle the same
prompt.

**Course:** CS-GY 9053 Introduction to Java (Spring 2025), NYU Tandon
**Team:** Byeong Heon Ahn · David Hong
**Original project name:** Combined AI Assistant

---

## Overview

Asking the same question to two AI services normally means two browser tabs and a lot of scrolling.
This client collapses that into one window: type once, both APIs are called concurrently, and the
answers land in a split pane where they can be read against each other. Every exchange is written to
a local SQLite database, so past comparisons can be browsed, reloaded into the session, or exported
as JSON.

```
┌───────────────────────────────────────────────────────────────┐
│ File   API Settings                                           │
├───────────────────────────────┬───────────────────────────────┤
│ ChatGPT Responses             │ Perplexity Responses          │
│                               │                               │
│  Query: What is a monad?      │  Query: What is a monad?      │
│  A monad is a design pattern  │  In functional programming,   │
│  used in functional ...       │  a monad is a structure ...   │
│                               │                               │
│                        [Clear]│                        [Clear]│
├───────────────────────────────┴───────────────────────────────┤
│ Input Query                                                   │
│ ┌───────────────────────────────────────────────────────────┐ │
│ │ What is a monad?                                          │ │
│ └───────────────────────────────────────────────────────────┘ │
│                          [▓▓▓▓▓]   [ Submit to Both AIs ]     │
└───────────────────────────────────────────────────────────────┘
```

---

## Course Requirements

The assignment required at least **three advanced Java concepts**. This project uses four.

| Concept | Where it shows up |
| --- | --- |
| **GUI** | Swing throughout — `JSplitPane` for the dual display, `JTextPane` with a styled document for wrapped response text, `JTable` with custom cell renderer/editor for the history browser, modal dialog hierarchy |
| **Multithreading** | `CompletableFuture` on a dedicated `ExecutorService` per API handler, joined with `allOf`; all UI mutation marshalled back to the EDT via `SwingUtilities.invokeLater` |
| **Networking** | Raw `HttpURLConnection` against two REST APIs, with connect/read timeouts, error-stream handling, and retry with exponential backoff |
| **Database** | SQLite over JDBC with prepared statements, plus a graceful in-memory fallback when the connection fails |

---

## Features

- **Side-by-side comparison** — ChatGPT on the left, Perplexity on the right, same query
- **Concurrent requests** — both APIs are called in parallel, so total latency is the slower of the two rather than the sum
- **Live loading state** — a placeholder is inserted while waiting and then replaced in-place by the response
- **Conversation history** — every exchange persisted to SQLite, browsable in a table with a detail view
- **Reload past conversations** — pull any stored exchange back into the main panels
- **JSON export** — dump up to 100 conversations to a file
- **Response cleanup** — LaTeX, markdown, and stray Unicode escapes stripped so both services render as comparable plain text
- **In-memory API keys** — entered through a masked dialog at runtime and never written to disk

---

## Architecture

```mermaid
graph TD
    Input["Input_panel<br/>(query + submit)"]
    GPTH["ChatGPT_api_handler"]
    PPXH["Perplexity_api_handler"]
    GPTP["ChatGPT_panel"]
    PPXP["Perplexity_panel"]
    DB["Database_handler<br/>(SQLite / JDBC)"]

    Input -->|"CompletableFuture"| GPTH
    Input -->|"CompletableFuture"| PPXH
    GPTH -->|"api.openai.com"| GPTH
    PPXH -->|"api.perplexity.ai"| PPXH
    GPTH -->|"allOf → invokeLater"| GPTP
    PPXH -->|"allOf → invokeLater"| PPXP
    Input --> DB
    DB -->|"history / reload"| GPTP
    DB -->|"history / reload"| PPXP
```

`App_runner` wires everything together, owns the frame and menu bar, and registers a shutdown hook
that drains both executors and closes the database connection before exit.

```
src/
├── app_runner/
│   └── App_runner.java             # Entry point, frame, menus, history & settings dialogs
├── api_calls/
│   ├── ChatGPT_api_handler.java    # OpenAI chat completions (gpt-4.1-nano)
│   └── Perplexity_api_handler.java # Perplexity chat completions (sonar)
├── panels/
│   ├── Input_panel.java            # Query input, dispatch, loading state
│   ├── ChatGPT_panel.java          # Left response pane
│   ├── Perplexity_panel.java       # Right response pane
│   └── Background_panel.java       # Shared cached thread pool + graceful shutdown
└── database/
    └── Database_handler.java       # SQLite persistence, history queries, JSON export
docs/
└── Final_Project_Proposal.pdf
```

---

## Implementation Notes

**Concurrency.** Each API handler owns a fixed pool of two threads and exposes
`makeAsyncApiCall` returning a `CompletableFuture<String>`. `Input_panel` fires both, waits on
`CompletableFuture.allOf(...)`, then hops to the event dispatch thread to update the panels and
persist the result. The Swing UI never blocks on a network call.

**Networking without a client library.** Requests go out through `HttpURLConnection` with a 10s
connect timeout and 30s read timeout. Failures are retried up to three times with exponential
backoff (1s, 2s, 4s). When the API returns an error status the error stream is read and surfaced to
the user instead of throwing an opaque exception.

**JSON parsing without a dependency.** Rather than pulling in Gson, responses are parsed by walking
the raw string to `choices[0].message.content` and scanning for the closing quote while skipping
escaped characters. This keeps the project to a single external artifact (the JDBC driver) at the
cost of some robustness — see limitations below.

**Making two models comparable.** The services format output differently, so both handlers send a
system prompt asking for plain conversational text, and the responses are then run through a regex
pass that strips LaTeX (`$...$`, `$$...$$`), markdown headers/bold/italic/code fences, leftover
Unicode escapes, and collapses runs of blank lines.

**Persistence with a fallback.** `Database_handler` opens `conversations.db` on startup and creates
the schema if needed. If the connection fails the handler flips to a non-persistent in-memory mode
rather than crashing, so the app stays usable without a working database.

**API key handling.** Keys are typed into `JPasswordField`s and pushed straight into the live
handler instances. They are never persisted to the database or to disk, which means they have to be
re-entered on each launch — a deliberate trade of convenience for not leaving credentials on disk.

---

## Getting Started

### Prerequisites

- Java 8 or higher (`java -version`)
- API keys for [OpenAI](https://platform.openai.com/) and [Perplexity](https://www.perplexity.ai/)

### 1. Download the JDBC driver

The SQLite driver is not committed to this repository. Fetch it into `lib/`:

```bash
curl -L -o lib/sqlite-jdbc-3.36.0.3.jar \
  https://repo1.maven.org/maven2/org/xerial/sqlite-jdbc/3.36.0.3/sqlite-jdbc-3.36.0.3.jar
```

### 2. Build and run

From the command line:

```bash
mkdir -p bin
javac -d bin -cp lib/sqlite-jdbc-3.36.0.3.jar $(find src -name "*.java")
java -cp bin:lib/sqlite-jdbc-3.36.0.3.jar app_runner.App_runner
```

Or in Eclipse: **File → Import → General → Existing Projects into Workspace**, select this
directory, and run `App_runner.java` as a Java Application. The bundled `.classpath` already points
at `lib/sqlite-jdbc-3.36.0.3.jar`.

### 3. Configure keys

Click **API Settings** in the menu bar and paste both keys. The app will refuse to submit until both
are set.

---

## Usage

| Action | How |
| --- | --- |
| Ask both models | Type in the input box and click **Submit to Both AIs** (or press Enter) |
| Clear one side | **Clear** button beneath that panel |
| Clear both | **File → Clear All** |
| Browse history | **File → View History**, then **View** on any row |
| Reload a conversation | Open its details, then **Load to Current Session** |
| Export | **File → Export Conversation**, choose a `.json` destination |

---

## Known Limitations

- **Single-turn only.** Each query is sent independently; no prior context is included in the
  request, so follow-up questions are not understood as follow-ups.
- **Hand-rolled JSON parsing** is adequate for the two response shapes it targets but would break on
  any structural change. A real parser is the right call outside of a "minimize dependencies"
  constraint.
- **Regex response cleaning is lossy.** Stripping markdown and LaTeX also removes legitimate code
  blocks and formulas from answers that genuinely need them.
- **Keys must be re-entered per launch.** An OS keychain integration would keep the security
  property without the friction. The schema still carries an unused `api_keys` table left over from
  the earlier design that persisted them.
- **The settings dialog walks the component tree** to locate the live API handlers instead of
  holding direct references — it works, but the handlers should simply be passed in.

---

## License

Created for educational purposes as a final project for CS-GY 9053.
