# Spring Petclinic → Rust — IlmarAI Benchmark

> **What:** The canonical [Spring Petclinic](https://github.com/spring-projects/spring-petclinic) sample (30 Java source files) converted to idiomatic Rust by IlmarAI.
> **Why:** Public, reproducible evidence that automated Java-to-Rust migration can compile and pass type-check on a real framework codebase.
> **Status:** Benchmark complete — Rust output compiles (`cargo check` 26/26 ✅). Tests not yet generated — see caveats.

---

## Headline Numbers

| Metric | Value |
|--------|-------|
| Java files (src/main/java, non-test) | 30 |
| Rust files generated | 33 |
| Total Java LOC | ~1,840 |
| Total Rust LOC | 1,217 |
| First-try success | 26 / 26 (100%) |
| `cargo check` passed | 26 / 26 ✅ |
| `cargo test` passed | 0 / 26 ⚠️ (tests not converted) |
| TODO stubs | 0 |
| Empty functions | 0 |
| Avg semantic density | 0.99 |
| Total pipeline time | ~5 min 39 sec |
| Avg per-file time | 10.3 sec |
| Cost | **$0.018** (90,861 tokens) |

## Category Breakdown

| Category | Files | `cargo check` | Avg density |
|----------|-------|---------------|-------------|
| Plain Java | 9 | 9/9 | 0.99 |
| Entity | 6 | 6/6 | 0.99 |
| Controller | 6 | 6/6 | 0.98 |
| Repository | 2 | 2/2 | 1.00 |
| Service | 1 | 1/1 | 1.00 |
| Configuration | 2 | 2/2 | 1.00 |

## Honest Caveats

1. **Petclinic is well-structured** — not representative of messy enterprise codebases.
2. **`cargo test = 0/26`** — Java tests were not converted; no new Rust tests were generated.
3. **Local 14B model** — cloud models (Claude, GPT-4) would perform differently.
4. **100% first-try is exceptional** — more complex repos show 60–70% first-try; self-healing catches the rest.

## How It Works (High-Level)

1. **AST analysis** — Java source parsed with `javalang`; symbols, types, and dependencies extracted.
2. **Dependency graph** — topological sort determines conversion order.
3. **LLM conversion** — each file converted with repository context (relevant signatures, not full codebase stuffed into prompt).
4. **Compiler sandbox** — `cargo check` runs in isolated environment; errors fed back through bounded repair loop (max 3 rounds).
5. **Delivery** — Rust project with `Cargo.toml`, shared traits, and error types.

## Repo Layout

```
original/          # Original Spring Petclinic Java sources
converted/         # IlmarAI-generated Rust output (coming soon — regeneration in progress)
benchmark.json     # Structured results
benchmark.log      # Full pipeline log
```

## Want to Try It?

IlmarAI is a headless AI modernization platform for legacy Java → Go / Rust / Java 21.

- **Free assessment** for public repos: [ilmarai.com](https://ilmarai.com)
- **BYOK** — bring your own OpenRouter / Anthropic / OpenAI / Groq key
- **Compiler-verified** output with human-approved pull requests

## License

Original Spring Petclinic is Apache-2.0. Benchmark data and methodology are provided for transparency and reproducibility.
