# BeingDB

**Build chatbots that answer from your facts, running entirely in the browser. No enterprise AI, no API keys, no server.**

A small local model in the browser understands the question; BeingDB, compiled to WebAssembly, checks the query and answers it from your facts. Every answer comes from the data, not the model's memory. Nothing leaves the page, and there is no per-query cost: publish the facts and the chatbot as a static site, for example on GitHub Pages.

```
question -> local model (WebLLM) -> BeingDB query -> BeingDB (WASM) validates and runs it -> facts -> answer
```

Your facts live in Git, versioned and reviewable like code:

```prolog
created_by(tape_tape, kevin_atherton).
year_created(tape_tape, @1975).
```

```
find Work, Year
where
  created_by(Work, kevin_atherton)
  year_created(Work, Year)
```

**▶ [Make your own chatbot](https://github.com/beingdb/beingdb-chatbot#make-your-own-chatbot)**: add your facts to a new GitHub repository, and GitHub Pages publishes it. · **[Try the demo](https://beingdb.github.io/beingdb-rewind-interviews/)** (needs a WebGPU browser such as current Chrome or Edge) · **[Learn the query language](https://beingdb.github.io/beingdb-wasm/tutorial/)**

## Projects

**Start here**

- **[beingdb-chatbot](https://github.com/beingdb/beingdb-chatbot)** — make an in-browser chatbot over your own facts, published on GitHub Pages; includes a benchmark of how well local models write BeingDB queries

**Core**

- **[beingdb](https://github.com/beingdb/beingdb)** — core database and query engine, with a command line for working on facts
- **[beingdb-wasm](https://github.com/beingdb/beingdb-wasm)** — BeingDB running entirely in the browser, with a JavaScript API

**Research example: the REWIND artists' interviews**

A larger, real dataset: facts about British and international video artists, extracted from the [REWIND](https://rewind.ac.uk/) interview archive.

- **[beingdb-rewind-interviews](https://github.com/beingdb/beingdb-rewind-interviews)** — the facts and how they were extracted ([ask the chatbot](https://beingdb.github.io/beingdb-rewind-interviews/), or [query them yourself](https://beingdb.github.io/beingdb-rewind-interviews/explorer/))
