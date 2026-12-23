<!-- SES Wiki | scripts/wiki.py | sha256=7d014c19afab4c0a3bcffc0c9805186dec7f4abe75b1fe97436a6b1af9104368 | Contributing.md -->
# Contributing to SES

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Contributing-zh-CN) · [Build the project](https://github.com/W-874/Serial-Experiments-Shell/wiki/Development) · [Tests](https://github.com/W-874/Serial-Experiments-Shell/wiki/Testing) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home)

## Report a problem

Tell us what you did, what you expected and what happened. Include `ses --version`, installation method, compositor version and the smallest configuration that shows the issue. For a missing button, it helps to know which screen you used and whether the corresponding panel opens.

Replace personal data with examples. Review screenshots and logs for account names, paths, wireless names, addresses, secrets, clipboard text, notifications and titles. For a security issue use a private maintainer channel when available. Keep sensitive details out of public issues.

## Propose a change

For a feature, describe the action it supports and show the TOML or command you have in mind. Explain how to turn it off and how it coexists with other desktop tools. Window management, global shortcuts and monitor placement belong to the compositor. For a documentation change, edit [both language versions](https://github.com/W-874/Serial-Experiments-Shell/wiki/Wiki-maintenance) in the repository.

Write a regression test close to the failure. Keep Native and Mock behavior consistent where they share a contract. Use private buses and disposable compositors for device and session tests. Keep pairing, networking and shutdown tests away from your login. Run rustfmt, Clippy with warnings denied and the locked workspace tests for code changes.

## Open a pull request

Keep each [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) focused, with an imperative subject. Separate file moves from logic changes. Include the reproducer, tests, limitations and rollback implications. For UI changes, show matching before and after images and explain visible differences. For performance changes, give both revisions, settings, measurement scope and anonymized raw results.

Contribute only material you can share under [GPL-3.0-or-later](https://github.com/W-874/Serial-Experiments-Shell/blob/main/LICENSE). Cite the origin and permission for each asset or adaptation. Keep original terms and update the [third-party notices](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md).
