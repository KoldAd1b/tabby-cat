# Tabby Cat — Feature Reference

A VS Code extension that provides AI-powered inline code completions with replacement support, cross-file context awareness, and intelligent deduplication.

---

## Features

### 1. Inline Completion Provider

Registers as a VS Code `InlineCompletionItemProvider` that intercepts cursor positions and provides AI-generated code suggestions as ghost text. Handles the full lifecycle: triggering, displaying, accepting (Tab), and rejecting (Escape) completions.

### 2. Streaming API Client

Connects to LLM providers via OpenAI-compatible chat completion endpoints using SSE streaming. Yields tokens incrementally via `AsyncGenerator` and supports request cancellation through `AbortController`.

### 3. Multi-Provider Support

Supports three AI providers — OpenRouter, Groq, and Fireworks — with automatic provider selection based on which API key is configured. Switching providers requires only changing a single VS Code setting.

### 4. Tree-Sitter AST Parsing

Initializes `web-tree-sitter` with WASM grammars for 9 languages (TypeScript, TSX, JavaScript, Python, Rust, Go, Java, C, C++). Provides synchronous parsing, lazy language loading, grammar caching, and a `withParsedTree` helper that auto-cleans tree memory.

### 5. AST-Based Code Analysis

Uses tree-sitter parse trees to find statement boundaries at the cursor, extract declared names from top-level declarations, and extract compact type signatures — stripping function/method bodies to produce headers-only representations for classes, interfaces, functions, enums, and variables.

### 6. Context Gathering Pipeline

Orchestrates multiple stages (prefix, suffix, replacement region, cross-file symbols) into a single `CompletionContext` object. Combines local code context, edit history, and cross-file symbols before handing off to the prompt builder.

### 7. Smart Prefix Construction

For files under 150 lines, sends the verbatim prefix. For larger files, uses LSP document symbols to locate the enclosing function/class, then builds a scoped prefix containing only relevant imports, same-file dependencies, class headers, and function body — splitting large functions into setup + recent context windows with truncation markers.

### 8. Multi-Language Import Analysis

Detects and parses import statements across 7 language families (JS/TS, Python, Rust, Go, Java, C/C++). Handles multi-line imports, aliases (`as`), namespace imports, `require()`, destructured require, and Go path-based package names. Filters the prefix to include only imports actually used by identifiers in scope.

### 9. Replacement Region Computation

Determines the text region from cursor to statement end that the model is allowed to replace. Uses heuristics (unclosed brackets, continuation operators, short non-terminated lines) to decide whether to extend beyond the current line, then uses tree-sitter to find the exact AST statement boundary.

### 10. Suffix Context

Captures a small window (up to 3 lines) of structural-only content (brackets, punctuation, closing delimiters) immediately after the replacement region, giving the model closing context without leaking implementation details.

### 11. Cross-File Symbol Resolution

Indexes symbols from all open/saved workspace documents via LSP, extracts identifier references from the prefix, resolves import aliases back to original names, and provides matching cross-file symbol signatures to the prompt. Filters out same-file declarations and method/constructor symbols.

### 12. Workspace Symbol Indexing

Maintains a bounded, version-aware cache of document symbols across the workspace. Auto-indexes on file open and save events, extracting classes, interfaces, enums, functions, methods, properties, constants, type parameters, and structs.

### 13. Signature Extraction

Extracts compact type signatures from full symbol source code using AST analysis. Strips function/method bodies to keep only headers; for classes/interfaces, preserves the declaration header and member signatures without implementation. Results are cached per symbol location.

### 14. Reference Extraction

Parses prefix code to identify externally-referenced symbols near the cursor. Strips imports, extracts identifiers from the last 15 lines, resolves import aliases to original names, and subtracts locally declared names to produce a clean set of cross-file reference candidates.

### 15. Structured Prompt Construction

Builds a system + user message pair using XML-like tags (`<prefix>`, `<cursor />`, `<replace_region>`, `<suffix>`, `<types>`, `<recent_edits>`). The system prompt instructs the model to output only raw replacement code with no markdown or explanations.

### 16. Token Budget Management

Allocates a 15,000-token budget across categories: system prompt (1k), current file (6k), imported signatures (3k), edit history (1.5k), output space (3k), and buffer (1k). Truncates each section proportionally, giving 90% of the file budget to prefix and 10% to suffix.

### 17. Completion Caching

Caches completed edit results keyed by document URI + content MD5 hash + cursor position + edit history hash. Uses TTL-based expiration, auto-invalidates on document close, and returns cached completions instantly on repeated invocations at the same location.

### 18. Bounded Cache with Frequency-Recency Eviction

A generic cache data structure with configurable max size, TTL support, and group-based bulk invalidation. Eviction uses a frequency/recency score (`accessCount / ageSeconds`), preferring to evict expired entries first before scoring live entries.

### 19. LSP Service with Caching

Wraps VS Code's `executeDocumentSymbolProvider` and type hierarchy commands behind a bounded cache. Auto-invalidates on document changes and close events. Provides document symbols and supertype names for inheritance resolution.

### 20. Local Dependency Resolution

Given enclosing scopes and used identifiers, locates same-file symbol definitions (classes, interfaces, structs, enums) before the cursor. Resolves base class/supertype symbols via LSP type hierarchy and includes their source lines in the prefix context.

### 21. Intent Tracking (Edit History)

Monitors all text document changes in real-time, classifying edits as "added", "edited", or "pasted" based on content diff analysis. Batches rapid sequential edits (within 1.5s) into single intent entries, merges overlapping/adjacent edits, and maintains a rolling buffer of the last 35 entries.

### 22. Edit History Serialization & Hashing

