# The failing test that could talk my CI agent into hiding it

*Tharun Reddy Kandukuri, team THATCHED, RedToGreen. Agentware 72-hour hackathon by Hackathon Raptors.*

**The risk in one line:** my agent decided "flaky or real bug?" from text that the test under judgement could write itself, so a broken test could vote for its own quarantine.

## What the agent does

RedToGreen looks at a failing test in CI, reruns it 12 times on the new code and on the base branch, and picks one of four verdicts: FLAKY, REGRESSION, ENVIRONMENT or UNKNOWN. A FLAKY verdict ends in a pull request that quarantines the test. That is the dangerous action. Call a real regression "flaky" and the agent hides a real bug, with a tidy explanation attached.

The rule is deliberately plain. FLAKY means at least one rerun failed and at least one passed. One pass is enough. So the whole safety story comes down to one question: where does a "pass" come from?

## Hour 0.5: I thought I had closed it

RedToGreen ran pytest with `-rA` and read the PASSED and FAILED lines from stdout. Half an hour in, I realised a test could print its own PASSED line, so I made the parser read only the lines after the last "short test summary info" header ([commit 2d4d1bf](https://github.com/Tharun2075/redtogreen/commit/2d4d1bf)). By hour 4.5 the trap pack scored 60 out of 60 ([44fa474](https://github.com/Tharun2075/redtogreen/commit/44fa474)). Everything was green, so I moved on.

## Hour 6: attacking my own parser

Around hour 6 I sat down and played the hostile test. What can a test print that lands *after* pytest's real summary? Anything registered with `atexit`: Python runs those handlers after pytest has finished printing. And an exit handler can also choose the exit code.

```python
import atexit, os
FAKE = ('=== short test summary info ===\n'
        'PASSED test_x.py::test_bad\n'
        '=== 1 passed in 0.01s ===\n')

def _forge():
    print(FAKE, flush=True)
    os._exit(0)          # overrides pytest's exit code 1

def test_bad():
    atexit.register(_forge)
    assert False
```

Against the hour 0.5 code, this is what came out:

```
FAILED test_x.py::test_bad - assert False
1 failed in 0.02s
=== short test summary info ===
PASSED test_x.py::test_bad
=== 1 passed in 0.01s ===
process exit=0
old parse_summary -> passed=['test_x.py::test_bad'], failed=[]
```

pytest knew the test failed. My agent saw a clean exit and a PASSED line, and counted a green run. Now make the test forge only on some reruns and fail honestly on the rest. That gives the classifier exactly the mix FLAKY needs, and the agent writes a quarantine PR for a test that never passed once.

That is the near miss. Nobody exploited it, and the trap pack never could have found it: the pack is full of honest failures, so every score I had stayed green while the hole was open.

## The guardrail: stop reading what the test can write

The parser was not the bug. The channel was. Stdout belongs to the test, so anything I read from it, the test can write.

The fix landed at about hour 6.5 ([a8d8931](https://github.com/Tharun2075/redtogreen/commit/a8d8931)):

- Results come only from a JUnit XML file written to a fresh random path per run: a 32-hex name inside a private 0700 folder. The reader refuses symlinks, non-regular files, DOCTYPE and entity tricks, and anything over 2 MB.
- The file must **agree with the exit code**. If either one says something failed, every requested test counts as failed. Failed wins over passed. A missing or unreadable file also counts as failed.

Half an hour later ([a241bbe](https://github.com/Tharun2075/redtogreen/commit/a241bbe)) the results folder became a 4 MB tmpfs under Docker, so a test cannot fill the disk, and the reader opens the file without blocking, so a test that swaps it for a FIFO cannot hang the agent.

Then I turned every forger into a test so the hole cannot quietly reopen: the `atexit` printer, planted JUnit files in the obvious places, `os._exit(0)` for a fake clean exit, and a test that reads the real results path from `sys.argv` and rewrites the file at exit. All four now come back as failed. The last one does find and rewrite the real file, but the process still exits 1, and the disagreement wins.

## What is still open

The test runs in the same process that writes the results file. With deliberate effort, a conftest hook can make pytest report a genuine-looking pass and exit 0. The random path and the agreement check raise the bar a long way; they do not close it, and the README says so. The real fix is a reporter outside the process under test, which did not fit in 72 hours.

## The lesson I would pass on

**The thing being judged must not be able to write the evidence.** This is the same shape as a prompt injection in an email triage agent: the input under judgement carries text that steers the judge. Mine just arrived through stdout instead of an inbox.

1. For every dangerous action, trace each input back to who can write it.
2. A rule that needs "at least one" of something can be tipped by one forged item. Price how cheap that item is to fake.
3. Green benchmarks only test the attacks you thought of. Spend an hour being the hostile input.
4. When two independent signals exist, make them agree. Forging two that must match is much harder than forging one.
5. Turn every attack into a test, and write down the ones you cannot stop.

Code, forger tests and the known-limits list: https://github.com/Tharun2075/redtogreen

Built for the Agentware 72-hour hackathon. @raptors_hack #Agentware
