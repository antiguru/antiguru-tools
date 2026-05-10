# antiguru-tools

Claude Code plugin marketplace aggregating tools authored by [antiguru](https://github.com/antiguru).

## Plugins

* [pollard](https://github.com/antiguru/pollard) — MCP server exposing Firefox-format performance profiles (samply, perf-imported) to Claude Code, plus skills for the recording workflow and view-preset cookbook.
* [binutils-mcp](https://github.com/antiguru/binutils-mcp) — MCP server exposing binutils-style binary inspection (nm, objdump, addr2line, readelf, size, strings, c++filt) plus DWARF symbolication, with a doctor skill for diagnosing the install.
* [timely-skill](https://github.com/antiguru/timely-skill) — Skill for writing timely dataflow and differential dataflow operators.
* [differential-skill](https://github.com/antiguru/timely-skill) — Skill for writing differential dataflow operators and working with columnar data.
* [columnar-skill](https://github.com/antiguru/timely-skill) — Skill for working with the columnar crate for struct-of-arrays data layout.

## Install

Add the marketplace once:

```
/plugin marketplace add antiguru/antiguru-tools
```

Then install individual plugins:

```
/plugin install pollard@antiguru-tools
/plugin install binutils-mcp@antiguru-tools
```

Each plugin lives in its own repository with its own release cycle.
This repo only carries the aggregator manifest at `.claude-plugin/marketplace.json`.

## License

Dual-licensed under either of

* Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
* MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.
