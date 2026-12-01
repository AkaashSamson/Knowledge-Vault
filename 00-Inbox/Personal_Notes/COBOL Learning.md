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


> [!PDF|note] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=11&selection=0,0,1,44&color=note|COBOL Fundamentals for Legacy Modernization Engineers 2, p.11]]
> > That silent left truncation is how COBOL programs lose high-order digits, and a modernized version must do exactly the same.
> 
> #kim 

> [!PDF|red] [[COBOL Fundamentals for Legacy Modernization Engineers 2.pdf#page=11&selection=95,49,96,72&color=red|COBOL Fundamentals for Legacy Modernization Engineers 2, p.11]]
> > floating-point COMP-1 and COMP-2 exist but are rare), and how they are stored (display, binary or packed)
> 
> - what is comp-1 and stuff?
> - what is exactly diff storage types like display and binary or packed?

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





> 






