# Stream 4.5.2: guest-comment attribution in audit records

**Status:** Fixed in Stream 4.5.2, released December 22, 2026  
**Severity:** Informational audit-integrity issue  
**Researcher:** Devin McLaughlin (n0de1918)

## What happened

On a WordPress site that lets visitors comment without signing in and requires a name and email address, a visitor could enter the email address of a registered user. WordPress still treated the comment as a guest comment. In Stream 4.5.1, however, the activity log associated that comment with the registered account and its role. A local Highlight alert filtered to that account also matched the guest's comment in our test.

This affected the reliability of an audit trail. The test did **not** show account access, comment approval, data disclosure, or code execution. The visitor needed a public comment form and knowledge of the registered email address.

## How I checked it

The released plugin was tested on an isolated WordPress site with synthetic accounts and comments. WordPress's stored comment author ID was compared with Stream's recorded actor. A comment using the administrator's email remained a guest in WordPress but was attributed to the administrator in Stream 4.5.1. A guest comment using an unmatched email stayed a guest in both records.

After XWP released 4.5.2, the guest tests were repeated against the official release. Stream then recorded both guest comments with actor ID 0 and their submitted guest names. A positive control with a comment explicitly assigned to the administrator still recorded the administrator. The fix ties audit attribution to the user ID WordPress stores on the comment, rather than treating a submitted email address as proof of identity.

## Outcome

The issue was reported privately to XWP on December 10, 2026. XWP confirmed the behavior, released the fix on December 22, and [credited Devin McLaughlin (n0de1918) in its changelog](https://github.com/xwp/stream/blob/master/changelog.md#452---december-22-2026). XWP cleared publication after the release. [Stream 4.5.2 release notes](https://github.com/xwp/stream/releases/tag/v4.5.2) describe the change. No CVE or bounty is claimed.

## Practical lesson

An email address typed into a public form identifies what the visitor **claimed**, not who was authenticated. Security logs and alert rules should use the account ID established by the application and keep unverified form fields as separate context.
