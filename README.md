# DI-Agent

**Domain-Knowledge-Informed Agent for Bearing Health Management**

This repository is a **public-facing scaffold** for the DI-Agent project described in the thesis *Large Language Model-Based Bearing Health Management System*.

At the current stage, the thesis has **not yet been formally published**, and the complete implementation will be organized and released **after publication**. Therefore, this repository currently provides only the project structure, release notes, and documentation placeholders, rather than the full source code.

## Project Status

- Current status: repository scaffold prepared
- Full implementation: to be released after paper/thesis publication
- Included now: directory structure, documentation placeholders, and release plan
- Not included now: full model code, prompts, training/inference scripts, or dataset files

## Planned Repository Structure

```text
DI-Agent/
├── .github/
│   └── workflows/
│       └── ci.yml
├── configs/
│   └── README.md
├── docs/
│   ├── roadmap.md
│   ├── release_plan.md
│   └── citation.md
├── examples/
│   └── README.md
├── src/
│   └── di_agent/
│       ├── __init__.py
│       ├── agents/
│       │   └── README.md
│       ├── memory/
│       │   └── README.md
│       ├── reasoning/
│       │   └── README.md
│       ├── pipelines/
│       │   └── README.md
│       ├── prompts/
│       │   └── README.md
│       └── utils/
│           └── README.md
├── tests/
│   └── test_placeholder.py
├── .gitignore
├── LICENSE.md
├── pyproject.toml
└── requirements.txt
```

## Release Note

The current repository is intentionally lightweight. It is designed for:

1. establishing the project identity of DI-Agent,
2. documenting the intended module organization,
3. supporting future public release after publication, and
4. providing a citation/release entry for the thesis and related work.

## Future Release Plan

After publication, the repository is expected to be updated with:

- core multi-agent orchestration code,
- knowledge-data fusion reasoning modules,
- adaptive method selection workflows,
- prompt templates,
- example inference scripts,
- reproducibility instructions.

See `docs/release_plan.md` for the staged release plan.

## Citation

Please see `docs/citation.md` for the provisional citation text.

## License

A definitive open-source license will be selected and added when the public implementation is released.

## Contact

For academic communication, the corresponding project/thesis information can be described in the repository after publication.
