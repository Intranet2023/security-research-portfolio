# Security research — Devin McLaughlin (n0de1918)

I investigate security boundaries in open-source software, WordPress plugins, embedded systems, and hosted products. My work combines source review with controlled reproduction using accounts and systems I own. I report privately, test fixes when releases are available, and publish technical details only after coordinated disclosure.

## Public outcomes

| Product | Publicly verifiable outcome | Research contribution |
| --- | --- | --- |
| [Koko Analytics](https://wordpress.org/plugins/koko-analytics/) | The 2.6.0 changelog credits Devin McLaughlin (n0de1918) for responsible disclosure. | Reported a private-post title/link exposure in the optional public dashboard. Rechecked the reported path in 2.6.0 with synthetic private and public posts. |
| [Live Copy Paste for Elementor](https://wordpress.org/plugins/live-copy-paste/) | The 1.5.15 changelog credits Devin McLaughlin for a security fix. | Reported that a visitor could receive content from a password-protected page through the plugin's Magic Copy feature. Rechecked the reported path after the fix with guest and authorized controls. |
| [Stream](cases/stream-4.5.2-comment-attribution.md) | [XWP’s 4.5.2 changelog](https://github.com/xwp/stream/blob/master/changelog.md#452---december-22-2026) credits Devin McLaughlin (n0de1918) for the fix. | Reported that a guest comment could be attributed to a registered user in Stream’s audit log; retested the released fix with guest and assigned-user controls. |

These are narrow descriptions of the vendor's already public fixes. They are not claims of a new CVE, an unrestricted exploit, or a full audit of either product. More research is in coordinated disclosure and is not listed here yet.

## How I validate a finding

1. Confirm the exact release and the product's reporting rules; check prior advisories and my own submission register for duplicate work.
2. Trace attacker-controlled input through the relevant permission checks to a concrete effect. Record the privileges and configuration required.
3. Reproduce the effect in an isolated lab with synthetic data, then run negative controls and repeat the test.
4. Check the highest plausible impact, including code execution when a reachable execution path exists. Distinguish demonstrated impact from a possible downstream effect.
5. Ask for independent review of the evidence and challenge the severity before a private report.
6. Retest a released fix against the original path and report any limits to the vendor.

I also close leads when the boundary holds, the behavior is intended, or a public issue already covers the same root cause. Those negative results prevent duplicate or inflated reports.

One [bounded SFTPGo 2.8.0 review](reviews/sftpgo-2.8.0-virtual-folders.md) shows a closed lead and its limits.

## Disclosure status

The local research register contains additional reports, fix retests, duplicate decisions, and ongoing investigations. I will add a case study only when the vendor or program's disclosure rules allow it, the affected and fixed versions are checked, and the final text is reviewed. Private tickets, correspondence, proof packages, credentials, and unreleased reproduction steps are excluded from this repository.

For a private security response, use the affected project's official reporting channel. For a research or employment conversation, contact me through my [GitHub profile](https://github.com/Intranet2023).