Serializes the intent buffer into a readable format (`[type] path: lineRange -> "content"`) for inclusion in the LLM prompt. Computes an MD5 hash of the buffer for cache key generation, enabling cache invalidation when edit context changes.

### 23. Suggestion Accept/Reject Tracking

Records when users accept or reject completions as special intent entries. These are fed back into the edit history sent to the model, allowing it to adapt within a session based on user feedback.

### 24. Deduplication Service

Prevents redundant completions using three strategies: (1) **lookbehind** — trims completion lines that already exist above the cursor; (2) **structural overlap** — rejects completions with ≥2 consecutive lines matching existing code below at ≥85% Levenshtein similarity; (3) **trailing overlap** — rejects completions whose tail lines duplicate the lines immediately after the cursor.

### 25. Minimal Replacement Diff

Computes the smallest possible edit by finding the common prefix and suffix between old region text and new completion text. Only the differing middle portion is replaced, minimizing visual disruption and enabling precise deletion highlighting.

### 26. Deletion Decoration (Strikethrough UI)

Displays a red-highlighted, strikethrough decoration over text that will be deleted when a completion is accepted. Auto-clears on editor switches or selection changes, providing visual feedback for replacement-style completions.

### 27. Continuation Prediction

If the user types characters matching the start of the last accepted completion, the remaining portion is re-shown without a new API call. Detects divergence and clears the prediction when the user types something unexpected.

### 28. Pending Completion State Management

Tracks the currently displayed completion and its associated edit. Re-shows the same completion if the provider is re-triggered at the same position; clears all state (decorations, edit, context) when the user moves to a different line or document.

### 29. Completion Text Cleaning

Strips Markdown code fences (opening and closing triple-backtick blocks) and trailing explanations/comments that LLMs sometimes append, ensuring only raw code is inserted into the editor.

### 30. Configurable Extension Settings

Exposes 8 VS Code settings: 3 API keys (OpenRouter, Groq, Fireworks), model name, max tokens, completion cache size, completion cache TTL, and LSP cache size. Uses a singleton `ConfigurationService` with change listeners that auto-rebuild caches on setting changes.

### 31. Multi-Language Keyword Filtering

Maintains comprehensive keyword sets for 7 language families (JS/TS, Python, Rust, Go, Java, C, C++). Used during identifier extraction to exclude language keywords, ensuring only user-defined identifiers are considered for cross-file resolution and import filtering.

### 32. String Similarity (Levenshtein Distance)

Implements Levenshtein edit distance and a derived 0–1 similarity score. Used by the deduplication service to detect near-duplicate lines (≥85% threshold) between completions and existing code.

### 33. Language-Aware Truncation Markers

Generates syntactically-valid comment markers (e.g., `# ... N lines truncated ...` for Python, `/* ... */` for C-style languages) when prefix content is truncated, preserving code validity in the prompt.

### 34. Keybinding Integration

Registers `Tab` to accept and `Escape` to reject completions, with graceful fallback to normal Tab behavior when no completion is pending. Positions the cursor at the end of inserted text after acceptance.

---

## What a Beginner Would Learn (Video Tutorial)

1. **VS Code Extension Development** — How to scaffold, activate, register providers, contribute commands/keybindings/settings, and use the Extension Host lifecycle.
2. **InlineCompletionItemProvider API** — How VS Code's inline completion system works: triggering, ghost text display, cancellation tokens, and completion item creation.
3. **Calling LLM APIs** — Making streaming HTTP requests to OpenAI-compatible endpoints, parsing SSE chunks, and using `AsyncGenerator` for incremental token delivery.
4. **Tree-Sitter in VS Code** — Loading WASM grammars at runtime, parsing code into ASTs, traversing nodes, and extracting structural information (statement boundaries, declarations, signatures).
5. **LSP Integration** — Using VS Code's built-in LSP commands (`executeDocumentSymbolProvider`, `prepareTypeHierarchy`, `provideSupertypes`) to query language servers for symbols and type information.
6. **Prompt Engineering for Code Completion** — Structuring prompts with prefix/cursor/replace-region/suffix, managing token budgets, and including cross-file type context and edit history.
7. **Caching Strategies** — Building bounded caches with TTL, frequency-recency eviction, group invalidation, and content-hash-based cache keys.
8. **Code Deduplication** — Detecting and removing duplicate/overlapping suggestions using text normalization and Levenshtein similarity.
9. **Multi-Language Support** — Writing language-aware parsers for imports, keywords, and syntax across JS/TS, Python, Rust, Go, Java, C, and C++.
10. **Editor UX Patterns** — Implementing strikethrough deletion decorations, continuation predictions, minimal diff computation, and clean accept/reject flows.
11. **Singleton & Service Patterns in TypeScript** — Using singletons for configuration, dependency injection via constructors, and the Disposable pattern for cleanup.
12. **State Management in Extensions** — Tracking pending completions, edit intents, and last-completion state across asynchronous provider calls.

---

## Prerequisites

- **TypeScript** — Comfortable with classes, interfaces, generics, async/await, and `AsyncGenerator`.
- **VS Code Extension API** — Basic familiarity with `vscode` namespace (TextDocument, Position, Range, commands, workspace events). The [VS Code Extension API docs](https://code.visualstudio.com/api) are sufficient.
- **Node.js** — Understanding of npm, `package.json`, and the Node.js runtime.
- **HTTP & REST APIs** — Know how HTTP requests, headers, and JSON payloads work. Familiarity with streaming (SSE) is helpful but not required.
- **Basic AST Concepts** — Understanding what a parse tree is (nodes, children, types). No prior tree-sitter experience needed.
