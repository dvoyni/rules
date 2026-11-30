# General rules

## Naming

- Identifiers are full words: `shippingAddress`, not `shipAddr`. A standard short form used widely across programming counts as a word: `ID`, `Ack`, `Cfg`, `Ctor`, `Dtor` and the like, as in `orderID` and `AckDelivery`.
- A type name is not a bare plural: `catalog`, not `products`. A collection may end in a plural noun after a qualifier, read as a compact list: `ReturnedBooks` for `ReturnedBookList`, not `Books`.
- A type that is one thing whose own name is plural, not a collection of the parts its name counts, keeps that name, which narrows the bare-plural rule above: a conference's printed `Proceedings`, one bound volume, stays `Proceedings`, while a list of its talks is a `talkList`, not `talks`.
- A name says what the thing is, holds or counts, not how it is built or a bare word near it: `nextInvoiceNumber`, `idleWorkers`, `pendingRefundCount`, `priceTable`, not `next`, `idle`, `pending`, `chunks`.
- A function or method name starts with a verb, and names what it acts on when more than one thing could take the same verb: `GrantEditAccess`, not `Editable`. A getter is the exception, named for what it answers: `Total()`, `Line(number)`.
- A new name doesn't reuse a term the project already gives another meaning: the scheduler's list of waiting jobs is a `Backlog`, not a `Queue`, which names the message queue.
- A type for one kind among several of the same thing carries that thing's noun, and a term a spec hands over is checked against what else the project calls by it: the warehouse's return shipment is `ReturnShipment`, beside `OutboundShipment`, not `Return`, which already names a customer's return request.
- A new method takes its name from its neighbours in the same API, not from another library's term: `SetFontSize` beside `SetFont` and `SetFontColor`, not `ScaleText` after another toolkit's `tk_scale_text`.
- A conversion is no getter: a function that builds one type's value from another's starts with a verb, `makeShippingLabel`, not `shippingLabel`, and neighbours that break a rule set no precedent for new code.
- A name a spec or design sketch gives still follows the naming rules when it is built: a function that only makes a scheduled job is `billing.MakeNightlyJob`, a constructor, not the sketch's `billing.Run`, which runs nothing.
- A name is understood from the code alone, in the project's own words, without reading the glossary or the name's own comment: a glossary entry defines a term, and a comment says more about a thing, but neither excuses a name that needs one, such as a metaphor the reader has to decode. A parcel's per-label data in a label printer's buffer is `LabelData`, not a `Slip` the glossary explains, and each courier's queue of parcels is a `parcelQueue`, not a `chute` whose comment says it is one.
- A name the user gives is built as given, even where another reads better; a doubt about it goes in the reply, not into the code: asked to call the courier's queue `PendingParcels`, the type is `PendingParcels`, with a note that it holds more than parcels.

## Code

- A precondition a doc comment states is checked in code wherever the code can check it, with a panic or error that names the broken condition, not left to the comment: `Server.AddRoute` says "before Listen", so it panics after `Listen`.
- A doc comment says what an API does in general, and names the caller that motivated it only as an example: `Cache.Freeze` "holds every writer off while the caller reads", and the nightly backup is one such caller, not "Freeze is for the backup".
- A code generator emits only what follows from its input; code that is the same whatever the input is written by hand, in a package of its own, and a check that must cover it, such as a schema hash, reads its source: the varint encoder is `varint`, written by hand, not emitted from templates into the generated `messages` package.

## Work

- Implement exactly what was asked. Anything beyond it is offered, not done.
- A question gets a direct answer. Change code only when asked to.
- A pull request is opened only after the user has approved its text: title and description, shown in full first.
- Commit messages and pull request descriptions carry no Claude attribution: no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code" line.
- A pull request stacked on another not yet merged is opened as a draft, and leaves draft once its base merges.
- A ticket's size budget, such as about 200 changed lines, is a recommendation: a feature that needs more may take more, but tickets are kept as granular as the work allows.
- A context's glossary is written while its design is mapped, even before its module exists: create `<module>/CONTEXT.md` and its line in `CONTEXT-MAP.md` as soon as a term is settled.
- A check the user performs by hand is given as numbered steps, each saying what to do and what should appear, and whatever it opens waits long enough to read them first: "1. Open the settings page. 2. Switch the language to French: the File menu should read `Fichier`", with the page opening 20 seconds later.

## Potential rules

- [1] A term may be reused in another module when it means literally the same thing there: the mail server's `delivery` module and its `archive` module each call the task that empties their waiting messages a `Drain`, rather than one of them being renamed `EmptyArchive`. It narrows "A new name doesn't reuse a term the project already gives another meaning".
- [1] Work ruled out of an effort's scope is detached from it and left open, not closed: unparent the ticket from the map and keep it for later.
- [4] An exclusion covers only the kind of thing the user named; when it lands on a list that mixes kinds, split the list and say back which part goes: "no metrics in v1" for a crash report's fields moved out the CPU and memory figures, not the build number or the stack trace.
