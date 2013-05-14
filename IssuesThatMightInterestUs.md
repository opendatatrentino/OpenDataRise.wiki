
2.6 Release (TBD) - First release as OpenRefine - Maintenance release
-------------------------------------
 
Features:
- Issue 467: Provide feedback to user on JVM heap memory usage
- Issue 524: Shorten name of anonymous JSON nodes in column names
 
Bugs fixed:
- Issue 154: Can't import RDF/XML Data
- Issue 390: Latest POI fixes some import issues
   - E questo cosa fixa?
- Issue 490: Unable to guess filetype is CSV when importing a simple CSV file
- Issue 496: google-refine-2.5-rc2-r2379 failed to start if using refine.ini
- Issue 523: Return all available HTTP error information on when Fetch URL fails
- Issue 537: ToNumber should try to convert to integer first
- Issue 542: ToDate should work on integers
- Issue 554: Format guesser ranking isn't working correctly in some cases
- Issue 596: JSON importer should not deserialize nulls as the string "null"
- Issue 601: Allow selection of root element on JSON import