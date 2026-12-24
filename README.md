# RecallTrace
An AI-powered tool that checks official safety notices for potential product recalls using OpenSearch, LangChain, and RAG.

## Development setup

Install Python 3.12 or later, [uv](https://docs.astral.sh/uv/), and Make. Then run:

```sh
make setup         # Create the environment and install locked dependencies
make check         # Run Ruff lint and formatting checks
make format        # Format Python files
```

The application and its tests are planned; see the [implementation plan](docs/plans/README.md).
