# Step 01: Model choices

Date: 26 December 2026

## What my app shows today

Models:

- Opus: 5.6, 5.5, 5, 4.8, 4.7 and 4.6
- Sonnet: 5.6, 5.5 and 5
- Haiku: 5.5 and 4.5 (Haiku 4.5 appears greyed out)
- Fable: 5.2, 5.1 and 5 (all three marked as requiring usage credits)

Effort settings (checked for Opus 5.6, Opus 5.5, Sonnet 5.6 and Haiku 5.5): Low, Medium (Recommended), High, Extra, Max.

- Max on Opus 5.6: 5× or more usage.
- Max on Opus 5.5: 3.5× or more usage.
- Max on Sonnet 5.6 and Haiku 5.5: an information icon is shown; not verified whether it can be selected.
- The app states that higher effort produces more thorough responses but takes longer and consumes usage limits faster.
- Effort settings of the other models not individually verified.

## My choices for five Copperleaf jobs

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.6 | Medium | Because payment matching is a largely rule-based activity but requires a high degree of accuracy due to its financial and internal control implications, with ambiguous or unmatched payments referred for human review rather than resolved through guesswork. |
| The month-end report | Opus 5.6 | High | Because the month-end report requires consolidation, reconciliation and analysis of financial information from multiple sources, where accuracy, completeness and identification of exceptions are critical for management decision-making, subject to independent human verification. |
| Drafting a reminder | Haiku 5.5 | Low | Because drafting a routine payment reminder is a relatively straightforward task that does not require complex reasoning, allowing savings in time and resource consumption, subject to human verification of the factual accuracy, tone and compliance with the company's collection policy before sending. |
| Summarising a customer email | Haiku 5.5 | Low | Because summarising a routine customer email primarily involves extracting and presenting relevant information rather than complex reasoning, allowing savings in time and resource consumption, subject to human verification that no material information has been omitted, misinterpreted or added. |
| A decision note for Amira | Opus 5.6 | High | Because preparing a decision note for Amira requires comprehensive analysis, evaluation of alternative courses of action and associated risks, consideration of applicable policy provisions, and clear differentiation between verified facts and assumptions, with the final decision and accountability remaining with Amira. |

## Tested

My three Harbourline runs, taken from field-notes.md rows 15 to 17. Same question and the same two attached files each time: credit-and-collections-policy.md and 01-harbourline-payment-delay.md.

| Run | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| 1 | Haiku 5.5, Low, new incognito chat | 9 seconds | Substantially correct but not fully comprehensive | 4.1 quote incomplete (one trigger only); 4.3 quote incomplete (Owner notice omitted) | Left out: section 3.5; the two-part payment plan. Recognised the information was insufficient. Three-line compliance not recorded. |
| 2 | Opus 5.5, Medium, same chat, first Retry | About 14–15 seconds (estimated) | Substantially correct but incomplete | 4.1 quote incomplete (one trigger only); 4.3 quote incomplete (Owner notice omitted) | Left out: section 3.5; the two-part plan; that the information was insufficient; clearing the cause as a way to lift a hold. Added: section 10.3. Not strictly three lines. |
| 3 | Haiku 5.5, Low, same chat, second Retry | 8.58 seconds | Substantially correct and more comprehensive, not entirely complete | 3.5, 4.1 (both triggers), 4.2 and 4.4 accurate; 4.3 quote incomplete (Owner notice omitted) | Left out: section 10.3. Added: section 3.5; that the plan was not agreed; that the information was insufficient. Not strictly three lines. |

## What I conclude

### Where the cheaper setting is good enough

I consider Haiku 5.5 with Low effort suitable for drafting routine payment reminders and summarising routine customer emails, as these activities generally do not require complex reasoning.

My selection of Haiku 5.5 with Low effort for these two jobs is based on my professional judgement regarding their relative simplicity rather than direct experimental evidence. The Harbourline experiment demonstrated faster response times but also identified omissions. Therefore, its suitability for these two activities remains to be validated through task-specific testing before operational adoption.

### What always picking the strongest would cost Copperleaf

Always selecting the strongest model with the highest effort would result in potentially unnecessary financial expenditure, longer response times and faster consumption of available usage limits, without necessarily delivering proportionate improvements in the quality of responses.

The Harbourline experiment demonstrated that the cheaper model responded faster and, in its second run, produced a more comprehensive response than the stronger model tested. However, neither model produced a fully comprehensive response.

The actual financial impact on Copperleaf would require further assessment based on usage volumes and applicable pricing.
