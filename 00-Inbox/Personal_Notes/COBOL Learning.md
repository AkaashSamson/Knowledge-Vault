### Module 3

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=9&selection=80,0,83,32&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.9]]
> >  77 is a standalone elementary item,
> 
> - what difference is there between level 77 and 01?
> 	- is that 77 can only contain elementary item whereas 01 also permits group item? #doubt 


> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=10&selection=55,23,57,14&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.10]]
> > GnuCOBOL fills such fields with spaces or zeros, which can hide a missing initialization that would fail on the mainframe.
> 
> - one way the behaviour may differ if we use GNU compiler compared to the mainframe systems. 


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=10&selection=0,0,0,21&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.10]]
> > PICTURE (PIC) symbols

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=10&selection=61,0,61,57&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.10]]
> > Move rules depend on the receiving field, not the sender:
> 
> - for alphanumeric/string: the letters to the right are removed. where as for numeric values it's removed from the left. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=10&selection=63,0,74,11&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.10]]
> > Alphanumeric receivers are filled left to right. Short values are padded with spaces on the right; long values are cut off on the right. Numeric receivers are aligned on the decimal point. Short values are padded with zeros on the left; extra digits are cut off on the left, silently.
> 
> #kim 
> - alphanumeric:  cut off on the right.
> - numeric: cut off on the left. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=11&selection=0,0,1,44&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.11]]
> > That silent left truncation is how COBOL programs lose high-order digits, and a modernized version must do exactly the same.
> 
> #kim 

### Module 4

> [!PDF|red] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=11&selection=95,49,96,72&color=red|COBOL Fundamentals for Legacy Modernization Engineers 2, p.11]]
> > floating-point COMP-1 and COMP-2 exist but are rare), and how they are stored (display, binary or packed)
> 
> - what is comp-1 and stuff?
> - what is exactly diff storage types like display and binary or packed?

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=83|Enterprise COBOL for z/OS 6.5 Programming Guide, p.83 (doc p.49)]]
> > You can code up to 18 digits in the PICTURE clause when you compile using the default compiler option ARITH(COMPAT) (referred to as compatibility mode). When you compile using ARITH(EXTEND) (referred to as extended mode), you can code up to 31 digits in the PICTURE clause.
> 
> - we see here 9(5) 9(7) and stuff. is there any limit to it ? can I put 9(100) as a value?? #doubt 
> 	- cobol has 9(18) limit for the standard compiler and 9(31) is the limit for compiler with extend mode. 
> - #kim 

###### since 18 is the limit, so does something like this work: 9(18)V9999..? what is the limit on 9's after V, is it like they all should add up to 18?

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=83|Enterprise COBOL for z/OS 6.5 Programming Guide, p.83 (doc p.49)]]
> > You can code up to 18 digits in the PICTURE clause when you compile using the default compiler option ARITH(COMPAT) (referred to as compatibility mode). When you compile using ARITH(EXTEND) (referred to as extended mode), you can code up to 31 digits in the PICTURE clause.
> 
> - 9(18)v9999 WON'T work as it adds upto 22 digits in total. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=12&selection=48,0,48,73&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.12]]
> > COMP: 1–4 digits = 2 bytes, 5–9 digits = 4 bytes, 10–18 digits = 8 bytes.
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=13&selection=0,0,5,11&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.13]]
> > COMP-3: (number of digits + 1) ÷ 2, rounded up. PIC S9(7)V99 COMP-3 has 9 digits, so 5 bytes.
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=13&selection=19,0,27,30&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.13]]
> > COMP and COMP-5 differ in one detail. COMP is limited to the PIC digits, so PIC 9(4) COMP stops at 9,999. COMP-5 can use the full binary range, so the same field holds up to 65,535. (On IBM compilers the TRUNC option can change the COMP behavior, so check which setting a project uses.)
> 
> #kim 
> - advantage of COMP is basically using lesser memory to store higher numbers.

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=15&selection=16,0,16,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.15]]
> > C
> 
> 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=12&selection=22,33,36,20&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.12]]
> >  In an input file, -123 in a PIC S9(3) field is not the text -123 . It is three bytes with the sign encoded in the last one. You will meet this when preparing test data.
> 
> this is how it's stored in display format. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=12&selection=38,0,38,31&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.12]]
> > USAGE: how the number is stored

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=15&selection=16,0,16,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.15]]
> > Check yourself
> 
> my answers:
> 1. 6 bytes
> 2. 4 bytes
> 3. 045.6
> 4.    7 (3 space and then 7)


