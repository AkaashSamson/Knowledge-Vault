
## Questions
- Phase 1:DISPLAY "|HHDRV213|0000-MAINLINE|1260-GET-CBSA-WAGE-INDEX"
        "|".
    - becasue the "|" comes on the next line the program doesn't count this para and thinks total para during compile time is only 7. 
    - but when program is run this line gets printed properly and it counts total 8 "|" so this leads to wrong display of 8 hits out of 7 programmes. 
    - this issue exists from the previous framework files, 