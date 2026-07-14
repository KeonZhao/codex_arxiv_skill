# Default Literature Digest Configuration

Use these defaults when the user asks for a starter daily literature digest.

## Schedule And Delivery

- Frequency: daily
- Time: `09:00`
- Timezone: ask the user; if unclear, use the user's local timezone.
- Recipient: ask the user.
- Email connector: Gmail when connected.
- Local archive:
  - `daily-literature-digests/YYYY-MM-DD.md`
  - `daily-literature-digests/YYYY-MM-DD.docx` only when requested
  - `daily-literature-digests/fulltext-inbox/to-download-YYYY-MM-DD.md`
  - `daily-literature-digests/fulltext-summaries/`
  - `daily-literature-digests/data/YYYY-MM-DDTHHMMSSZ.json`
  - `daily-literature-digests/state.json`

## Default Config Shape

```json
{
  "recipient_email": "user@example.com",
  "crossref_mailto": "user@example.com",
  "language": "en-US",
  "timezone": "America/New_York",
  "schedule_time": "09:00",
  "output_dir": "daily-literature-digests",
  "google_sheets_archive": {
    "enabled": true,
    "folder_id": "GOOGLE_DRIVE_FOLDER_ID",
    "spreadsheet_id": "GOOGLE_SHEETS_SPREADSHEET_ID",
    "columns": [
      "title",
      "keywords",
      "published_date",
      "archived_on",
      "source",
      "authors",
      "link",
      "abstract",
      "state_key"
    ],
    "priority_tabs": [
      {
        "sheet_name": "1 Conformal Prediction",
        "keyword_group": "conformal prediction"
      },
      {
        "sheet_name": "2 Reinforcement learning",
        "keyword_group": "reinforcement learning"
      },
      {
        "sheet_name": "3 Calibration and Reliable ML",
        "keyword_group": "calibration and reliable ML"
      },
      {
        "sheet_name": "4 Uncertainty Quantification",
        "keyword_group": "uncertainty quantification"
      }
    ]
  },
  "include_arxiv": true,
  "rows": 20,
  "arxiv_rows": 25,
  "max_papers": 30,
  "keyword_groups": [
    {
      "label": "conformal prediction",
      "terms": [
        "conformal prediction",
        "conformal inference",
        "split conformal prediction",
        "distribution-free prediction intervals"
      ]
    },
    {
      "label": "uncertainty quantification",
      "terms": [
        "uncertainty quantification",
        "predictive uncertainty",
        "uncertainty estimation",
        "epistemic uncertainty",
        "aleatoric uncertainty"
      ]
    },
    {
      "label": "reinforcement learning",
      "terms": [
        "reinforcement learning",
        "deep reinforcement learning",
        "offline reinforcement learning",
        "multi-agent reinforcement learning"
      ]
    },
    {
      "label": "calibration and reliable ML",
      "terms": [
        "model calibration",
        "uncertainty calibration",
        "reliable machine learning",
        "trustworthy machine learning"
      ]
    }
  ]
}
```

## Default Sources

If the user does not customize publishers, omit the `publishers` key and the script will use:

- Elsevier through Crossref member `78`; uses Crossref created-date because some records have future issue dates.
- Springer Nature through Crossref member `297`.
- Wiley through Crossref member `311`.
- Taylor & Francis / Routledge through Crossref member `301`.
- arXiv through `https://export.arxiv.org/api/query`.
- OpenAlex enrichment by DOI when available.

arXiv results must be labeled as preprints.

## Interpretation Rules

- Summarize from title, abstract, keywords, subjects, and metadata only.
- If the abstract is unavailable, include the paper as a title-only candidate when the title or query term matches the user's keywords.
- Clearly state that no abstract/full text was read for title-only candidates.
- Do not infer goal, method, or result without an abstract or explicit full text.
- Create a separate follow-up list for title-only candidates. The user logs in themselves; Codex can then process that explicit batch using the active session or local PDFs.
- Do not auto-login to school libraries or publisher websites.
