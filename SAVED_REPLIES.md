# Saved replies for ZIO maintainers

GitHub saved replies belong to one personal account, not to the organization.
Each maintainer copies the ones they want into **Settings → Saved replies** (up to 100 per account).
This file keeps the shared wording in one place.

Replace `<...>` before posting. Each reply ends with a way forward, so a real newcomer knows what to do next.

---

## 1. Duplicate of an earlier open PR

> Thanks for working on this! #<earlier PR> already addresses #<issue>, and it was opened first, so we're closing this one to keep reviews in one place.
>
> If your approach is different or better, please say how in a comment on #<earlier PR>. Reviews and suggestions there are very welcome.
> If you'd like another issue to work on, comment on it first so others know you've picked it up.

## 2. No sign of human review (doesn't compile, unrelated changes, invented APIs)

> Thanks for the PR. We're closing it because it doesn't look ready for review yet: <one concrete reason, e.g. "it doesn't compile on Scala 3", "it changes 14 unrelated files", "`ZIO.foo` doesn't exist">.
>
> AI tools are welcome here, but our [AI rules](https://zio.dev/contributor-guidelines/#using-ai-tools) ask that a person reads every line, compiles it and runs the tests before asking for review.
> You're welcome to open a new PR once that's done.

## 3. Missing AI-use line (ask; do not close)

> Thanks! Could you fill in the "AI use" line of the PR template? One line is enough: whether an AI tool helped, and with what.
> Saying it did is fine and won't count against the PR. See the [AI rules](https://zio.dev/contributor-guidelines/#using-ai-tools).

## 4. Author can't explain the change or doesn't answer review

> We asked about <point> on <date> and haven't had an answer we can use, so we're closing this PR for now.
>
> Our [AI rules](https://zio.dev/contributor-guidelines/#using-ai-tools) ask the author to explain each change and answer review questions themselves.
> If you'd like to pick it up again, reopen it or comment here with your answer. We're happy to help if something in the codebase is unclear.

## 5. Many PRs from one account at once

> Thanks for your interest in ZIO. You opened <N> PRs in <time>. We can't see that each one was reviewed and tested by you, which our [AI rules](https://zio.dev/contributor-guidelines/#using-ai-tools) ask for, so we're closing them.
>
> Please pick the one you care about most, check every line, run the tests, and reopen that one. Once it's merged, you're welcome to open the next.

## 6. Issue needs a design decision first

> Thanks for taking this on. This issue needs a design decision before code: <short reason, e.g. "the scheduler change affects every fiber">.
> We're closing the PR for now. Please describe your plan in #<issue>, and once a maintainer agrees on the approach, a new PR is very welcome.

---

Written by an LLM
