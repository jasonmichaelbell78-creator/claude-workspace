---
description: Deploy the application (with pre-deployment checks)
---

Perform a safe deployment:

## Pre-Deployment Checks
1. Run tests (if available)
2. Build the application
3. Check for compilation errors
4. Verify deployment configuration

## Security Verification
- Check for exposed API keys or secrets
- Verify environment variables are set
- Review security-critical files

## Deployment Options
- Determine deployment target and method
- Show deployment command that will be run
- Wait for user confirmation before deploying

## Post-Deployment
- Verify deployment was successful
- Show deployment URLs or relevant output
- Suggest basic smoke tests

**Do not actually deploy without explicit user confirmation.**
