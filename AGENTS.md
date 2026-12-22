# AGENTS.md

This is a ReScript monorepo using Yarn v4 workspaces. Follow these guidelines when developing.

## Documentation References

**IMPORTANT**: When working with code in this repository, always refer to these official documentation sources:

### ReScript Language Reference
- **ALWAYS USE THIS FOR RESCRIPT CODE**: https://rescript-lang.org/llms/manual/llms.txt
- **LLM Full Documentation**: https://rescript-lang.org/llms/manual/llm-full.txt
- **Language Manual**: https://rescript-lang.org/docs/manual/introduction
- **Use for**:
  - ReScript syntax and language features
  - Standard library APIs
  - Type system details
  - External bindings and interop patterns
  - Best practices and idioms
- Ensure suggestions match this version. Refer to the indexed ReScript manual and LLM documentation. 
- When dealing with promises, prefer using `async/await` syntax.
- Never ever use the `Belt` or `Js` modules, these are legacy. -
- Always use the `JSON.t` type for json. - Module with React components do require a signature file (`.resi`) for Vite HMR to work. Only the React components can be exposed from the javascript.

## Development Tools

### ReScript LSP Integration
- **IF the rescript-lsp plugin is installed and available in Claude Code**, use it to structurally analyze, search, and navigate ReScript code
- When available, prefer LSP features for:
  - Document symbols and structure analysis (viewing modules, types, functions)
  - Go to definition and find references
  - Type information and hover documentation
  - Structural navigation within functors and modules
- LSP-based code exploration is more accurate than text-based search for understanding ReScript module structure

## Build Commands

- Build all: `yarn build`
- Watch mode: `yarn watch`
- Clean build: `yarn clean`
- Run all tests: `yarn test`
- Run project tests: `yarn test-advent-of-code`, `yarn test-rescript-snippets`
- Run single test file: `yarn workspace <pkg> jest <path>/<File>_Test.res.mjs`
- Build a single package: `yarn workspace <pkg> build`

## Code Style
- ReScript v12, ES modules, in‑source `.res.mjs`
- camelCase for functions/vars; PascalCase for modules/types/constructors
- Prefer native ReScript constructs (exhaustive `switch` / pattern matching over `if`/`else`) when there is no performance hit
- Prefer functional style over imperative (`let rec` tail recursion, higher-order functions, immutable data) over loops and `ref`s when performance and readability are preserved; verify compiled `.res.mjs` and benchmarks when optimizing hot paths
- When an imperative loop is needed, prefer `for` loops over `while` loops if cleaner and easier to read without a performance hit
- Use `Option`/`Result`; avoid exceptions
- One `expect` per test; use tuple expects for multi-value assertions
- Keep imports minimal; avoid unused opens
- Immutable by default; avoid mutation
- Provide explicit types for public functions
- `.resi` interface files should mirror module boundaries

## Project Rules
- Graphology APIs often return `Nullable`; convert via `Nullable.toOption`
- Respect Cursor/Copilot rules if present in `.cursor/` or `.github/copilot-instructions.md`
- Never use npm; use Yarn workspace commands only
- Use Conventional Commits for all commit messages
