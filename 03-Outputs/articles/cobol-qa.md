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

- **When opening happens**: Only when the `PROCEDURE DIVISION` explicitly executes an `OPEN` statement (such as `OPEN INPUT CUST-FILE` and `OPEN OUTPUT RPT-FILE` in `1000-OPEN` on page 34 of *COBOL Fundamentals*). The `FILE-CONTROL` entry in `ENVIRONMENT DIVISION` only declares the mapping; it does not open any file at program startup.
- **About `WS-CUST-STATUS` / `WS-RPT-STATUS`**: They are **not** preconfigured COBOL variables. You define them yourself in `WORKING-STORAGE SECTION` as `PIC XX` and bind them with `FILE STATUS IS ...`. The `FILE STATUS` field is updated after **every** file I/O operation (`OPEN`, `READ`, `WRITE`, `REWRITE`, `DELETE`, `CLOSE`), not only `OPEN`.
- **Sources**:

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=32|COBOL Fundamentals for Legacy Modernization Engineers 2, p.32]]
> > The two-character status field is set after every file operation. Always check it.

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=34|COBOL Fundamentals for Legacy Modernization Engineers 2, p.34]]
> > OPEN INPUT CUST-FILE ... OPEN OUTPUT RPT-FILE.

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=240|Enterprise COBOL for z/OS 6.5 Programming Guide, p.240]]
> > Before you can use WRITE, START, READ, REWRITE, or DELETE statements to process records in a file, you must first open the file with an OPEN statement.
