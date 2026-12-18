# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This application has its own version line, independent from the `dsviper`
runtime version (declared as a dependency in `requirements.txt`).

## [Unreleased]

### Changed
- Requires `dsviper >= 1.2.34`, which loads a commit faster. The generated code and the
  commit-program view already needed 1.2.31.
- The typed infrastructure is generated from the Graph Editor model as `kibo.toml`
  declares, by kibo-project (kibo 2.0.0, kibo-template-viper 2.0.0): the package `gei`, with the types in `gei.graph` and one scope per
  attachment in `gei.graph.attachments` (`attachments.Graph.topology.union_vertex_keys`).
  It replaces the copy of the 1.2 generated package that lived under `ge/`, and leaves
  out the model's function pools, which belong to a C++ application.
- The business functions, formerly `model/`, are the package `ge`.
- Written against `gei`: a typed container is the package's declared one
  (`containers.Set_of_Graph_VertexKey()` rather than `Set_Graph_VertexKey()`), `get`
  returns an optional to unwrap, and fields and methods are spelled in snake_case.

### Added
- `tests/golden/scenario.py`: the business functions run step by step on an in-memory
  database, and every document they leave behind is compared with a recording made
  from the 1.2 code.

### Fixed
- **The commit-program and documents views no longer stall on a large commit or concept**
  (dsviper-components). The commit-program view built one row per opcode, and the key list one
  row per key, named by a database read, at every concept change, navigation and state change.
  Both views, and the key-selection dialog, now read a table model that formats only the rows on
  screen.
- **The commits view enables Delete on a head again**: it compared the method `commit_id`
  with the head ids instead of calling it, so the button never enabled (dsviper-components).

## [1.2.0] - 2026-06-17

First standalone release of the Graph Editor (Qt Widgets).

### Added
- Graph Editor GUI over a Database / CommitDatabase.
- Runs on Python 3.10–3.14; requires dsviper >= 1.2.16.
- Independent version line (`_version.py`), reported via the application
  version and the About dialog, decoupled from the `dsviper` runtime.