## Module 5

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=15&selection=78,0,79,23&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.15]]
> > These four constructs appear in almost every real program and cause most of the hard DTO-generation problems
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=16&selection=21,0,26,32&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.16]]
> > There is normally no bounds check at runtime. WS-MONTH-AMT(13) silently reads whatever bytes follow the table.
> 
> unlike C, we won't get an outofindex error here.

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=16&selection=40,0,42,38&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.16]]
> > OCCURS DEPENDING ON makes the used length vary at runtime:
> 
> - it is like dynamic allocation for an array with a variable n right?
> #doubt

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=16&selection=77,0,83,26&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.16]]
> > REDEFINES gives a second layout to the same storage. Nothing is copied, so changing one view changes the other
> 
> - like giving an alias 
> - maybe a oneline value of 9(8) can be broken down to a date, as shown in example

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=17&selection=45,0,54,39&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.17]]
> > The program checks TRAN-TYPE first, then reads the matching view. FILLER is an unnamed field that just takes up space.
> 
> - so basically multiple objects can redefine the same line/entity. 
> - here it is said tran-type is checked first. that is to say that such logic can be added, not that the current code itself has some kind of autocheck. right?

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=17&selection=58,0,59,4&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.17]]
> > An 88-level gives a name to one or more values of the field above it. It has no storage of its own.
> 
> - it is kind of like enum. you store value 'A' as status-active which WS-STATUS can take as a value. 
> - you use set status to set one particular value, and you can also easily use conditional stmt. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=18&selection=47,0,48,36&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.18]]
> > Always expand copybooks before reasoning about a program. A missing copybook is the most common first compile error.
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=18&selection=59,0,61,34&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.18]]
> > # 88-levels STATUS_CLOSED = {"C", "X"} if ws_status in STATUS_CLOSED: ...
> 
> #doubt - does this cover the example properly?


> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=19&selection=14,0,14,13&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.19]]
> > Check yoursel
> 
> my answers:
> 1. 4 +3 = 7. so 10 x 7 = 70 bytes.
> 2. yes
> 3. 'C'



## Module 6

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=20&selection=64,0,67,18&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.20]]
> > Numeric → alphanumeric The digits as text, without the sign; allowed only for integer values
> 
> digits as text allowed only for integer, not the other numeric types. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=20&selection=0,0,1,55&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.20]]
> > The last row matters most. Moving a group copies raw bytes even if the children are numbers, so a mismatched layout corrupts data silently.
> 
> #kim 

> [!PDF|red] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=20&selection=12,0,12,42&color=red|COBOL Fundamentals for Legacy Modernization Engineers 2, p.20]]
> > MOVE CORRESPONDING INPUT-REC TO OUTPUT-REC
> 
> #todo - try to run this code and see for yourself. 


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=20&selection=47,0,52,63&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.20]]
> > Compare MOVE SPACES TO WS-REC , which fills the whole group with spaces, numeric children included. Those numeric fields then hold invalid data.
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=21&selection=99,0,109,9&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.21]]
> > DIVIDE A INTO B B = B ÷ A b /= a DIVIDE A BY B GIVING C C = A ÷ B c = a / b
> 
> - both INTO and BY are allowed for division?

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=21&selection=38,0,41,42&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.21]]
> > ON SIZE ERROR ... NOT ON SIZE ERROR ... : act on overflow or divide by zero. On a size error the target keeps its old value.
> 
> - how it assists in divide by zero error?
> #doubt 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=21&selection=51,0,52,13&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.21]]
> > Intermediate results in COBOL keep extra decimal places, and the final result is truncated to the receiv
> 
> #kim 

> [!PDF|red] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=22&selection=14,62,15,47&color=red|COBOL Fundamentals for Legacy Modernization Engineers 2, p.22]]
> >  and it is often the easiest trace to compare in an equivalence test
> 
> - what is an equivalence test?
> - how does this display feature help in that?
> #doubt #bbxn 

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=22&selection=28,0,28,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.22]]
> > Check yourself
> 
> my answers:
> 1. C changes
> 2. 000.00
> 3. 3


