# ai-code-eval-harness

A small grader for Python code. I built it with LLM-written code in mind, but so far it has only graded the hand-written samples in this repo. Give it a problem folder and a submission file, and it runs the problem's pytest suite against that file in a fresh temp folder with a timeout, then writes a JSON report.

[![tests](https://github.com/sainakakkar2006/ai-code-eval-harness/actions/workflows/tests.yml/badge.svg)](https://github.com/sainakakkar2006/ai-code-eval-harness/actions/workflows/tests.yml)
[![python](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square)](pyproject.toml)
[![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

<img src="docs/images/run-pipeline.svg" width="860" alt="One run: the submission is copied into a fresh temp folder as solution.py next to the problem's tests, pytest runs in a subprocess with a timeout, the last line of pytest output is parsed, and a JSON report is written">

> [!WARNING]
> This is not a security sandbox. The submission runs as a normal child process with your environment variables, your files and your network. Only run code you would run yourself. See [Limitations](#limitations).

## Why I built this

I made this project to understand how coding websites and AI coding benchmarks check whether a submitted solution is correct. The idea is simple. You do not compare the code to a reference answer. You run it against tests.

That is how the well-known code benchmarks work:

- HumanEval, the benchmark from OpenAI's Codex paper, is [164 hand-written programming problems with an average of 7.7 unit tests each](https://arxiv.org/abs/2107.03374) (section 2.2). A generated solution counts as correct only if it passes the tests.
- SWE-bench has [2,294 problems taken from real GitHub issues](https://arxiv.org/abs/2310.06770). A model's patch counts as solving the issue only if the repo's tests pass after it is applied.

Both are also clear that running the code is the risky part. OpenAI's [human-eval README](https://github.com/openai/human-eval#usage) says the program exists to run untrusted model-generated code, and the line that executes it ships commented out so users read the warning first. The Codex paper describes a gVisor-based sandbox built so these programs could not reach sensitive resources or exfiltrate data from the host. This harness does the grading half of that. It does not do the sandbox half, and the limits are written out below.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
eval-harness run --problem problems/two_sum --submission submissions/two_sum_buggy.py
```

The command exits 0 when every test passes and 1 otherwise, so it can sit in a script or a CI step.

## What a run looks like

<img src="docs/images/outcomes.svg" width="860" alt="Three real runs against two_sum: the reference solution passes 4 of 4 tests, the buggy submission fails 4 of 4, and an infinite loop is reported as timeout with exit_code null after about 3 seconds">

The buggy submission in `submissions/two_sum_buggy.py` returns the two indices in the wrong order, and it returns `(-1, -1)` instead of raising when there is no answer. So it fails all four tests. Trimmed report from the command above:

```json
{
  "exit_code": 1,
  "problem": "two_sum",
  "pytest": {
    "errors": 0,
    "failed": 4,
    "passed": 0,
    "skipped": 0,
    "summary": "4 failed in 0.02s"
  },
  "status": "failed",
  "stdout": "... FAILED tests/test_solution.py::test_finds_basic_pair - assert (1, 0) == (0, 1) ..."
}
```

The counts say how much is wrong. The `stdout` field keeps pytest's full output, so the failing test name and the assertion are in the report too. That second part is what you need when you are trying to work out why a model's answer is wrong.

The timeout card above comes from a throwaway `while True: pass` submission (not in the repo) run with `--timeout 3`. The child process is killed, the report says `"status": "timeout"` with `"exit_code": null`, and the grader moves on.

## How it works

For each submission, `evaluate_submission` in `src/eval_harness/runner.py`:

1. Creates a new temp folder.
2. Copies the submission in as `solution.py`, with the problem's `tests/` folder next to it. Every test file does `from solution import ...`, so the submission's original file name never matters. Without that rename, each problem's tests would need to know the file name in advance, which gets messy fast.
3. Runs `python -m pytest -q tests` in a subprocess, inside the temp folder, with a timeout (10 seconds by default).
4. Reads the last line of pytest's output (for example `1 failed, 2 passed in 0.04s`) and pulls the counts out with a regex.
5. Returns `passed` only if pytest exited 0 and pytest's JUnit XML report shows at least one test ran with no failures or errors. Anything else is `failed`, or `timeout` if the process had to be killed. The temp folder is deleted when the run ends.

It uses a subprocess instead of importing the submission so that a crash, an infinite loop or a `sys.exit()` in the submission cannot take the grader down with it, and so the timeout has a process to kill.

### Batch scoring

```mermaid
flowchart LR
    M[batch_manifest.json<br/>jobs + points] --> J[for each job]
    J --> E[evaluate_submission<br/>own temp folder]
    E -->|passed| P[earn all points]
    E -->|failed or timeout| Z[earn 0]
    P --> R[suite report<br/>earned, possible, percent]
    Z --> R
```

`eval-harness batch` reads a manifest of jobs. Each job names a problem and a submission, plus optional `points` and `timeout_seconds`. Paths are resolved relative to the manifest file.

```json
{
  "id": "dependency-order-reference",
  "problem": "../problems/dependency_order",
  "submission": "../problems/dependency_order/solution.py",
  "points": 5
}
```

<img src="docs/images/batch-score.svg" width="860" alt="Batch score for examples/batch_manifest.json: two-sum-buggy earns 0 of 2 points, normalize-event-reference 3 of 3, dependency-order-reference 5 of 5, total 8 of 10 points, 80.0 percent">

Running `eval-harness batch --manifest examples/batch_manifest.json` gives this summary (the per-job `results` list is left out here):

```json
{
  "earned_points": 8,
  "failed": 1,
  "passed": 2,
  "possible_points": 10,
  "score_percent": 80.0,
  "suite": "sample-agent-submissions",
  "total": 3
}
```

Points are all or nothing per job. A submission that passes 3 of 4 tests still earns 0 for that job, which is the same rule HumanEval and SWE-bench use for a single solution. The pass and fail counts are still in each job's result if partial credit is ever needed.

<details>
<summary><b>CLI reference</b></summary>

`eval-harness run` evaluates a single submission:

| Argument | Default | What it does |
|---|---|---|
| `--problem` | (required) | Problem directory |
| `--submission` | (required) | Candidate Python file |
| `--timeout` | `10` | Per-run timeout in seconds |
| `--out` | none | Write the JSON report to a file |

`eval-harness batch` evaluates jobs from a manifest:

| Argument | Default | What it does |
|---|---|---|
| `--manifest` | (required) | Batch manifest JSON |
| `--timeout` | `10` | Default per-run timeout (a job's `timeout_seconds` overrides it) |
| `--out` | none | Write the JSON report to a file |

The timeout matters more than it looks. A submission with an infinite loop would otherwise hang the whole batch. Ten seconds is generous for these problems, and a submission that hits it is reported as `timeout` instead of being waited on forever.

</details>

## Limitations

<img src="docs/images/isolation.svg" width="860" alt="What the temp folder, subprocess and timeout handle (infinite loops, crashes, leftover files, slow jobs) and what they do not (environment variables, files outside the temp folder, network, CPU and memory)">

- **Not a sandbox.** The child process gets `os.environ.copy()`, so any API key or token in your shell is visible to the submission. It is easy to check: set `DEMO_TOKEN=example-not-real`, submit a `two_sum` that returns `(0, os.environ["DEMO_TOKEN"])`, and the value shows up in the failing assertion in the report. The submission can also read files outside the temp folder and use the network.
- **Only a time limit.** There is no memory or CPU cap, so a submission that allocates a huge list can still slow the machine down before the timeout hits.
- **It can still be fooled.** The JUnit check stops a submission that exits early. It does not stop one that tampers with pytest from inside, because the submission and the tests run in the same process. Two examples: a submission that replaces pytest's test runner with a function that does nothing gets `4 passed`, and a submission that writes its own JUnit report and then exits is graded `passed` too. A grader that has to face code written to cheat needs the tests to run apart from the submission, in a separate process or a container.
- **Summary parsing is simple.** It reads only the last line of pytest's output. When a submission calls `sys.exit()` at import time, that last line is not a normal summary, so the report says `failed` with every count at 0. The status is right. The counts are not useful.
- **Python and pytest only.**

To run truly untrusted code, the next step would be a container with no network, a non-root user, a read-only mount for the tests, memory and CPU limits, and an empty environment instead of a copy of mine.

## Notes

A code review found a way to cheat the grader. The first version trusted pytest's exit code alone, so a submission with `import os; os._exit(0)` at the top ended pytest with code 0 before any test ran, and the harness graded it `passed` with full points. Printing a fake `4 passed` line before exiting would also have fooled a check based on the summary text. The fix is to also read the JUnit XML report that pytest writes to a separate temp folder. An early exit never writes it, so the run fails. Both tricks are now tests in `tests/test_runner.py`. Code running inside pytest can still tamper with the report on purpose (see Limitations), which is one more reason the harness is not a sandbox.

At first the batch runner only reported pass or fail per job. Adding points-based scoring made the output feel like a real autograder instead of a test wrapper, and it is useful when different problems are worth different amounts.

## Layout

```
problems/
  two_sum/            README.md, starter.py, solution.py, tests/
  normalize_event/    same layout
  dependency_order/   same layout
submissions/
  two_sum_buggy.py    deliberately wrong, to see a failing report
examples/
  batch_manifest.json three jobs with points
src/eval_harness/
  runner.py           temp folder, subprocess, parsing, scoring
  cli.py              the eval-harness command
tests/
  test_runner.py
docs/images/          diagrams used in this README
```

## Verify

```bash
pytest
```

## License

MIT. See the [LICENSE](LICENSE) file.
