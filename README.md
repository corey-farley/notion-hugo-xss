# CVE-2026-XXXXX — Notion-Hugo Stored XSS

Cross-site scripting (XSS) vulnerability in the content sync pipeline in HEIGE-PCloud Notion-Hugo through commit 53c8303 allows remote authenticated users to inject arbitrary web script or HTML via Notion page content

**Product:** Notion-Hugo (HEIGE-PCloud)  
**Affected versions:** All commits through 53c8303  
**Patched version:** None  
**CVSS:** 7.1 (High) — CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:L/A:N  
**CWE:** CWE-79, CWE-116


---
### Details
The application retrieves content from the Notion API and converts it into Markdown and HTML during the content generation pipeline. This process does not perform sufficient sanitization or HTML escaping of user-supplied input, including:

- HTML tags (`<script>`, `<img onerror=...>`)
- Dangerous URL schemes (`javascript:`)
- Event handler attributes (`onerror`, `onclick`)

As a result, attacker-controlled input from Notion can be written directly into generated Markdown files and subsequently rendered as HTML.

The issue is further impacted by the use of Hugo with raw HTML rendering enabled in the build configuration, which allows embedded HTML in generated content to be preserved and executed in the browser.


---
### PoC
**Step 1: Inject malicious content into Notion**
Create or edit a page in the connected Notion database and insert the following payload into the page body:
```
<script>alert('XSS')</script>
```


**Step 2: Sync Notion content locally**
Run the content sync process:
```
npm start
```
This will pull content from Notion and generate corresponding Markdown files in the `content/` directory.


**Step 3: Verify payload in generated Markdown**
Inspect the generated .md file:
```
grep -r "<script>" content/
```
Expected result (payload is not sanitized):
```
└─$ grep -r "<script>" content/
content/...: <script>alert('XSS')</script>
```


**Step 4: Build the static site**
```
hugo -D
```


**Step 5: Verify payload in generated HTML**
```
grep -r "XSS" public/
```
Expected result:
```
└─$ grep -r "XSS" public/
public/.../index.html: <script>alert('XSS')</script>
```
This confirms the payload is preserved through the build process.


**Step 6: Trigger execution in browser**
Start the local server:
```
hugo server -D
```
Finally, navigate to the page containing the injected payload. The injected JavaScript executes in the browser when the page is loaded, confirming a stored cross-site scripting vulnerability.


---
### Root Cause
The vulnerability exists due to improper handling of untrusted content retrieved from the Notion API during the conversion to Markdown.

Notion-Hugo processes Notion data in `notion-to-md.ts` and writes it directly into generated `.md` files without performing HTML sanitization or entity encoding. The `plainText()` helper removes Notion-specific formatting but does not escape HTML-sensitive characters (e.g. `< > " '`).

As a result, HTML payloads injected into Notion content are preserved and written verbatim into the generated Markdown output.

Example:
`File: src/markdown/notion.ts`
```
const title = page.properties.Name ?? page.properties.title;
if (title.type === "title") {
  return plainText(title.title);
}
```

and:
`File: src/markdown/notion-to-md.ts`
```
return md.link(title, embed.url);

const title = embed.caption.length > 0 ? plainText(embed.caption) : embed.url;
```

These values are later rendered by Hugo. Due to the use of raw HTML rendering in the configured build process, the unescaped content produced by the application is preserved and executed in the browser when rendered by Hugo.


---
### Impact
An attacker who can modify Notion content (for example, through shared workspace access or contributor permissions) can inject malicious JavaScript that executes in the browser of any user visiting the generated site.

This may lead to:

- Session hijacking
- Credential theft
- Phishing attacks
- Malicious redirects

This vulnerability affects any deployment of the application that processes Notion content using the default pipeline and serves the generated site to users.

In collaborative Notion workspaces, multiple users may have write access to content while not having access to the deployment or codebase. In such environments, a non-technical contributor can introduce malicious content that executes in the published site without requiring access to the deployment pipeline.


---
### Recommendation
Sanitize and HTML-encode all Notion-sourced content before writing to Markdown or rendering, treating all external input as untrusted.


---
### Timeline
- 03-22-2026: Reported to vendor via GitHub Security Advisory
- 03-23-2026: Vendor disputed vulnerability and closed advisory without remediation - "All content retrieved through Notion API is expected to be trusted." 
- 03-29-2026: CVE requested from MITRE
- MM-DD-YYYY: Public disclosure
