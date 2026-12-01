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






