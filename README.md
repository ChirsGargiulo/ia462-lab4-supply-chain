# IA 462 Lab 4 - Supply Chain Security

## Repository Purpose

This repository was created for IA 462 Lab 4 and demonstrates software supply-chain security practices using GitHub, Docker, Python, SBOM generation, dependency auditing, and GitHub security controls.

## Pinning vs. Floating Dependencies

Application dependencies were pinned using exact versions in requirements.txt and a reproducible requirements.lock file generated with pip-tools. The Docker base image was pinned using a SHA-256 digest rather than a floating image tag. This ensures reproducible builds and reduces supply-chain risk.

## GitHub Dependency Security Tools

The repository uses GitHub Dependency Graph, Dependabot Alerts, Dependabot Security Updates, Secret Scanning, and Push Protection. These controls provide visibility into project dependencies and help identify vulnerable packages.

## Dependency Confusion & Supply Chain Attacks

Dependency pinning and automated dependency review reduce the risk of dependency confusion attacks and malicious package substitution. Dependabot continuously monitors dependency health and security advisories.

## Securing Dependencies in GitHub Actions

GitHub Actions were pinned to specific commit SHAs instead of floating version tags. This reduces the risk of compromised third-party workflows and improves build integrity.

## Software Bill of Materials (SBOM)

SBOMs were generated using Syft in SPDX and CycloneDX formats. These files provide a complete inventory of software components used within the application and container image.

## Integrating Dependency Scanning into CI/CD

The CI/CD pipeline automatically performs Docker image builds, dependency auditing, vulnerability scanning, and SBOM generation. Security checks are integrated directly into the development workflow.

## GitHub's Dependency Review Action

Dependency Review evaluates dependency changes within pull requests and helps prevent vulnerable packages from being introduced into the main branch.

## Vulnerable Dependency Demonstration

A test pull request intentionally downgraded Flask and Werkzeug to vulnerable versions. GitHub Dependency Review and pip-audit detected the vulnerable dependencies and prevented the changes from being merged into the protected main branch.

## How to Reproduce the Vulnerable PR Demo

1. Create a feature branch.
2. Downgrade Flask and Werkzeug to vulnerable versions.
3. Regenerate requirements.lock.
4. Push the branch and create a pull request.
5. Observe Dependency Review and pip-audit failures.
6. Close the pull request without merging.