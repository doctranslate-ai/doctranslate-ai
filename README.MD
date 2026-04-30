# DocTranslate AI

Browser-first document translation for PDF, DOCX, TXT, and MD.

Website: https://freedoctranslate.com

## What it does

DocTranslate AI is a browser-first document translation tool designed for practical document workflows.

Supported formats:

- PDF
- DOCX
- TXT
- MD

## Format behavior

### PDF

PDF is the only format with the full extended workflow:

- translation
- layout-aware rebuilding
- certification
- later verification on `/verify`

### DOCX, TXT, and MD

These formats are translation-only outputs.

They do not include:

- certification
- verification
- legal validation

## What “certification” means here

On this site, PDF certification means file integrity only.

A certified PDF contains embedded integrity metadata that can later be checked against the file contents.

It does **not** mean:

- notarization
- sworn translation
- authorship verification
- source authenticity
- legal enforceability

## What “browser-first” means

The workflow starts in the browser.

The document is parsed locally first, and the output is rebuilt locally by format.

Translation still requires extracted text to pass through external services for:

- bot protection
- request handling
- language generation

Because of that, this product should not be described as fully offline.

## Public pages

- Home: https://freedoctranslate.com
- Translate PDF: https://freedoctranslate.com/translate-pdf
- Translate DOCX: https://freedoctranslate.com/translate-docx
- Verify PDF: https://freedoctranslate.com/verify
- How it works: https://freedoctranslate.com/how-it-works
- Privacy policy: https://freedoctranslate.com/privacy
- Terms of use: https://freedoctranslate.com/terms

## Repository scope

This repository exists as a public product reference for DocTranslate AI.

It may include public documentation, product information, and support-facing material.

It should not be assumed to contain the production source code of the live service.

## Contact

For public-facing questions about the service:

- Email: rpn_doc@proton.me
- Website: https://freedoctranslate.com
