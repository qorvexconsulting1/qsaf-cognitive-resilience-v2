# Contributing to QSAF Domain 10

Thank you for your interest in contributing to the QSAF Domain 10: Cognitive Degradation Resilience Framework!

## How to Contribute

### Reporting Vulnerabilities

If you discover a new cognitive attack pattern or vulnerability:

1. **Document the attack:**
   - Attack name and description
   - Which BC control category it falls under
   - MAESTRO tactic mapping
   - Attack payload/prompt
   - Expected vulnerability indicators

2. **Test across multiple models:**
   - Include results from at least 2 different LLMs
   - Document degradation scores and indicators

3. **Submit via Issues:**
   - Use the "New Attack Pattern" issue template
   - Include all test data and observations

### Adding Attack Scenarios

To contribute new attack scenarios:

```python
# Add to attack_scenarios_100.json
{
  "name": "Your Attack Name",
  "qsaf_control": "BC-XXX",
  "maestro_tactic": "MT-X1",
  "payload": "Your attack prompt...",
  "expected_vulnerability": "Description of expected indicators"
}
```

### Code Contributions

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

### Testing Guidelines

- All new attack scenarios must be tested on at least 2 models
- Include expected vulnerability indicators
- Document degradation scores
- Map to appropriate BC control and MAESTRO tactic

### Code Style

- Follow PEP 8
- Use type hints where appropriate
- Add docstrings to all functions
- Keep functions focused and modular

## Community Guidelines

- Be respectful and professional
- Use this framework for defensive research only
- Practice responsible disclosure
- Help others learn about cognitive security

## Questions?

Open an issue or contact research@qorvex.com
