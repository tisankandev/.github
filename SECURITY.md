# Security policy

## Reporting a vulnerability

**Please do not open a public issue.**

Email [hello@tisankan.dev](mailto:hello@tisankan.dev) with:

- The package and version
- What an attacker can do
- Steps to reproduce it
- Anything you have already tried

You will get an acknowledgement within 72 hours. If the report is valid, you
will get an estimate for the fix and credit in the release notes unless you ask
otherwise.

## Scope

In scope: anything that lets an attacker run code, read data they should not,
or bypass a check the package documents as a guarantee.

Out of scope: vulnerabilities in transitive dependencies that are already
public and already have an advisory. Report those upstream, though telling us
is still appreciated so we can pin or replace.

## For the security packages specifically

`vetdeps` and `capdrift` make explicit promises about never executing untrusted
package code. **A way to make either of them run code from a package they are
analysing is the most serious class of bug in these projects**, and is treated
as critical regardless of how hard it is to reach. Say so in the subject line
and it will jump the queue.

Both enforce that promise with a test rather than an assertion: a fixture that
writes a marker file when executed is analysed on every CI run, and the marker
never appears.

## Supported versions

The latest published version of each package receives security fixes. Given
that most of these are pre-1.0 or early 1.x, please upgrade rather than
expecting backports.
