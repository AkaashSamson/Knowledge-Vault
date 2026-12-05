---
type: article
title: "COBOL Study Q&A"
description: "Concise questions and grounded answers from COBOL reference documents."
tags:
  - "software-engineering"
sources:
  - id: "cobol-fundamentals"
    resource: "/01-Sources/files/COBOL Fundamentals for Legacy Modernization Engineers 2.pdf"
    title: "COBOL Fundamentals for Legacy Modernization Engineers 2"
  - id: "enterprise-cobol-65"
    resource: "/01-Sources/files/Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf"
    title: "Enterprise COBOL for z/OS 6.5 Programming Guide"
generated:
  by: "antigravity/gemini-4-hydrogen"
  at: "2026-12-05T14:16:00Z"
status: draft
promoted_to_wiki: false
---

# COBOL Study Q&A

## Q: In the page 33 `FILE-CONTROL` example (`CUST-FILE`, `RPT-FILE`), when does file opening happen—at application startup, or only when `PROCEDURE DIVISION` runs code on it? Also, are `WS-CUST-STATUS` / `WS-RPT-STATUS` preconfigured variables?

- **When opening happens**: Only when the [[PROCEDURE DIVISION]] explicitly executes an [[OPEN]] statement (such as `OPEN INPUT CUST-FILE` and `OPEN OUTPUT RPT-FILE` in `1000-OPEN` on page 34 of *COBOL Fundamentals*). The [[FILE-CONTROL]] entry in [[ENVIRONMENT DIVISION]] only declares the mapping; it does not open any file at program startup.
- **About `WS-CUST-STATUS` / `WS-RPT-STATUS`**: They are **not** preconfigured [[COBOL]] variables. You define them yourself in [[WORKING-STORAGE SECTION]] as `PIC XX` and bind them with `FILE STATUS IS ...`. The [[FILE STATUS]] field is updated after **every** file I/O operation (`OPEN`, `READ`, `WRITE`, `REWRITE`, `DELETE`, `CLOSE`), not only `OPEN`.
- **Sources**: *COBOL Fundamentals for Legacy Modernization Engineers* (pp. 32–34); *Enterprise COBOL for z/OS 6.5 Programming Guide* (pp. 207, 240).
