# BDR Research Agent

Type a company name. Get back a one-page, sourced account brief and a draft first email.

I built this to cut the research a business development rep does before reaching out to a company: what it does, what AI it already uses, where Claude could fit, who to approach, and what to ask. It uses the Claude API with the web search tool, written in Python.

## What you get

A Markdown brief with seven sections:

1. What the company does and what it has announced recently
2. AI it already uses, including other vendors
3. Three Claude use cases (team, problem, product), each labelled as a hypothesis
4. Roles to approach (job titles; a named person only if a public source shows them in that role, with the source date)
5. Five discovery questions
6. A first email under 100 words, plain and specific
7. A qualification view: what is confirmed, what is assumed, what is still unknown

Every factual claim carries a source link. If the agent cannot find something, it writes "not found" instead of guessing.

## Design choices

- **Sources on every claim.** A rep should be able to click through and check anything before using it.
- **"Not found" is an allowed answer.** An invented fact in an outreach email costs more than a gap.
- **Hypotheses are labelled.** Use cases are suggestions to test in discovery, not claims about what the company needs.
- **Inference is flagged.** If the agent infers something (for example a likely cloud vendor from a job listing), it says so and names the weaker source.
- **It only drafts.** A human checks the facts, edits the email and decides whether to send it.

## Setup

Requires Python 3.9 or newer and an Anthropic API key with credit.

```
pip install anthropic
export ANTHROPIC_API_KEY="your-key-here"
```

## Run

```
python bdr_agent.py "Irish Life"
```

The brief is saved as `brief_<company>.md` in the same folder.

## Limitations

- Web search results vary between runs, so two runs on the same company can differ.
- Named people are only included when a public source shows them in the role, and those sources can be out of date. Check the date.
- It reads public web pages only. It has no access to a CRM or to private data.
- The quality of the brief depends on how much public information exists about the company. Small or private companies will have more "not found".

## Security

Never commit your API key. Keep it in an environment variable or a `.env` file that is listed in `.gitignore`.
