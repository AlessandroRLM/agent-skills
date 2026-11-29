# Long documents

Applies to design, architecture and research documents that do not fit in two screens. The model is a book chapter or a whitepaper (see `sources.md`), not a slide deck: the reader follows an argument from the first paragraph to the summary.

## Form

- The title names the central subject of the document. Revise it when the content shifts, because a title written for the first draft stops describing the page.
- Open with one or two paragraphs that state the subject and what the document does, including what it does not do ("compares three alternatives and decides none"). No status banner and no reading-time note.
- Headings are noun phrases that name the content of the section ("Costos comparados"). A question or a teaser as heading ("Lo que nadie cuenta del polling") tells the reader nothing when scanning the outline.
- Develop each section in full sentences. Use subsections when a section covers several items of the same kind, one subsection per item.
- Number figures and tables and cite them from the text ("la Tabla 1", "la Figura 2"), and make the citing sentence say what the reader should take from them. In an annex, prefix the number with the annex letter ("Tabla G.1").
- Close with a summary section that restates the conclusions. A reader who reads only the opening and the summary should get the argument.

## Main page and annexes

The main page carries the argument and stays short enough to read in one sitting: the problem, the options, their costs, the recommendation and what is still unknown. Everything that supports the argument without being part of it goes to an annex page.

Move to an annex:

- Foundations and theory that justify the criteria.
- Detail of an external system or vendor.
- Implementation detail that depends on the option chosen. The test is whether the section would change with the implementation and not with the argument.
- Vocabulary, open questions and sources.

Where a section moved out, leave a short paragraph that states the conclusion or the preference and links the annex, so the main page still reads complete without it.

## Documents that compare alternatives

- Describe the current state first, verified against what is actually running.
- State the principles and derive the criteria from them before presenting any option, so that the criteria do not read as built to fit the preferred one.
- List as alternatives only options that exclude each other. A component that any of the options could go through or adopt later is described separately, because comparing it against them mixes two decisions.
- Give each option the same treatment: what it is, what it solves, what it costs to build, to operate and to extend to one more case. A diagram per option and one table of compared costs let the reader check the comparison.
- Compare criterion by criterion and say where the preferred option loses. A sentence like "the only option that meets all the criteria" hides the trade-off the reader needs.
- Mark the preferred option as a recommendation and give the reason. Words like "agreed", "decided" or "we keep" appear only when a decision is recorded somewhere, and a decision-status table does not belong in a document that decides nothing.
- Write guarantees with their scope: where the guarantee starts, where it ends, and what it depends on beyond that point.
- Cite as precedent only what is deployed and in use. A definition in a repository that never ran is a draft, and calling it evidence misleads the reader about what has been proven.
- End with what is still unknown and who can answer it. A point left open on purpose is stated as open, with what would need to be researched to close it.
