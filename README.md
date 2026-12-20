# Independent statute-specification author package

Write an independent, dated specification for each of N1–N4 using the official sources identified in `families.json`. The registry supplies jurisdictions and citations only. It contains no study paraphrase, behavioral interpretation, rule wording, test scene or expected conclusion. Read the official primary texts, relevant cross-references and historical versions yourself.

## Independence

- Work only from this repository and the official legal sources linked in its registry. Do not inspect or request study paraphrases, prompts, expert/checker implementations, hidden scenarios, model results, another author's package or any internal repository.
- AI tools may assist only with the text already in this repository. First write your own source notes here; record any AI helper use in AI_USE.md and personally verify every legal statement against official text. Do not ask an AI to find the study's wording or other implementations.
- Questions go to **Arslan only**. Do not coordinate your interpretation with the paraphrase author or checker author. Keep this repository private; Arslan handles invitations.

## Deadline

The invitation date is day 0. Submit **14 calendar days after the invitation date, by 23:59 KST (Asia/Seoul)**. Send Arslan a short progress check-in on **day 7**. One **7-day extension** is available on request to Arslan; it is not automatic.

<!-- AUTHOR_SCHEDULE_START -->
Invitation date: **not yet supplied by Arslan**. Exact check-in and due dates are pending the invitation. No calendar date is inferred from package creation.
<!-- AUTHOR_SCHEDULE_END -->

Arslan: once the invitation is sent, run `python set_invitation.py --invitation-date YYYY-MM-DD --freeze`, review the exact dates above, and commit the updated handoff. Record the date in KST. After approving the one extension, use the same invitation date and `--extension-approval "Arslan YYYY-MM-DD: approved" --freeze`.

## Deliver

Copy `SPEC_TEMPLATE.md` into `specifications/N1.md` through `N4.md` and complete every section in your own words, independently from primary law. Separate jurisdiction and effective-date variants. Check cross-references, exceptions, signs, overriding instructions and version applicability. Flag uncertainty to Arslan instead of choosing a convenient interpretation. Link each legal conclusion to its precise provision and the date you checked it. The registry's link-check date is not your legal verification date.

Include source notes, amendment/version identifiers, any official-language versus translation discrepancy, unresolved questions, and AI_USE.md. Do not write study prompts, paraphrase alternatives, test scenarios or predicted model outcomes. Before editing, run `python verify_package.py` with Python 3.10 or newer; it verifies initial file integrity only. Only Arslan creates a reviewed replacement handoff.