## Module 7

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=23&selection=18,0,31,9&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.23]]
> > Alphanumeric comparisons pad the shorter value with spaces, so 'ABC' equals 'ABC ' . Python's "ABC" == "ABC " is false.
> 
> #kim 

> [!PDF|red] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=23&selection=46,0,57,73&color=red|COBOL Fundamentals for Legacy Modernization Engineers 2, p.23]]
> > CONTINUE is a do-nothing statement (Python pass ). NEXT SENTENCE jumps past the next period, which can skip far more than it seems; treat it as a warning sign
> 
> #todo - see it in action by running a sample code. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=24&selection=27,35,28,17&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.24]]
> > There is no fall-through, but stacked WHENs share one action.
> 
> like when w or x both perform same action right, from the above example?
> #doubt #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=24&selection=30,0,32,20&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.24]]
> > EVALUATE TRUE is an if/elif chain.
> 
> #kim 


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=25&selection=34,0,43,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.25]]
> > Paragraphs are labels, not functions. If nothing stops it, execution runs off the end of one paragraph into the next. That is why the main paragraph always ends with STOP RUN or GOBACK .
> 
> #kim 


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=26&selection=72,0,73,3&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.26]]
> > Returns to the caller; in a main program it ends the run
> 
> #kim - in main program GO BACK ends the run. 
> #doubt - in this case what is a main program though, since there is no specific keyword like main function in C. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=26&selection=28,0,29,18&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.26]]
> > Subprograms use GOBACK. A STOP RUN in a called module ends the whole job, a frequent surprise.
> 
> #kim 

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=26&selection=35,0,40,82&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.26]]
> > PERFORM THRU , fallthrough and GO TO have no clean equivalent. Frameworks handle them with a paragraph dispatcher or by restructuring the flow. When you build a control-flow diagram, mark every GO TO and THRU range: those are where generated logic most often goes wrong.
> 
> #kim 

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=26&selection=42,0,42,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.26]]
> > Check yourself
> 
> my answers:
> 1. 0 times
> 2. if a == 1 or a == 2:  
> 	1. answer given:if a in (1,2):  ref:  [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=59&selection=6,62,11,1&color=important|p.59]] 
> 3. caller also ends, the whole job ends. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=27&selection=27,8,27,17&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.27]]
> > code[0:3]
> 
> - COBOL includes start and end, like here it is (1:3) whereas python doesn't include the last index. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=27&selection=33,20,34,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.27]]
> > (3:2) 
> 
> - in COBOL it is not start and end index, it is start and length. 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=27&selection=73,0,79,22&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.27]]
> > DELIMITED BY SPACE takes characters up to the first space. DELIMITED BY SIZE takes the whole field.


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=27&selection=81,0,86,52&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.27]]
> > STRING does not clear the target first. Unused positions keep their old contents, which is why the target is set to SPACES beforehand.
> 
> #kim 


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=28&selection=48,0,48,31&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.28]]
> > INSPECT: count, replace, conver
> 
> - basically string related operations.

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=29&selection=2,0,2,77&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.29]]
> > Built-in (intrinsic) functions were added in 1989 as an amendment to COBOL-85
> 
> - older programs may or may not be using this.

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=29&selection=62,0,63,1&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.29]]
> > FILLER 
> 
> #doubt - what is a FILLER

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=29&selection=98,0,100,16&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.29]]
> > AT END MOVE 0 TO WS-PCT
> 
> #doubt - why do this?

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=29&selection=112,0,123,50&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.29]]
> > SEARCH ALL is a binary search. It needs ASCENDING or DESCENDING KEY , the table must really be sorted on that key, and it needs no SET:

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=30&selection=27,0,27,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.30]]
> > Check yourself
> 
> my answers:
> 1. WOR
> 2. whatever content already existed. 
> 3. it's a binary search


#doubt - what is the relation between statement and sentence in COBOL. 

#doubt - were the columns 72 -80 used for any specific reason in prudentia? or are we planning to use it in any way?

- Note: the integer limit for classic COBOL is 18 digits, and GNU COBOL is 31 or 38 digits. 

