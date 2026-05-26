# STAR stories

5 stories I have ready. Each one is short — 90 seconds out loud, written as bullets so I can adapt to the prompt.

## Format

- **Situation**: 1 sentence on the context
- **Task**: what was my responsibility?
- **Action**: what did I specifically do?
- **Result**: measurable outcome

## Story 1: "Tell me about a time you disagreed with a senior leader"

- **S**: VP of engineering pushed us to launch a feature 6 weeks early to chase a competitor
- **T**: I was tech lead on the team. Had to either commit to the date or push back
- **A**: I wrote a 1-page memo showing what we'd ship at 6 weeks (60% of the feature, no migration story) vs at 12 weeks (full feature). Asked VP to pick. He picked 12 weeks after seeing the tradeoffs.
- **R**: Shipped on time at 12 weeks. Migration logic prevented two customer-impact incidents in the first month. VP later cited it as the right call.

## Story 2: "Describe a project that didn't go well"

- **S**: Took on rewriting a billing service that nobody owned. Quarter-long project.
- **T**: I'd estimated 8 weeks. Came in at 14.
- **A**: Underestimated migration complexity (we had 200K legacy customer records, each with edge cases). Should have done a 1-week spike before committing to the 8-week estimate.
- **R**: Shipped 6 weeks late. Re-org the next quarter, billing went to a real owner. Lesson I took: aggressive estimates without spikes are theater.

## Story 3: "Tell me about mentoring"

- **S**: Junior engineer joined my team. First job out of bootcamp.
- **T**: Their tech lead. Get them productive in 3 months.
- **A**: Set up weekly 30-min "free questions" 1:1. Made them lead a deep-dive into one subsystem in month 2 (forced learning). Reviewed every PR carefully for 6 weeks, then loosened up.
- **R**: At month 3, they were owning their first feature end-to-end. At year 1, promoted to mid-level. Still in touch.

## Story 4: "Describe an incident you led the response to"

- **S**: Payments service started returning 500s. 8pm Friday. I was on-call.
- **T**: Restore service ASAP, root cause later.
- **A**: Triaged in #oncall thread. Found the issue was a memory leak introduced by a 3-day-old deploy. Rolled back, service restored in 12 min. Wrote post-mortem the next morning.
- **R**: Customer impact: ~$3K in failed transactions (later refunded). Post-mortem led to two action items: memory ceiling alerting, and canary-based rollouts for the payments service. Both shipped that quarter.

## Story 5: "Describe a technical decision you regret"

- **S**: Architected a microservice split before our team really needed it.
- **T**: Designed the boundaries. Pushed for the split.
- **A**: Three months in, the boundaries didn't match how we actually changed code. Lots of cross-service PRs for what should have been one-line changes. Spent another quarter merging two of the services back.
- **R**: Honest answer: I optimized for "this looks right architecturally" instead of "this matches our team and codebase today". Now my rule of thumb is: don't split a service until you have evidence it's needed (different deploy cadence, different SLO, different language).
