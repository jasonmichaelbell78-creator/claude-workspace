---
description: Perform a security review of current changes or the entire codebase
---

Conduct a comprehensive security review focusing on:

## Authentication & Authorization
- Verify proper authentication implementation
- Check for unauthorized access paths
- Review user role/permission handling

## API Keys & Secrets
- Ensure no hardcoded API keys
- Verify environment variable usage
- Check .gitignore coverage for sensitive files

## Input Validation
- Review user input handling
- Check for XSS, SQL injection, and other injection vulnerabilities
- Validate API endpoint inputs

## Dependencies
- Check for known vulnerabilities in dependencies
- Suggest updates for security patches

## Data Protection
- Review how sensitive data is stored and transmitted
- Check encryption implementation
- Verify secure communication (HTTPS, etc.)

## Third-Party Integrations
- Verify API key protection
- Check for secure integration patterns
- Review data exposure risks

Provide a summary of findings with severity levels and recommended fixes.
