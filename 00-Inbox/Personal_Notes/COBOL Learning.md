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





