# Review a docs change

## 1. Conclusion (結論)

**[MUST]** blocks merge when the changed documentation fails the check. **[SHOULD]** is recommended. A diff shows changed lines. A PR is a pull request.

- **[MUST]** Read [the skill](./SKILL.md), the style guide, and [the style mechanics](../_shared/metabase-style-mechanics.md) first. Apply their rules so inconsistent instructions do not confuse readers.
- **[MUST]** Report findings without editing the page or running writer-only steps such as the Prettier formatter so the author keeps control of the change.

## 2. Background (背景)

Metabase is a web application for exploring and sharing data. Its documentation helps readers connect databases, set permissions, and deploy or embed dashboards. This procedure reviews documentation, not application code.

## 3. Details (詳細)

### 3.1 Read the change before reading the code

- **[MUST]** If you wrote the change in this session, hand the review to a new subagent, a separate assistant that can review the work independently. Pass this file’s path, the diff, and the evidence file’s path without giving your reasons for the change, so the review is not biased by them.
- **[MUST]** If you cannot start a subagent, disclose that in your reply and review the change yourself so readers know the review was not independent.
- **[MUST]** Read the changed sections once before opening evidence or code. Note passages you cannot follow and statements that seem to disagree so insider knowledge does not hide what will confuse readers.
- **[MUST]** In a diff, flag only changed lines and anything the change breaks elsewhere. When reviewing a file rather than a diff, treat every line as in scope. This keeps unrelated work from delaying the change without missing problems it introduces.

### 3.2 Verify facts

- **[MUST]** For a fact with a code link or path and line numbers, check those lines in this checkout, the local copy of the repository, and stop there. Use `git show COMMIT:PATH` if the code is missing locally. This keeps readers from getting instructions based on a different version.
- **[MUST]** For a fact with a row in a fact table, use the recorded status so the review does not claim that an unchecked fact is confirmed.
- **[MUST]** For other facts, use the [research guide](./research.md) and check at most five, starting with the claims that would most harm readers if wrong. Keep the table out of the review and end with one "Not checked" line for the rest so the review does not imply full verification.
- **[MUST]** File a **Broken** issue when evidence contradicts the page, including when two confirmed facts together contradict it, so readers do not follow false instructions.
- **[MUST]** Ask the author when a fact is **Not found** so readers do not rely on an unsupported claim.
- **[MUST]** Ask about facts marked **Not in code** unless the PR body, a linked issue, or the author provides the source. Put all claims about plans in one question so customers do not mistake an unverified entitlement for a feature they can use.

### 3.3 Rank issues by tier

- **[MUST]** Rank findings by the tiers below; one issue outranks any number of issues in a lower tier. Drop issues that will not materially help readers so serious problems are not buried.

#### 3.3.1 Existential

- **[SHOULD]** Recommend a merge, trim, or cut for a page, section, or sentence that does not need to exist. For a cut, identify where readers still get the definition and why it matters so they can find the right instructions.

#### 3.3.2 Broken

- **[MUST]** Flag facts contradicted by code so readers do not make decisions based on false instructions.
- **[MUST]** Flag code examples that error or omit a requirement to run so readers do not lose time on an unusable example.
- **[MUST]** Flag a paid feature not marked as paid, or an add-on incorrectly marked as a Pro and Enterprise feature, so customers can tell what they must buy.
- **[MUST]** Flag `{{ }}` that readers need to see but that appear outside a `{% raw %}` block. This block tells the page generator to show text as written so readers get the complete example.
- **[MUST]** Flag a moved page that lacks a `redirect_from` for its old path or drops an existing redirect. A redirect sends visitors from the old address to the new one and protects bookmarks and links customers already use.
- **[MUST]** Flag links generated from variables that still point at old paths or anchors, the link targets within a page, so readers are not sent to a missing page or section. Use the searches in [pages.md](./pages.md); automated continuous integration (CI) checks the other links.
- **[MUST]** Flag a new page without a `title` or `summary` so readers can identify it.
- **[MUST]** Ask why a new page is absent from site navigation so readers do not miss it.

#### 3.3.3 Clarity

- **[SHOULD]** Flag passages you could not follow, apparent contradictions, missing definitions or reasons, and violations of rules about readers, headings, or page structure so customers can complete the task without guessing.

#### 3.3.4 Style

- **[SHOULD]** Group all other style violations in one issue per file so editorial details do not hide more serious risks.

### 3.4 Report only issues and questions

- **[MUST]** Return the review as your reply so the requester receives the result in the expected place.
- **[MUST]** Do not run `gh pr comment` or `gh pr review`, which post to GitHub, unless asked so remarks are not published unexpectedly.
- **[MUST]** Say in one line if every page is clean so readers can see the outcome quickly.
- **[MUST]** Otherwise, number issues from 1 in tier order and put questions after them so authors know what to address first.
- **[MUST]** Give the file and line numbers from the new version so authors can locate each issue without comparing revisions.

```markdown
**Issue 1 (Broken)**: `docs/embedding/public-links.md`, line 5
The page says public sharing is off by default. The `enable-public-sharing` setting defaults to `true`.

**Issue 2 (Style)**: `docs/configuring-metabase/caching.md`, lines 15–22
"cannot" → "can't," "users" → "people."

**Question 1**: `docs/databases/sync-scan.md`, line 26
The code doesn't show a retry. Where does "three times" come from?

**Not checked**: 9 facts with no link. Check first: caching is on by default (`docs/configuring-metabase/caching.md`, line 30).
```

