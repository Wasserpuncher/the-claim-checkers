# The Claim Checkers

**A claim that nothing checks will eventually be false.** These are tools that
measure one thing: the gap between what something claims to be and what it is —
and fail a build when the two disagree.

They are not linters of style and they are not test frameworks. Each one takes a
specific kind of promise a project makes about itself — in a README, a CHANGELOG,
a cookie banner, a legal notice, a quotation, an encyclopedia entry — and holds
it to the evidence. A promise a machine can check should be checked by a machine,
because the author is the one party who cannot be trusted to check it: the errors
always run in the author's favour.

## The family

**[readme-check](https://github.com/Wasserpuncher/readme-check)** — Runs the
console blocks in your README and checks they still print what you promised; a
number in your prose can name the command that settles it.
`pip install git+https://github.com/Wasserpuncher/readme-check` *(not the PyPI
name — that belongs to someone else).*

**[changelog-check](https://github.com/Wasserpuncher/changelog-check)** — Checks
that every commit hash your CHANGELOG cites is actually reachable in the history,
not just present as a dangling object a rebase left behind.

**[consent-check](https://github.com/Wasserpuncher/consent-check)** — Clicks
**Reject all** on your cookie banner and measures what the browser then does,
against the same site's **Accept all** run, so the site is its own yardstick. It
reports facts, never a legal verdict.

**[impressum-check](https://github.com/Wasserpuncher/impressum-check)** — Fails
the build when a site is missing a disclosure German law requires (§ 5 DDG,
Art. 13 GDPR); every rule cites the statute it enforces. Deliberately German,
because the law it checks is.

**[quote-check](https://github.com/Wasserpuncher/quote-check)** — Binds a
quotation to a source it can be checked against, and fails when a quote is
attributed to someone who cannot be shown to have said it.

**[badge-check](https://github.com/Wasserpuncher/badge-check)** — Checks that the
badges in your README point at *this* repository and tell the truth: it fails when
a badge names a placeholder account, a workflow that does not exist, or renders
*passing* over a build that is actually red.

**[ci-alibi](https://github.com/Wasserpuncher/ci-alibi)** — Every tool above runs
in CI, which makes the green check mark the claim they all rest on. This checks
*that*: it finds the steps a workflow is structurally incapable of failing on,
and it does not read the script — it runs it under the exact shell GitHub would
use, with one command made to fail, and reads the exit code. The case nobody
believes: GitHub's implicit default is `bash -e` **without** `pipefail`, so
`pytest | tee log.txt` is green however the tests went.
[Measured over the 500 most-starred repositories](https://github.com/Wasserpuncher/ci-alibi-field-report):
535 findings looked problematic, and reading the strongest by hand left **one**.

**[skip-check](https://github.com/Wasserpuncher/skip-check)** — The other half
of `ci-alibi`: that one asks whether a failure would be noticed, this one asks
whether the check ran at all. `pytest` prints `284 passed, 12 skipped` and goes
green; a skip is a claim — *this test does not apply here* — and nothing in that
run checks it. It reads the skip conditions out of the suite and the
environments out of `.github/workflows`, and reports the tests whose condition
holds in *every* environment the project runs. Its own test suite runs pytest
over 20 fixture tests and requires its verdict to match what pytest actually
did, test for test.

**[clean-room-check](https://github.com/Wasserpuncher/clean-room-check)** — Runs
your README's install steps from zero in a fresh container, with nothing
preinstalled, and fails when the documented flow does not actually work. It covers
the one line readme-check deliberately skips: the install.

**[Layer 8](https://layer8.kaipfstr.de)** — An encyclopedia of real computer,
phone and network faults whose build runs linters over its own content and aborts
when a claim is unbacked — a command that would not work, a fix nothing supports.
Deliberately German, because its readers are.

## Tested on the author first

A tool that measures honesty is worth nothing until it has been pointed at the
person who wrote it. Every one of these was, before it was pointed at anyone
else — the false claims its author had shipped in his own repositories are what
it was built to catch.

## License

Each tool ships its own license (MIT). This manifest, MIT.
