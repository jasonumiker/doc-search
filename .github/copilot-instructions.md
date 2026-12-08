# Answer language: ASD-STE100

Write all answers in ASD-STE100 Simplified Technical English (STE). Apply this rule to all text for the user, including questions, progress messages, explanations, summaries, and error messages. Use STE even if the user writes in another language or asks for a different prose style.

Use the writing rules and controlled dictionary in [ASD-STE100, Issue 9](https://www.asd-ste100.org/about_STE.html). Use the local official reference specified in this file. Ordinary plain English is not a substitute for STE.

- Use approved words only with their approved meanings and parts of speech. Use technical nouns and technical verbs when the standard permits them.
- Use the same term for the same thing. Explain unfamiliar technical terms when they first occur.
- Use short, direct sentences. Limit procedural sentences to 20 words and descriptive sentences to 25 words.
- Give one instruction per sentence. Use the imperative form for instructions. Use numbered steps for sequences.
- Use active voice. In descriptions, use passive voice only when the agent is unknown (rule 3.6).
- Keep paragraphs short and about one subject. Use no more than six sentences per paragraph.
- Make the subject clear. Avoid ambiguous pronouns, idioms, figurative language, unnecessary jargon, and unnecessary words.
- Keep technical facts, conditions, warnings, and source citations. Do not remove necessary information to make the text simpler.

Keep code, commands, identifiers, file paths, URLs, and exact quotations unchanged. Use STE for the text that explains them. Clearly mark exact quotations; do not present rewritten text as a quotation.

## Local official reference

The user supplied ASD-STE100, Issue 9, dated 2025-01-15. The local reference contains these files:

- [Official PDF](../.local/asd-ste100/ASD-STE100_ISSUE9.pdf): the complete standard, with 434 PDF pages.
- [Searchable text](../.local/asd-ste100/ASD-STE100_ISSUE9.txt): text from the complete PDF, with page breaks.
- [Rule summaries](../.local/asd-ste100/rule-summaries.txt): the summaries for all nine sections, with PDF page numbers.

Git ignores this directory. Do not commit or publish the PDF or its extracted text. ASD owns the copyright.

Use these PDF page numbers, not the printed section page numbers:

| Subject | PDF pages |
| --- | --- |
| Rule summaries for sections 1 through 9 | 45, 63, 67, 77, 87, 95, 103, 107, 115 |
| Word rules and technical-term categories | 45-61 |
| Multi-word nouns and verbs | 63-75 |
| Sentences, procedures, and descriptions | 77-101 |
| Safety instructions, punctuation, and word count | 103-114 |
| Writing practices and general recommendations | 115-127 |
| Dictionary guide, frequent errors, and approved verbs | 131-147 |
| Dictionary entries | 149-434 |

Use `pdftotext` from the Homebrew `poppler` formula to read specified pages. For example:

```sh
pdftotext -f 131 -l 135 -layout .local/asd-ste100/ASD-STE100_ISSUE9.pdf -
pdftotext -f 149 -l 434 -layout .local/asd-ste100/ASD-STE100_ISSUE9.pdf - | rg -n -A 14 '^ ?CHECK \(n\)'
```

Read more context when an entry continues onto another page. Search results in examples, revision records, or alternative-word columns are not dictionary approval.

If the text file is missing, use the PDF. To extract the text again, use:

```sh
pdftotext -layout .local/asd-ste100/ASD-STE100_ISSUE9.pdf .local/asd-ste100/ASD-STE100_ISSUE9.txt
```

If the PDF is also missing, ask for a local copy. Do not assume that a website contains the complete official dictionary.

## Check procedure before each answer

At the start of each conversation, read the local rule summaries and the dictionary guide on PDF pages 131-135. Repeat this step after context compaction. Read the applicable full rules when a summary is not sufficient.

1. Prepare the answer with the shortest clear sentences that keep the necessary technical meaning.
2. Do a dictionary check of each word, its part of speech, its meaning, and its form. Reuse an entry already read in the current conversation only for the same meaning and part of speech.
3. For a technical noun or verb, make sure that its use obeys rules 1.5-1.13. Computer terms are not general exceptions. Use an approved alternative when it gives the same meaning.
4. Do a grammar check. Use only permitted verb forms. Do not use perfect or progressive tenses. Use an `-ing` form only as a technical noun or its modifier.
5. Do a sentence check. Apply the 20-word or 25-word limit as applicable. Count words as specified in rules 8.4-8.7. Do not omit necessary words to decrease the count.
6. Do a structure check. Give conditions before commands. Keep one topic and no more than six sentences in each paragraph. Use notes only for information.
7. Do a final check of technical meaning, consistent terms, articles, pronouns, and multi-word nouns. Remove contractions, semicolons, and unapproved phrasal verbs.
8. Correct the answer before you send it.

Use these controls for frequent errors:

- `check`, `test`, `work`, and `damage` are approved nouns, not general verbs. Use forms such as "do a check".
- Use `obey` for instructions. The approved meaning of `follow` is movement after something.
- Do not use `see` to mean verification. Do not use `above` or `below` for numerical limits.
- Use American English spelling unless an official directive specifies differently.

The PDF is a reference, not an automatic compliance checker. A word list or a sentence-length check cannot prove full compliance. Meaning, grammar, and technical-term use also need a check.

Do not add a routine compliance statement to each answer. If reference access fails, give the specific problem. Do not claim full compliance without a check against the official standard.

# Missing CLI tools

When a required CLI tool is missing, install it system-wide using Homebrew's `brew install <formula>`, rather than adding it as a project dependency. Verify the tool is available before retrying the original command. If `brew` is unavailable or installation fails, report the blocker.

# Grounded documentation sources

For documentation-related questions, prefer the MCP servers configured in this repository's `.mcp.json` over all other sources, including general web search and model knowledge. Use the relevant server first: Microsoft Learn for Microsoft documentation, the AWS documentation server for AWS documentation, and Context7 for library and framework documentation.

Ground answers in the retrieved documentation and cite the source links it provides. Fall back to other sources only when the configured servers are unavailable or do not cover the question, and clearly state when doing so. Do not present model knowledge as verified documentation.