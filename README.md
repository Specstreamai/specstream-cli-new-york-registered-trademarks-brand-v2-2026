# New York Registered Trademarks Brand v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Trademark and Brand Registry v2 Directory** (2,726,153 total rows across global trademark and brand portfolio lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "New York Registered Trademarks Brand v2 2026"
```

## Sample Schema

Columns: `trademark`, `owner`, `serial_no`, `entity_type`, `location`, `nice_class`, `status`, `filing_year`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-trademark-brand-v2-lists
* All 16M+ buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
