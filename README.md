# Singlish to Sinhala Transliteration - Test Automation

Playwright-based automated testing for the Chat Sinhala transliteration function at [pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator).

## Prerequisites

- Python 3.11 or 3.12
- Google Chrome (recommended)

## Installation

**1. Clone the repository**
```
git clone - https://github.com/osanda02/test-automation.git
cd test_automation
```

**2. Install dependencies**
```
python -m pip install -U pip
python -m pip install playwright openpyxl
playwright install
```

## Running the Tests

```
python test_automation.py --excel "Assignment_1_Test_cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

### Command Options

| Option | Default | Description |
|--------|---------|-------------|
| `--excel` | — | Path to the Excel test cases file |
| `--url` | pixelssuite.com/chat-translator | Target URL to test |
| `--wait-ms` | 5000 | Milliseconds to wait for translation output |
| `--type-delay-ms` | 30 | Delay between keystrokes in milliseconds |
| `--slow-mo-ms` | 0 | Slow down browser actions (useful for debugging) |
| `--save-every` | 0 | Save results to Excel after every N tests |
| `--headless` | false | Run browser without UI |
| `--keep-open` | false | Keep browser open after tests complete |

## Project Structure

```
test_automation/
├── test_automation.py         # Main Playwright test script
├── Assignment_1_Test_cases.xlsx  # Test cases and results
├── .gitignore
└── README.md
```

## Excel File Format

The test cases file uses the following columns:

| Column | Description |
|--------|-------------|
| TC ID | Test case ID — `Neg_XXXX` for negative test cases |
| Input length type | `S` (≤30 chars), `M` (31–299 chars), `L` (300–450 chars) |
| Input | Singlish input text |
| Expected output | Expected Sinhala translation |
| Actual output | Auto-filled by the script |
| Status | Auto-filled — `PASS` or `FAIL` |
| Singlish input types covered | Manually filled after review |
| Evidence or rationale | Manually filled after review |

## Test Results

After running the script, reopen the Excel file to review the `Actual output` and `Status` columns which are automatically populated by the automation.
