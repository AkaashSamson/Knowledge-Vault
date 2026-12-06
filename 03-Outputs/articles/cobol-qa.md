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


---

## Q: How does `EXEC SQL` COBOL code interact with an actual SQL database, where is the database located/configured, and is `EXEC SQL` just an abstraction converted into native COBOL?

- **How COBOL knows where the database is (no connection string in code)**:
  The COBOL source contains no database host, path, or connection string. Instead, connection happens in two external stages:
  1. **Compile/Precompile + Bind**: The Db2 precompiler or integrated Db2 coprocessor (`SQL` compiler option) extracts SQL statements into a **DBRM** (Database Request Module, written to `DBRMLIB DD`). The Db2 **bind** process binds that DBRM into a package on the target Db2 database subsystem.
  2. **Runtime attachment**: At runtime on z/OS, the execution environment (such as JCL running under TSO batch `DSN` via `IKJEFT01`, CICS, or IMS) attaches the program to the Db2 subsystem—COBOL itself never specifies the DB location.

- **Yes, `EXEC SQL` is an abstraction compiled down to native COBOL calls**:
  The COBOL compiler does not execute SQL directly. Either the standalone Db2 precompiler converts `EXEC SQL ... END-EXEC` into COBOL statements, or (recommended) the integrated **Db2 coprocessor** intercepts everything between `EXEC SQL` and `END-EXEC` and tells the compiler which **native COBOL statements** to generate (calling the Db2 runtime and populating `SQLCA`/`SQLCODE`).

- **Exact Code & Proof**:

```cobol
           MOVE 1001 TO WS-CUST-ID
           EXEC SQL
               SELECT CUST_NAME, BALANCE, EMAIL
                 INTO :WS-CUST-NAME, :WS-BALANCE, :WS-EMAIL :WS-EMAIL-IND
                 FROM CUSTOMER
                WHERE CUST_ID = :WS-CUST-ID
           END-EXEC
           EVALUATE SQLCODE
               WHEN 0     PERFORM 2100-FOUND
               WHEN 100   PERFORM 2200-NOT-FOUND
               WHEN OTHER PERFORM 9999-SQL-ERROR
           END-EVALUATE

           EXEC SQL
               UPDATE CUSTOMER
                  SET BALANCE = BALANCE + :WS-AMOUNT
                WHERE CUST_ID = :WS-CUST-ID
           END-EXEC
```

**How this code proves it**:
1. **No DB location in code**: `FROM CUSTOMER` and `UPDATE CUSTOMER` name only the logical table—there is no `ASSIGN TO` path, URL, or DSN. That proves DB location and routing live outside the source (in the DBRM/bind package and runtime `DSN`/subsystem).
2. **Host-variable bridge (`:WS-...`)**: Variables like `:WS-CUST-ID`, `:WS-CUST-NAME`, and `:WS-EMAIL-IND` are ordinary `WORKING-STORAGE` fields (p. 40) prefixed with `:` inside `EXEC SQL`. The precompiler/coprocessor translates them into arguments passed to native COBOL runtime calls.
3. **Status returned via `SQLCA` (`SQLCODE`)**: Immediately after `END-EXEC`, the program runs plain COBOL `EVALUATE SQLCODE` (no `EXEC SQL`). This proves the generated native COBOL calls wrote the Db2 return code into the `SQLCA` copybook (`EXEC SQL INCLUDE SQLCA END-EXEC`) so standard COBOL control flow can branch on it (`0`, `100`, `OTHER`).