#### Module 9
> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=30&selection=74,18,75,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.30]]
> > ile is described in three places: SELECT, FD and the PROCEDURE DIVISION verbs

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=31&selection=4,0,9,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.31]]
> > ASSIGN TO CUSTIN names a DD name.
> 
> - what is a DD name? #doubt 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=31&selection=9,1,10,27&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.31]]
> >  The JCL that runs the program maps it to a real dataset. 
> 
> - what is a JCL? a compiler? #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=31&selection=10,28,14,1&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.31]]
> > n GnuCOBOL you can assign a file path directly, or set an environment variable such as DD_CUSTIN=data/custin.dat
> 
> - where do you specify this? and is this GnuCOBOL only feature or available in mainframe COBOL as well? #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=31&selection=107,0,108,9&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.31]]
> > Mainframe equivalen
> 
> - what does mainfram equivalent mean? mainframe term or technology to explain the general words used in Organization column? #doubt 
> - what is QSAM and VSAM (full form) how much in depth I need to know these?

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=31&selection=50,25,55,21&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.31]]
> > . Multiple 01 levels under one FD share the same buffer, an implicit REDEFINES
> 
> - REDEFINE gives multiple names to the same data entity. here if multiple lines get same name, then we cant perform line specific operation right? isn't that a problem? but that's not what's happening right
> - the word buffer used here signifies, multiple line names refer to the same buffer? what is a buffer though? #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=32&selection=11,0,17,37&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.32]]
> > READ file KEY IS ... with INVALID KEY does a keyed read on an indexed file.
> 
> how can it do a keyed read with an invalid key, shouldn't there be some error? #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=32&selection=19,0,31,12&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.32]]
> > WRITE record writes the FD record name, not the file name. WRITE rec FROM wsline moves first.
> 
> - there is no clear establishment of like what is record here? WRITE writes where?display or file? 
> - ws-line part, moves first means what?

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=32&selection=48,0,48,82&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.32]]
> > The two-character status field is set after every file operation. Always check it.
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=33&selection=19,15,19,30&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.33]]
> > WS-CUST-STATUS.
> 
> what is this CUST status and RPT staus?
> #doubt 
> - CUST and RPT are just the names given to the FILE STATUS. which is a preconfigured variable that stores the file status after opening
> 	- but when does opening happen, it happens right at the start of application running or only when procedure division writes some code on it??
> 	  

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=33&selection=27,0,28,1&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.33]]
> > FD
> 
> - what does FD do? #doubt 
> - is it file descriptions as it is in Data division. 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=34&selection=41,0,46,9&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.34]]
> > READ CUST-FILE AT END SET END-OF-FILE TO TRUE NOT AT END ADD 1 TO WS-READ-COUNT END-READ.
> 
> - what is this code snippet doing? it's only counting the line if not end of file. but not doing anything with the line that's being read. #doubt 
> 	- so this line pushes the flow of control Read that's how the loop keeps on going. [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=34&selection=59,0,59,18&color=note|p.34]]


  > [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=34&selection=48,0,48,12&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.34]]
> > IF CR-ACTIVE
> 
> - how would the CR become Active if the status is not even set to active anywhere. #doubt 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=35&selection=40,0,40,59&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.35]]
> > To build input records you must know the exact byte layout:

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=36&selection=23,3,24,53&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.36]]
> > The runtime must return the same FILE STATUS codes, because program logic branches on them.
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=35&selection=82,1,82,17&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.35]]
> > f status == "A":
> 
> again where is the status defined. is it like this here is only a snippet and not full code. #doubt 
> 


> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=36&selection=28,0,28,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.36]]
> > Check yourself
> 
> 1. Record
> 2. 39?
> 3. because in the main para we are calling Read before 3000-Process

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=36&selection=74,60,79,66&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.36]]
> > a CALL passes the address of the caller's data by default, so the called program can change it.
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=37&selection=38,0,54,48&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.37]]
> > LINKAGE SECTION. 01 LS-INCOME PIC 9(7)V99. 01 LS-TAX PIC 9(7)V99. 01 LS-RC PIC 9(2). PROCEDURE DIVISION USING LS-INCOME LS-TAX LS-RC.
> 
> linkage section is like defining the params of a function then? #doubt 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=13,0,14,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> > Matching is by position, not name.
> 
> #kim 
> - so even if name is different while calling, the position will be considered.

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=25,30,26,49&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> >  If the caller passes 8 bytes and the callee declares 10, the callee reads 2 bytes of whatever comes next. 
> 
> #kim 

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=28,0,31,37&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> > BY REFERENCE (the default) passes the address: changes are visible to the caller. Python analogy: passing a mutable lis
> 
> same as C


> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=50,3,51,11&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> > Never STOP RUN in a subprogram.
> 
> - what makes a particular COBOL prgoram a sub program, what is the distinguishing attribute. #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=60,0,61,15&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> > after a CALL the caller can test it, and at the end of a job it becomes the step's condition code.
> 
> - caller tests what exactly?and why is the return code register value becoming some step's condition code?? #doubt 




> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=38&selection=70,0,72,24&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.38]]
> >  then append a region code. To find every possible target you must trace what is moved into the variable.
> 
> - what is a region code? 
> - what do you mean by target in "find every possiblle target"  #doubt 


> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=39&selection=3,24,4,55&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.39]]
> > Without CANCEL, a called program keeps its WORKING-STORAGE values between calls, which programs sometimes rely on.
> 
> is working storage like working memory or RAM temporary memory used by any called program? #doubt 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=39&selection=41,0,41,83&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.39]]
> > A called program usually becomes a class with a method that takes the linkage DTOs.
> 
> #kim 
> - what exactly are Linkage DTOs? #doubt 


> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=40&selection=0,0,0,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.40]]
> > Check yourself
> 
> 1. WS-A
> 2. the unchanged previous value, 
> 3. it can end the Main prgrams'  execution, abruptly halting the process.

#### Module 11
> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=40&selection=37,0,37,56&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.40]]
> > COBOL talks to a database (usually DB2 on the mainframe)
> 
> - db2 #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=40&selection=46,43,54,68&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.40]]
> >  A precompiler runs first, replaces each EXEC SQL block with calls to the database runtime, and produces plain COBOL. 
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=40&selection=54,68,59,32&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.40]]
> > On DB2 the SQL is also bound into a package on the database. 
> 
> - it just means that DB2 has some kind of SQL db engine?what does bound into a package refer to? #doubt 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=41&selection=0,0,9,1&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.41]]
> > SQLCA (SQL Communication Area) holds the result of every statement, mainly SQLCODE and SQLSTATE.
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=41&selection=11,0,24,4&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.41]]
> > DCLCUST is a DCLGEN member: a generated copybook with the table's DECLARE TABLE and a matching COBOL record. Think of it as the table's schema in COBOL form
> 
> - it is table's schema in COBOL form 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=41&selection=26,47,30,1&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.41]]
> > s. Inside SQL they are written with a colon: :WS-CUST-ID
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=41&selection=52,1,53,40&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.41]]
> >  which inserts an invisible GO TO after each statement that follows it in the source.
> 
> - invisible Go-TO #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=44&selection=2,0,2,77&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.44]]
> > Each SQL statement becomes a method on a generated DB interface or repository
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=43&selection=43,55,44,57&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.43]]
> >  The commit frequency changes what the database looks like after a failure, so note it.
> 
> #kim 

#doubt - when we modernize which DB have we used so far? we didn't stick with DB2 right. so what was used?
- postgresql or mysql or something else?


> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=44&selection=7,0,7,14&color=important|COBOL Fundamentals for Legacy Modernization Engineers 2, p.44]]
> > Check yourself
> 
> 1. what does a FETCH even do?
> 2. the null value gets stored?
> 3. when we OPEN the sub prgram where it's located..

#### Questions?
###### what does a FETCH do exactly?
- does it keeping fetching the next record/row?

###### what is a Db2?
- is it like some database engine? like how we have mysql? 

- Yes. **IBM Db2** is relational database engine (RDBMS), same category as MySQL or PostgreSQL.
- Store data in tables, query with SQL, support `COMMIT`/`ROLLBACK` transactions.
- **Db2 for z/OS** is standard SQL database engine on IBM mainframes that COBOL talk to via `EXEC SQL`.
- Difference from MySQL: built by IBM for mainframe/enterprise workloads (z/OS, plus Linux/UNIX/Windows editions).
Searched ibm.com for IBM Db2 relational database management system z/OS

