# Multi-Format to TOON Converter

A Streamlit application that parses JSON, CSV, Excel, YAML, XML, and TOML into Python data, then encodes it as TOON (Token-Oriented Object Notation). Inspect the parsed data, compare character counts, and download either JSON or TOON.

**Status:** demonstration app. The comparison measures characters in a formatted JSON representation and TOON output. Model token counts, API cost savings, and conversion fidelity are not benchmarked here.

## Run locally

Create and activate a Python virtual environment, then run:

```bash
git clone https://github.com/namashworks/multiformat-toon.git
cd multiformat-toon
python -m pip install -r requirements.txt
python -m streamlit run multi_format_toon_converter.py
```

Open `http://localhost:8501` and select **JSON Sample**, **CSV Sample**, or upload a file. No model API key is required for conversion.

## Input formats

| Format | Extensions | Parser and behavior |
|---|---|---|
| JSON | `.json` | Python `json`; decoded as UTF-8 |
| CSV | `.csv` | pandas; rows become records and column types are inferred |
| Excel | `.xlsx` | pandas with `openpyxl`; the first sheet becomes records |
| YAML | `.yaml`, `.yml` | PyYAML `safe_load` |
| XML | `.xml` | A simplified ElementTree mapping |
| TOML | `.toml` | Python `tomllib`, with `tomli` as a fallback |

The uploader also accepts `.xls`, but the required legacy Excel reader is not in `requirements.txt`. Use `.xlsx` with the supplied dependencies.

## Workflow

1. Upload a supported file or load a sample.
2. Inspect the **Parsed Data (JSON)** tab to check the parser's interpretation.
3. Select indentation, delimiter, and length-marker options. CSV and Excel records can optionally be wrapped under a configurable key such as `data`.
4. Compare character counts and download the `.toon` or `.json` result.

```text
Input file -> Format parser -> Python data -> python-toon -> Download
                                   |
                                   +-> Formatted JSON -> Size comparison
```

## What the metrics mean

The application calculates:

```python
json_str = json.dumps(parsed_data, indent=2)
reduction = 100 * (1 - len(toon_output) / len(json_str))
```

The baseline is formatted JSON generated from the parsed data, not the original CSV, spreadsheet, or other uploaded file. This comparison does not measure file compression, bytes, model tokens, or API costs.

Evaluate token savings with the target model's tokenizer, including a compact JSON baseline, and verify task accuracy before choosing a prompt format. No fixed percentage saving is established by this repository. The UI still contains general token-saving language; only character counts are calculated.

## Conversion limits

- CSV and Excel parsing can infer types and missing values. Identifiers with leading zeros, dates, and missing values need explicit review.
- Excel conversion reads the first sheet's values; workbook formatting and a complete workbook round trip are outside its scope.
- The XML parser is simplified: a text-bearing leaf returns its text before its attributes, and mixed-content tails are not preserved. It is not a lossless XML converter.
- Some parser outputs, such as date objects, may fail during JSON serialization or TOON encoding.
- Conversion runs in memory. The repository does not include large-file benchmarks, automated tests, or round-trip validation.
- Dependencies are unpinned; a tested compatibility matrix and a license file are not included.

## Project files

| File | Purpose |
|---|---|
| [multi_format_toon_converter.py](multi_format_toon_converter.py) | Parsers, Streamlit interface, encoding, and downloads |
| [requirements.txt](requirements.txt) | Python dependencies |
| [readme.md](readme.md) | Setup and project scope |

## Credits and feedback

Built with [Streamlit](https://streamlit.io), pandas, and the [python-toon encoder](https://github.com/xaviviro/python-toon). See the [TOON format project](https://github.com/johannschopplich/toon) for the format specification.

[Report an issue](https://github.com/namashworks/multiformat-toon/issues) with a small non-sensitive input, selected options, and the expected parsed data or output.

Built by [Namash Aggarwal](https://github.com/namashworks).
