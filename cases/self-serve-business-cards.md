# Self-Serve for the Repeat Work

**Client:** the same in-house brand team as [From Backlog to One Front Door](brand-intake.md) (name withheld)
**Stack:** Claude artifact, Notion, Slack
**Deck:** [PDF](../assets/pdf/Self_Serve_for_the_Repeat_Work.pdf)

## The problem

Part of my brief was to find the work that didn't need a designer. Every business card was a ticket: same layout, same fonts, same print specs, only the name, title and phone changed. Each one still waited in the design queue for days for a few minutes of work.

## Why business cards came first

Fixed layout and variable text, low risk once the template is locked, small enough to ship fast, and a clear finish line: a print-ready file and an order placed. The first proof that self-serve could work, and the template for the next ones.

## What I built

A self-serve tool anyone in the company can use in a few minutes:

1. **Form** with name, title, phone, team, card version and back colour from the brand's own variants
2. **Self-check:** six automatic checks plus three only the person can confirm, before the download unlocks
3. **Exact preview** drawn from the same code as the print file
4. **Print-ready PDF**, vector, with bleed
5. **Vendor guide** with the exact settings and the two traps people always fall into
6. **Company card checkout**, each person on their own vendor account
7. **Auto-reply** on new business card tickets, with the steps and a how-to video

Decisions made with the team: no approval step (the locked template is the safety), no shared vendor account, no QR code.

## Results

- Before: every card was a ticket, done by a designer by hand
- After launch, the first requester ordered her own cards; the designer's feedback was that the tool was "super easy" to use
- The next request, which needed a non-Latin script, went to the self-serve tool instead of the design queue
- The team moved the template into the company's internal self-serve studio, built from my code, and the same pattern is moving to other repeat formats

Spec: [self-serve print asset generator](https://github.com/nathalyasantiago/claude-ops-toolkit/blob/main/artifacts/self-serve-print-asset-generator.md)