- **Sources**:

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=40|COBOL Fundamentals for Legacy Modernization Engineers 2, p.40]]
> > The COBOL compiler does not understand SQL. A precompiler runs first, replaces each EXEC SQL block with calls to the database runtime, and produces plain COBOL. On DB2 the SQL is also bound into a package on the database.

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=42|COBOL Fundamentals for Legacy Modernization Engineers 2, p.42]]
> > SELECT CUST_NAME, BALANCE, EMAIL INTO :WS-CUST-NAME, :WS-BALANCE, :WS-EMAIL :WS-EMAIL-IND FROM CUSTOMER WHERE CUST_ID = :WS-CUST-ID

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=579|Enterprise COBOL for z/OS 6.5 Programming Guide, p.579 (doc p.545)]]
> > All text between EXEC SQL and END-EXEC statements is passed to the coprocessor. The coprocessor takes appropriate actions for the SQL statements and indicates to the compiler which native COBOL statements to generate for them. ... Compiling with the Db2 coprocessor generates a Db2 database request module (DBRM) ... written to the data set that you specified in the DBRMLIB DD statement ... As input to the Db2 bind process, the DBRM data set contains information about the SQL statements and host variables in the program.

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=580|Enterprise COBOL for z/OS 6.5 Programming Guide, p.580 (doc p.546)]]
> > To run a COBOL program that has SQL statements, you can use the separate Db2 precompiler to convert the SQL statements to COBOL statements, and then compile and link the program to create the executable module.

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=583|Enterprise COBOL for z/OS 6.5 Programming Guide, p.583 (doc p.549)]]
> > When Db2 finishes executing an SQL statement, Db2 sends a return code in the SQLCA structure, with one exception, to indicate whether the operation succeeded or failed. ... The exception occurs when a program runs under DSN from one of the alternate entry points of the TSO batch mode module IKJEFT01 (IKJEFT1A or IKJEFT1B).


---

## Q: What is `DBRMLIB DD`? Is it a storage location, a file, or a section in main memory? What is `DD`?

- **What `DD` is**: `DD` (**Data Definition**) is a **JCL** (Job Control Language) statement—not main memory. It acts as a bridge that connects a logical name inside a program or compiler (`ddname`) to a physical z/OS **data set** (file on disk) or output device (`SYSOUT=*`). That is why you see `DD` across all mainframe jobs (such as `SYSPRINT DD`, `SYSIN DD`, `STEPLIB DD`, `CUSTIN DD`).
- **What `DBRMLIB DD` is**: It is a **disk file/data set mapping**, not a section in main memory. Specifically, `DBRMLIB` is the standard ddname used by the COBOL compiler / Db2 coprocessor (or precompiler) to write the generated **DBRM** (Database Request Module—the extracted SQL statements and host-variable metadata) to a partitioned data set on disk so the Db2 bind step can read it later.

- **Exact Code & Proof**:

From *Enterprise COBOL for z/OS 6.5 Programming Guide* (PDF p. 584):
```jcl
//DBRMLIB  DD  DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE),DISP=SHR
//STEPLIB  DD  DSN=DSN910.SDSNLOAD,DISP=SHR
```

From *COBOL Fundamentals for Legacy Modernization Engineers* (p. 45):
```jcl
//STEP01  EXEC PGM=CUSTRPT
//CUSTIN   DD DSN=PROD.CUSTOMER.MASTER,DISP=SHR
//RPTOUT   DD SYSOUT=*
```

**How this code proves it**:
1. **`DBRMLIB` is a disk data set, not memory**: `DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE)` specifies a Data Set Name (`DSN`) and member `(MAINFILE)` on storage with `DISP=SHR`. That proves `DBRMLIB` points to a persistent file/library on disk, not RAM.
2. **`DD` is the generic JCL file-mapping keyword**: In both snippets, `//DBRMLIB DD`, `//STEPLIB DD`, `//CUSTIN DD`, and `//RPTOUT DD` all follow the same pattern (`//<logical-ddname> DD <physical-target>`). This proves `DD` is the general JCL mechanism for wiring any logical name (`DBRMLIB`, `CUSTIN`, etc.) to an actual dataset or output stream.

- **Sources**:

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=330|Enterprise COBOL for z/OS 6.5 Programming Guide, p.330 (doc p.296)]]
> > The database request module (DBRM) is the data set defined in DBRMLIB.

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=584|Enterprise COBOL for z/OS 6.5 Programming Guide, p.584 (doc p.550)]]
> > //DBRMLIB  DD  DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE),DISP=SHR

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > On z/OS the same steps run as a JCL job: compile (IGYCRCTL), link-edit, then an execution step whose DD statements connect the program's file names to datasets.
