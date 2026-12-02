# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **897 tests passed, 2 need an optional extra** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 3s | `uv pip install -q -e '.[test]' litellm langchain-core` |
| test | FAIL | 74s | `python -m pytest tests -q -p no:cacheprovider --ignore=tests/vector_stores --ignore=tests/llms --ignore=tests/embeddings 2>&1 \| tail -15` |

## What this means

The test suite ran 899 tests outside the provider-specific folders: 897 passed, 22 skipped. The 2 failures are reranker fallback tests that need the optional sentence-transformers / Hugging Face extras.

## Output

<details><summary>install — PASS</summary>

```text
(no output)
```

</details>

<details><summary>test — FAIL</summary>

```text
"%s does not have the attribute %r" % (target, name)
            )
E           AttributeError: <module 'mem0.reranker.sentence_transformer_reranker' from './mem0/reranker/sentence_transformer_reranker.py'> does not have the attribute 'CrossEncoder'
/opt/homebrew/Cellar/python@3.12/3.12.13_4/Frameworks/Python.framework/Versions/3.12/lib/python3.12/unittest/mock.py:1437: AttributeError
=============================== warnings summary ===============================
tests/rerankers/test_llm_reranker_rerank.py::TestRerank::test_custom_scoring_prompt
  ./tests/rerankers/test_llm_reranker_rerank.py:127: DeprecationWarning: LLMRerankerConfig.scoring_prompt is deprecated and will be removed in a future version. The prompt is now used as the system message.
    reranker = LLMReranker({"provider": "openai", "scoring_prompt": custom_prompt})
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/rerankers/test_reranker_fallback_no_mutation.py::TestHuggingFaceFallbackNoMutation::test_fallback_does_not_mutate_original_documents
FAILED tests/rerankers/test_reranker_fallback_no_mutation.py::TestSentenceTransformerFallbackNoMutation::test_fallback_does_not_mutate_original_documents
2 failed, 897 passed, 22 skipped, 1 warning in 68.65s (0:01:08)
```

</details>

## Not tested here

Vector store, LLM and embedding provider tests (they call external services or need their client libraries).

## Agent Stack guide check

The first quick start called `search(..., user_id=...)`, which current versions reject with a ValueError. Fixed to `filters={"user_id": ...}`; verified the old form fails and the new form reaches the model.
