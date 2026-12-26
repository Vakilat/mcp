# Vakilat for AI

Vakilat's tools let the AI assistant you already use search, read and check the judgments of
the Supreme Court of India and of the High Courts Vakilat holds. The assistant writes the answer;
the tools give it each court's own words, paragraph numbers and links to check them. The courts
held are listed on [vakilat.io/coverage](https://www.vakilat.io/coverage).

This repository holds the Vakilat plugin for Claude: one skill, `skills/vakilat/SKILL.md`, that
tells Claude when and how to use the tools, and Vakilat's remote MCP server,
`https://api.vakilat.io/mcp`, declared in `.claude-plugin/plugin.json`.

## What it contains

- Supreme Court of India judgments from 1950, from the Court's official copies, with the
  Court's own paragraph numbers and page numbers.
- Word-for-word checks of a quotation against a judgment, and against a named paragraph.
- A check of every Supreme Court citation in your own draft: whether each judgment exists,
  whether each quotation is word for word in it and in the paragraph your draft names.
- High Court judgments, as each court published them, for accounts the High Courts are open
  to. Since 21 December 2026 Vakilat holds the Gauhati High Court and the High Courts of
  Manipur, Meghalaya, Sikkim and Tripura, each with its benches, case numbers, CNRs, neutral
  citations and the court's own law report where it has one.
- Word-for-word checks of a quotation against a High Court judgment, and a check of every High
  Court citation in your own draft.
- Later judgments that cite a judgment, with the citing paragraph. These are citations, not
  treatment labels.
- The authorities a judgment cites, as printed in it.
- The table of old and new criminal code sections: IPC to BNS, CrPC to BNSS and the Indian
  Evidence Act to the BSA.
- No tribunal judgments, and no judgments of other High Courts yet.

All fifteen tools only read: ten for the Supreme Court and five for the High Courts. None of
them can change anything in your Vakilat account. For accounts the High Courts are open to,
`read_paragraphs`, `search_within`, `cited_by`, `authorities_cited` and `check_draft` also read
High Court judgments.

| Tool | What it does |
| --- | --- |
| `search_judgments` | Searches the judgments for a point of law, a provision, a judge or the parties |
| `find_by_citation` | Finds the judgment an SCC, AIR, SCR, SCC OnLine or INSC citation points to |
| `find_by_case_number` | Finds the judgment for a case number |
| `read_paragraphs` | Reads paragraphs by the Court's own numbers, word for word |
| `search_within` | Finds the paragraphs inside one judgment that discuss a point |
| `cited_by` | Lists later judgments that cite a judgment |
| `authorities_cited` | Lists the authorities a judgment cites |
| `check_citation` | Checks a citation, and whether a quotation is word for word in it |
| `check_draft` | Checks every Supreme Court and High Court citation and quotation in your own draft |
| `old_and_new_code` | Maps an IPC, CrPC or Evidence Act section to the BNS, BNSS or BSA, and back |
| `high_court_courts` | Lists the High Courts Vakilat holds, with their codes, benches and years held |
| `search_high_court_judgments` | Searches one High Court's judgments, or every North East High Court held |
| `find_high_court_by_case_number` | Finds High Court judgments by case number within one court, or by CNR |
| `find_high_court_by_citation` | Finds a High Court judgment by its neutral citation or the court's own law report |
| `check_high_court_citation` | Checks a High Court citation, and whether a quotation is word for word in it |

## Connect

1. Add Vakilat to your assistant: install this plugin, or add `https://api.vakilat.io/mcp` as
   a connector. Step-by-step instructions for Claude, ChatGPT and Microsoft Copilot are on
   [app.vakilat.io/connect](https://app.vakilat.io/connect) once you are signed in. In Claude
   Code, install the plugin with:

   ```
   /plugin install vakilat --marketplace Vakilat/mcp
   ```

2. The assistant opens Vakilat's sign-in page. Sign in with the account you use on
   [app.vakilat.io](https://app.vakilat.io). Without a Vakilat account the add-on offers no
   tools, so create one there first.
3. Ask a question about Indian law. Some to start with:

   - "Which judgment is (2014) 8 SCC 273? Read me paragraph 7."
   - "Find Supreme Court judgments on anticipatory bail after the charge sheet is filed, and
     check each citation before you rely on it."
   - "Is this quotation word for word in Arnesh Kumar v. State of Bihar, paragraph 11: ..."
   - "Check every citation in my draft:" followed by the draft's text.
   - "Which later Supreme Court judgments cite Sushila Aggarwal v. State (NCT of Delhi)?"
   - "What replaced section 438 CrPC, and which judgments discuss section 482 BNSS?"
   - "Find Gauhati High Court judgments on bail under the NDPS Act since 2020."

## Free use and plans

- Free: 30 questions a day for 14 days after you create your Vakilat account, then 10 questions
  a month, which come back on the 1st. A question is every Vakilat tool call made within 10 minutes of
  its first. One draft check a month.
- Vakilat in Claude, Supreme Court: ₹399 + GST a month, on
  [app.vakilat.io/billing](https://app.vakilat.io/billing). Draft checks have no limit.
- High Court judgments: free for every account until 14 January 2027, then in the paid plans
  that include High Courts, listed on [app.vakilat.io/billing](https://app.vakilat.io/billing).
- Every account has a daily safety limit, shown with your use on
  [app.vakilat.io/connect](https://app.vakilat.io/connect). When a limit is reached, the tool
  says so and says when it resets, at midnight India time or on the 1st.

## Data

Your conversation stays with the assistant you use, under your own account with it. Vakilat
receives only what each tool needs, such as a search query, a citation or a quotation, together
with your Vakilat sign-in. `check_draft` receives the draft's text to read its citations;
Vakilat does not keep the text, only a fingerprint of it to count the month's checks. The tools
never open your Vakilat matters, documents or Library. Vakilat records each tool call with the
tool's name, your account, the outcome and the time, not the tool's arguments. The plugin files
themselves send nothing; only the MCP server above is contacted. See the [privacy
notice](https://www.vakilat.io/privacy) and the [terms](https://www.vakilat.io/terms).

## Limits

Vakilat is research help for lawyers, not legal advice. Check every authority before relying
on it; a qualified lawyer reviews any output before it is used for advice, a filing or any
decision.

## Support

Write to hello@vakilat.io, or see [vakilat.io/contact](https://www.vakilat.io/contact). Report
a security issue privately to security@vakilat.io.

## License

The files in this repository are under the MIT License. See [LICENSE](LICENSE.md). The Vakilat
service and its data are covered by the [terms](https://www.vakilat.io/terms).
