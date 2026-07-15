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
attributed to someone who cannot be shown to have said it. *(In progress.)*

**[Layer 8](https://layer8.kaipfstr.de)** — An encyclopedia of real computer,
phone and network faults whose build runs linters over its own content and aborts
when a claim is unbacked — a command that would not work, a fix nothing supports.
Deliberately German, because its readers are.
([source](https://github.com/Wasserpuncher/Layer-8))

## Tested on the author first

A tool that measures honesty is worth nothing until it has been pointed at the
person who wrote it. Every one of these was — and the false claims they turned up
in my own repositories are written down, with the true value and the fix commit
for each, in
**[A record of my own lies](https://github.com/Wasserpuncher/a-record-of-my-own-lies)**.
That page is the reason to trust this one.

## License

Each tool ships its own license (MIT). This manifest, MIT.
