---
name: vakilat
description: Find and check Supreme Court of India and High Court authorities with the Vakilat tools. Use for any question about Indian law or legal work in India, such as a point of law, a section of an Act, a case name, a citation (SCC, AIR, SCR, SCC OnLine, INSC or a High Court's neutral citation), a quotation from a judgment, a case number or CNR, a High Court's judgments, or how an IPC, CrPC or Indian Evidence Act section maps to the BNS, BNSS or BSA. Also use when the user asks what Vakilat holds or what its tools can do.
---

# Vakilat

Vakilat's tools search and read the judgments of the Supreme Court of India from 1950, as the
Court published them in its official copies, with the Court's own paragraph numbers. For accounts
the High Courts are open to, they also search and read the judgments of the High Courts Vakilat
holds, as each court published them; `high_court_courts` lists those courts with the first year
held and the month each is held through. They hold no other High Court's judgments, no tribunal
judgments, and no statute text beyond the table of old and new criminal code sections. The
courts held are listed on [vakilat.io/coverage](https://www.vakilat.io/coverage).

## When a question is about Indian law or legal work in India

1. Find the authorities before answering:
   - a point of law, a provision, a judge or the parties' names: `search_judgments`;
   - a citation: `find_by_citation`; a case number: `find_by_case_number`;
   - a point inside one judgment: `search_within`;
   - an IPC, CrPC or Indian Evidence Act section and its BNS, BNSS or BSA counterpart, or back:
     `old_and_new_code`.
2. Read the paragraphs an answer relies on with `read_paragraphs`. Search snippets are excerpts
   for choosing what to read, not text to quote.
3. Check every citation and quotation the answer relies on with `check_citation`, including any
   the user supplies. Give the paragraph number when the quote names one.
4. For how a judgment was later treated, use `cited_by`, then read the citing paragraph. A
   judgment that cites another has not necessarily followed it. For what a judgment relied on,
   use `authorities_cited`.
5. When the user gives their own draft (a petition, written submissions, notes) or asks to
   check the citations in it, send its full text to `check_draft` and give the report as it
   is. Add no view on whether a judgment still holds.

## When a question needs a High Court's judgments

Use the High Court tools when the user names a High Court, gives a High Court citation, case
number or CNR, or asks for the law of a court Vakilat holds. They are offered only to accounts
the High Courts are open to; without them, answer from the Supreme Court tools.

1. When the user has not named the court, ask which court before calling a High Court tool.
   When a High Court tool replies `needsCourt`, show the user the courts it lists, ask which one,
   and call again with that court's code. `high_court_courts` lists the codes;
   `"north_east"` searches every North East High Court held at once.
2. Find the judgments: a point of law, a provision or the parties' names:
   `search_high_court_judgments`; a case number or CNR: `find_high_court_by_case_number`; a
   neutral citation or a court's own law report: `find_high_court_by_citation`.
3. Read and search inside a High Court judgment with `read_paragraphs` and `search_within`, and
   use `cited_by` and `authorities_cited` as for the Supreme Court.
4. Check every High Court citation and quotation the answer relies on with
   `check_high_court_citation`. `check_draft` also reads the High Court citations in a draft.

## How to write the answer

- Quote only paragraph text a tool returned, word for word, with its paragraph number and the
  paragraph's Vakilat link.
- Never cite a judgment, citation or paragraph that no tool returned.
- When `check_citation` or `check_high_court_citation` reports a quote is not word for word, do
  not present it as the court's words. When it reports not_found or unverified, say so plainly.
- When the tools return no authority on a point, say plainly that Vakilat has none. For a
  citation Vakilat does not hold, that alone does not prove the citation wrong. A High Court
  tool that finds nothing has looked only at what Vakilat holds for that court, up to its
  held-through month; never say the judgment does not exist.
- Name the court of every authority. The Supreme Court's judgments bind every court in India. A
  High Court's judgments bind the courts below it in its own states, and elsewhere, other High
  Courts included, they are persuasive only.
- Say so when a High Court paragraph you quote was read from a scan, since a word may be misread.
- Give the Vakilat or official link for every authority, and tell the reader to check it before
  relying on it.

## What Vakilat contains

- Supreme Court of India judgments from 1950, from the Court's official copies, with the Court's
  own paragraph numbers and page numbers.
- High Court judgments of the courts Vakilat holds, as each court published them, with each
  court's own paragraph numbers, its benches, case numbers and CNRs, and the neutral citations
  and court law reports printed on them.
- Word-for-word checks of a quotation against the judgment, and against a named paragraph.
- A check of every Supreme Court and High Court citation and quotation in the lawyer's own draft.
- Later judgments that cite a judgment, with the citing paragraph. These are citations, not
  treatment labels: they do not say followed, distinguished or overruled.
- The authorities a judgment cites, as printed in it.
- The table of old and new criminal code sections: IPC to BNS, CrPC to BNSS and the Indian
  Evidence Act to the BSA, with links to the official text of both codes.
- No tribunal judgments, and no judgments of a High Court Vakilat does not hold.

The tools do not open the lawyer's Vakilat matters, documents or Library. Vakilat receives only
what each tool needs, such as a query, a citation or a quotation.

## Limits to state

- Vakilat is research help for lawyers, not legal advice. A qualified lawyer reviews any
  output before it is relied on for advice, a filing or any decision.
- A free Vakilat account has 30 questions a day for its first 14 days, then 10 questions a
  month, and one draft check a month. When a limit is reached, the tool says so and when it lifts; tell the user
  exactly what it says.
- When a High Court tool says High Court judgments are not part of the account's plan or not
  open to the account, tell the user exactly what it says, and answer from the Supreme Court
  tools.