Sources:
- **Online (IBM)**: [IBM Db2 for z/OS](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGzgg5Sb4D2-rGR4RxDVdVGHBtEXTEBedAjF4ta35jWHyBUOcwEtsmbC-OpHf-hrJkwSuWbt65VQV52zT7TIhYT8Th1loms0fT9NAnQFHF4j-oZlWDV_Hfr8z1s-1P1E9txvV8soUVh-sidhOHdPNnHdmv8CbFkPHVRBKbLmQ==) — IBM's enterprise RDBMS for z/OS using SQL (tables, rows, indexes, transactions).

###### what is a DBRMLIB DD?
- is it some kind of storage location or file, or section in main memory? what is DD? have seen it elsewhere as well. 

- **`DD` (Data Definition)**: JCL statement, not main memory. Map logical program/compiler name (`ddname`) to physical z/OS data set (disk file) or output stream (`SYSOUT=*`).
- **`DBRMLIB DD`**: Disk data set mapping, not RAM. Tell COBOL compiler / Db2 coprocessor which partitioned data set on disk receive generated **DBRM** (SQL statements + host-variable metadata) for Db2 `bind`.
- **Exact Code & Proof**:
  ```jcl
  //DBRMLIB  DD  DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE),DISP=SHR
  //STEPLIB  DD  DSN=DSN910.SDSNLOAD,DISP=SHR
  ```
  - `DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE)` name a disk data set and member `(MAINFILE)`, proving `DBRMLIB` is file on disk, not memory.
  - `//DBRMLIB DD` and `//STEPLIB DD` (plus `//CUSTIN DD` on p. 45) use same `//<name> DD <target>` syntax, proving `DD` is general JCL file-mapping keyword.

Sources:

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=330|Enterprise COBOL for z/OS 6.5 Programming Guide, p.330 (doc p.296)]]
> > The database request module (DBRM) is the data set defined in DBRMLIB.

> [!PDF|important] [[Enterprise COBOL for z_OS_ Enterprise COBOL for z_OS 6.5 Programming Guide.pdf#page=584|Enterprise COBOL for z/OS 6.5 Programming Guide, p.584 (doc p.550)]]
> > //DBRMLIB  DD  DSN=PAYROLL.MONTHLY.DBRMLIB.DATA(MAINFILE),DISP=SHR

> [!PDF|important] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > On z/OS the same steps run as a JCL job: compile (IGYCRCTL), link-edit, then an execution step whose DD statements connect the program's file names to datasets.


### Module 12
> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45&selection=38,0,39,1&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > Copybooks in another folder
> 
> - what is a copybook exactly? #doubt 
> - basically it imports data that can be used by a COBOL program and multiple COBOL programs can share this data.

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45&selection=50,0,53,31&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > Static: link caller and callee into one executable cobc -x MAINPGM.cbl CALCTAX.cbl
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45&selection=0,0,5,53&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > Use -debug while learning. Without it, a bad subscript or non-numeric data often runs on silently and gives wrong answers instead of an error.
> 
> #kim 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45&selection=9,0,9,39&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > On z/OS the same steps run as a JCL job
> 
> - what is z/OS and JCL?
> 	- z/OS is an old OS built by IBM before Linux and other popular OS cam einto picture. and it is still used in many mainframe systems.
> 	- Job control language is a scripting/command language like shell/bash script with some differences. 

> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=45&selection=18,0,23,11&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.45]]
> > //CUSTIN DD DSN=PROD.CUSTOMER.MASTER,DISP=SHR //RPTOUT DD SYSOUT=*
> 
> not clear. 
> 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=46&selection=2,0,6,71&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.46]]
> > Always fix the first error first. One missing period can produce dozens of follow-on errors.
> 
> #kim 

> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=47&selection=0,0,0,50&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.47]]
> > S0C7 is the most common abend you will hear about.
> 
> abend: unexpected failure of a piece of computer software. 


> [!PDF|yellow] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=47&selection=66,28,67,5&color=yellow|COBOL Fundamentals for Legacy Modernization Engineers 2, p.47]]
> > , write the byte map: field, start, length, type.
> 
> - byte map as in which byte holds which field and sub field?
> - #doubt 

