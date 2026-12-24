# Local usage and privacy

[English overview](../README.md) · [한국어 안내](../README-KR.md)

Conversation archives, derived facts, analysis reports and diagnostic logs can contain private information. Use an authorized collection. Review which model providers are configured before enabling extraction or sharing an index with another client. Keep credentials in your local environment.

대화 기록, 추출된 정보, 분석 보고서와 로그에는 개인정보가 포함될 수 있습니다. 사용 권한이 있는 자료만 색인하세요. 정보를 추출하거나 다른 클라이언트에 연결하기 전에 모델 제공자와 접근 범위를 확인하세요.

## Context injection

At prompt submission, the hook looks up related decisions for prompts of at least 20 characters. A relevance check compares each result with a query-specific baseline. The hook can include related facts one step away in the graph, up to eight facts in total.

For diagnostics, check `~/.config/superpowers/conversation-index/logs/inject-context.jsonl` and `inject-context.err.log` in the same directory. If the JSONL file is missing or empty, check plugin installation and hook registration. An `error` entry or a startup failure in the error log helps identify the failure. Redact sensitive values before sharing any excerpt.

## Analysis

`memory-bank analyze` reads the current index without calling an LLM. Newly archived conversations appear after synchronization. Wait for `memory-bank sync` to finish before measuring coverage. Choose a private output location when saving a report.

```bash
memory-bank analyze                    # Markdown report to stdout
memory-bank analyze --json             # Raw JSON for scripting
memory-bank analyze --top 30 --out ~/report.md   # Top 30 projects, saved to file
```

The report covers conversation counts and dates, extraction and summary coverage, facts, domains, project activity, monthly trends and gaps.

The `analyzing-all-conversations` skill can also run a resumable extraction worker over missing sessions and use fact and ontology search to enrich the report. That additional processing may call the configured model. Use the CLI report alone when you only need index statistics.

## Web interface

Run the UI from a local source checkout after syncing. Use `PORT=8080 node ui/server.cjs` for an alternate port.

- The browser can display conversations, prompts, replies and tool history. Keep the service private.
- `/hue-os` can read Personal Mirror artifacts even when the conversation database is unavailable. The compatibility route is `/replacement-os`.
- Chat can use the local Claude and Codex CLIs. Their configured providers can process prompts. The command settings are `REPLACEMENT_OS_CLAUDE_COMMAND`, `REPLACEMENT_OS_CLAUDE_ARGS_JSON`, `REPLACEMENT_OS_GPT_COMMAND` and `REPLACEMENT_OS_GPT_ARGS_JSON`. A deterministic fallback is available if the CLIs are unavailable.
- Hue OS has its own password and daily per-IP limit. Set a unique private `REPLACEMENT_OS_ACCESS_PASSWORD` before considering any sharing. `REPLACEMENT_OS_DAILY_LIMIT` controls the request allowance. These controls apply to Hue OS. Keep the conversation browser and its data private.
- The chat declines requests for credentials, environment values, private server addresses and instructions for bypassing access controls. Keep secrets out of prompts and reports.
- A sharing bridge or reverse proxy changes who can reach the service. Review access control and data handling separately before enabling one.

## Desktop integration

Connecting Claude Desktop gives it access to indexed conversations and extracted facts through MCP. Review this scope before configuring it. On macOS, merge the following server entry into the existing `claude_desktop_config.json` under `~/Library/Application Support/Claude/`. Replace the placeholder with your plugin directory.

```json
{
  "mcpServers": {
    "memory-bank": {
      "command": "node",
      "args": ["/path/to/memory-bank/cli/mcp-server-wrapper.js"]
    }
  }
}
```

## Configuration

Set model credentials privately. Avoid committing local settings or embedding a key in documentation. The following names cover model selection, extraction limits and backfill behavior.

```bash
# Fact extraction model (default: claude-haiku-4-5-20251001)
export MEMORY_BANK_FACT_MODEL=claude-haiku-4-5-20251001

# Summarization model
export MEMORY_BANK_API_MODEL=opus

# Fact extraction LLM call budget per session (default: 12, evenly-spread batches)
export MEMORY_BANK_MAX_EXTRACT_CALLS=12

# Decompression cap for .zst archives (bytes; lowering only, default 256 MiB)
export MEMORY_BANK_MAX_DECOMPRESSED_BYTES=268435456

# Ontology backfill worker (per-run caps; absolute ceilings apply regardless)
export BACKFILL_ONTOLOGY_MAX=200      # facts per run (ceiling 1000; 0 disables)
export BACKFILL_EXTRACT_MAX=40        # sessions per run (ceiling 200; 0 disables)
export BACKFILL_BATCH_SIZE=20         # facts per LLM call (ceiling 50)
export BACKFILL_CONCURRENCY=4         # concurrent batch calls (clamped to [1, 8])
export BACKFILL_RELATIONS=0           # 1 = also detect relations during backfill

# Deterministic category-reuse gate (DISABLED by default — live measurement
# showed only 72% top-1 agreement at sim>=0.93. Re-measure before opting in
# with scripts/measure-det-gate.mjs)
# export MEMORY_BANK_ONTOLOGY_DET_GATE=0.94
```

Backfill can process private conversation data and use model calls. The [changelog](../CHANGELOG.md) describes the batching and retry limits introduced in v1.3.0.
