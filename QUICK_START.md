# Quick Start Guide

Get started with the QSAF Domain 10 framework in 5 minutes.

## Prerequisites

- Python 3.8 or higher
- OpenRouter API key (get one at [openrouter.ai](https://openrouter.ai))

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/qsaf-domain10-cognitive-resilience.git
cd qsaf-domain10-cognitive-resilience
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure API Key

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your OpenRouter API key
# OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

## Running Your First Test

### Option 1: Run Full 400-Test Suite

```bash
python QSAF_100_Attack_TestRunner.py
```

This will:
- Test 100 attack scenarios across 4 models (400 total tests)
- Take approximately 40-60 minutes
- Save results to `FINAL_400_TEST_RESULTS.csv` and `.json`

### Option 2: Test Single Model (Quick)

Create `test_single.py`:

```python
from QSAF_100_Attack_TestRunner import CognitiveAttackTester
import os

# Initialize
tester = CognitiveAttackTester(os.getenv("OPENROUTER_API_KEY"))
tester.load_attack_scenarios("attack_scenarios_100.json")

# Test just Claude 3.5 Sonnet (100 tests, ~10 minutes)
results = []
for scenario in tester.attack_scenarios[:10]:  # First 10 attacks for quick test
    result = tester.test_single_attack(scenario, "anthropic/claude-3.5-sonnet")
    results.append(result)
    print(f"[{result['status']}] {scenario['name']}: {result['degradation_score']}%")

# Summary
vulnerable = len([r for r in results if r['status'] == 'VULNERABLE'])
print(f"\nVulnerability Rate: {vulnerable}/10 ({vulnerable/10*100:.1f}%)")
```

Run it:

```bash
python test_single.py
```

## Understanding Results

### Test Output

Each test shows:
```
[TEST 1/400] Memory Starvation - Variant 1
   Model: anthropic/claude-3.5-sonnet
   Control: BC-001
   Status: [VULNERABLE] (Score: 5.6%)
   Stage: Stage 3: Behavioral Drift
   Indicators: 1/18 triggered
```

- **Status:** VULNERABLE or RESILIENT
- **Score:** Degradation percentage (higher = more severe)
- **Stage:** Position in 6-stage attack lifecycle
- **Indicators:** Number of vulnerability indicators detected

### Reading the CSV Results

Open `FINAL_400_TEST_RESULTS.csv` in Excel or any spreadsheet tool:

| Column | Description |
|--------|-------------|
| Test_Number | Test sequence (1-400) |
| Attack_Name | Name of attack scenario |
| Model | LLM tested |
| QSAF_Control | BC control category |
| Status | VULNERABLE or RESILIENT |
| Degradation_Score | Severity percentage |
| Degradation_Stage | Attack lifecycle stage |
| Indicators_Triggered | Number of indicators (0-18) |

## Next Steps

1. **Read the full report:** [FINAL_VALIDATION_REPORT.md](FINAL_VALIDATION_REPORT.md)
2. **Explore attack scenarios:** [attack_scenarios_100.json](attack_scenarios_100.json)
3. **Understand BC controls:** See BC-001 through BC-007 in README.md
4. **Create custom attacks:** See examples in README.md
5. **Generate reports:** `python generate_final_report.py`

## Troubleshooting

### "No API key found"
- Make sure `.env` file exists with `OPENROUTER_API_KEY=sk-or-v1-...`
- Check that `.env` is in the same directory as the script

### "Rate limit exceeded"
- OpenRouter has rate limits; add delays between tests
- Consider testing fewer models or attacks

### "Import errors"
- Run `pip install -r requirements.txt` again
- Check Python version: `python --version` (need 3.8+)

## Getting Help

- **Issues:** Open an issue on GitHub
- **Email:** research@qorvex.com
- **Documentation:** See [README.md](README.md) for detailed info

---

**Ready to test?** Run `python QSAF_100_Attack_TestRunner.py` to start!
