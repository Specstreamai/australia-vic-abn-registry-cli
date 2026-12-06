# Australia Victoria New ABN Companies 2026 CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `au-abn-company-lists` catalog, covering **90,128 verified records** in the full dataset.

* **Full downloadable CSV dataset (90,128 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/au-abn-company-lists/new-abn-companies-victoria-2026](https://specstream.ai/data/au-abn-company-lists/new-abn-companies-victoria-2026)
* **Browse all au abn company lists datasets:** [https://specstream.ai/data/au-abn-company-lists](https://specstream.ai/data/au-abn-company-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Australia Victoria New ABN Companies 2026 CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Entity Name` | Verified field from the live SpecStream au abn company lists dataset |
| `ABN` | Verified field from the live SpecStream au abn company lists dataset |
| `ACN` | Verified field from the live SpecStream au abn company lists dataset |
| `Entity Type` | Verified field from the live SpecStream au abn company lists dataset |
| `ABN Status` | Verified field from the live SpecStream au abn company lists dataset |
| `GST Status` | Verified field from the live SpecStream au abn company lists dataset |
| `State` | Verified field from the live SpecStream au abn company lists dataset |
| `Active Since` | Verified field from the live SpecStream au abn company lists dataset |
| `Trading Name` | Verified field from the live SpecStream au abn company lists dataset |
| `Source` | Verified field from the live SpecStream au abn company lists dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
