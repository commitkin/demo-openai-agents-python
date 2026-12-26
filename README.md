# Commitkin demo · OpenAI Agents SDK for Python

[Commitkin](https://www.commitkin.com) runs downstream tests on a library pull request. This independent historical replay uses the [Agents SDK snapshot](https://github.com/openai/openai-agents-python/tree/70c447e14ffabdf29bfaeb4bb3df33bb6dfaaab7) just before the cache-write fix. It tests whether constructing `Usage()` gives an empty list of request entries. The original fixtures supply a dummy key and guard against live model calls.

    python -m pytest tests/test_usage.py::test_usage_request_usage_entries_default_empty

The demo keeps the original source, usage tests, conftest and supporting modules. It replaces the uv workspace with a standalone hashed pip selection for Python 3.12 on x86-64 Linux. The OpenAI Python pin moves from 2.36.0 to 2.44.0. The other 44 selected wheels match the original lock. Pytest imports the SDK from src. Commitkin builds each OpenAI Python revision offline and installs its wheel over the pin in a fresh environment.