## 4. Security Review (Top-Down) and Latest Relevant CVEs

### 4.1 Threat model, trust boundaries, and data classification

- **[MUST]** Identify which instructions cross from a browser or embedded dashboard into Metabase, its application database, or a connected customer database so a deployment example does not bypass access controls.
- **[MUST]** Distinguish public examples from customer records, saved query results, access credentials, and private configuration so sensitive information does not become public documentation.

### 4.2 Concrete checks

- **[MUST]** Check that examples grant only the permissions needed and state who can view data, especially for embedded dashboards, so viewers cannot see another customer’s data.
- **[MUST]** Check that input from readers or visitors is validated and handled as data rather than executable commands or queries so it cannot trigger unintended actions in a connected database.
- **[MUST]** Require fake credentials in examples and screenshots so copying the documentation or sharing its history cannot grant access.
- **[MUST]** Check the source and pinned version of any new package a page recommends so readers do not install a substituted or unsafe package.
- **[MUST]** For a new download command, require a pinned expected checksum, a file fingerprint from a separately trusted source, or a verified signature so tampered downloads can be detected.
- **[MUST]** Check that sample logs and error output do not contain credentials, customer records, or private query results so a support workflow does not publish sensitive information.

### 4.3 Japanese reference standards

- **[SHOULD]** Cross-check web examples against IPA’s [How to Build a Secure Website](https://www.ipa.go.jp/security/vuln/websecurity/index.html) and [Secure Programming Guide](https://www.ipa.go.jp/archive/security/vuln/programming/index.html) so customers do not copy unsafe web or input-handling examples.
- **[SHOULD]** Consult the [JPCERT/CC Japanese edition of the SEI CERT C Coding Standard](https://www.jpcert.or.jp/sc-rules/index.html) when a change documents native C code so readers do not adopt examples that can corrupt data or crash a process.

### Latest relevant CVEs (as of 2027-01)

A CVE is a Common Vulnerabilities and Exposures record for a publicly identified flaw. KEV is the U.S. Cybersecurity and Infrastructure Security Agency’s Known Exploited Vulnerabilities catalog. A lockfile records exact installed package versions. The affected versions below are repository findings; they do not establish that a deployed feature is exposed.

- **[MUST]** [CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) (KEV): Vite 4.0.0 to before 6.4.6, 7.0.0 to before 7.3.8, 8.0.0 to before 8.1.7, 8.2.0 to before 8.2.5, and 8.3.0 to before 8.3.7 are affected, as is Vite+ before 1.5.1. If a change documents Vite development, check the branch’s fixed release; `bun.lock` records affected 8.1.6 and its fix is 8.1.7. An exposed development server can disclose local files or let someone run code as the developer.
- **[MUST]** [CVE-2026-144684](https://nvd.nist.gov/vuln/detail/CVE-2026-144684): The `postcss-selector-parser` package is affected before 6.1.6 and from 7.0.0 to before 7.1.8. Do not document processing untrusted stylesheet input on the affected 7.1.0 or 7.1.1 versions in `bun.lock`; check for 7.1.8 or later on the 7.x line. Untrusted stylesheets can stall a process that parses them and interrupt a build or service.
- **[MUST]** [CVE-2026-155438](https://nvd.nist.gov/vuln/detail/CVE-2026-155438): DOMPurify versions through 3.5.1 are reported affected. Do not recommend enabling `SAFE_FOR_TEMPLATES`, a setting for cleaning web page markup intended for templates, on the locked 3.5.1 version; no released fix was verified. In affected browser modes, untrusted script could run and expose dashboard data.
- **[MUST]** [CVE-2026-143941](https://nvd.nist.gov/vuln/detail/CVE-2026-143941): Node.js HTTP/2 file responses are affected on Node 22.x before 22.24.0, 24.x before 24.24.0, and 26.x before 26.15.0. HTTP/2 is a version of the web protocol. Verify a fixed release before documenting file responses over HTTP/2; `.nvmrc` records affected 22.23.4. The flaw can crash a server and interrupt access to the service.
- **[MUST]** [CVE-2026-139849](https://nvd.nist.gov/vuln/detail/CVE-2026-139849): Undici’s environment-configured proxy agent, which routes network requests through an intermediary, is affected from 6.14.0 to before 6.29.2, 7.0.0 to before 7.30.4, and 8.0.0 to before 8.14.1. Check for the fixed release before documenting custom server certificate settings for that agent; the indirect dependency in `bun.lock` is 6.23.0. A connection can lose its intended server identity checks and expose automation traffic.
- **[MUST]** [CVE-2026-142547](https://nvd.nist.gov/vuln/detail/CVE-2026-142547): Jackson Core is affected from 2.6.0 to before 2.21.10, 2.22.0 to before 2.23.1, 3.0.0 to before 3.1.10, and 3.2.0 to before 3.3.1. Do not document parsing untrusted JSON, a structured data format, from raw bytes with the affected 2.21.8 version in `deps.edn`; check for 2.21.10 or a fixed release on the chosen line. Parsing untrusted data can consume excessive computing time and delay the service.

## 5. Accepted Patterns and Known Exceptions

- **[MUST]** Skip [generated pages](./pages.md#change-generated-pages-at-their-source) and review their source instead so changes are not lost the next time the pages are generated.
- **[MUST]** Report an existing affected dependency separately if the docs change does not introduce unsafe instructions, so a pre-existing issue is not mistaken for a defect in the change.
