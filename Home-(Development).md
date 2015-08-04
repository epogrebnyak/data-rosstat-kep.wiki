IDEAS
-----
- [03.08.2015] "NY Fed" style charts... in PDF? + xls? + ggplot/matlibplot? 
- [03.08.2015] API to generate xls(x)/csv from database ( [list of vars], start=None, end=None ) - based on query 
- [03.08.2015] No-worse output than other samples (1,2)

TARGET
------
- [04.08.2015] Send out as xls w/var names
  - full import of ind06
  - actual varnames in dictionary 
  - validate dictinary (call when doing)
  - write varnames to xls in order of appearance in yaml file 

TODO
----
- [03.08.2015] Variable names list in database and kep.xls
- [03.08.2015] Matlibplot/gglot backend for key variables 

- [03.08.2015] Separate code from tests 
   - [04.08.2015] remaining in issue #3 and 4
- [03.08.2015] Full cycle test (doc -> compare with reference Excel file data)

MAYBE
-----
- [03.08.2015] API to retirieve data from database
- [03.08.2015] 'SEP' prefix
- [04.08.2015] Writeback to xls

NOT TODO
--------
- [03.08.2015] Separate word.py (dump doc tables to one CSV) and csv_db.py (clean and mark csvs, import to database) 
  - [04.08.2015] a lot of common functions (dunmp iter) files will be interwined

DONE
----
- [03.08.2015] [04.08.2015] Put .py in src folder
- [03.08.2015] [04.08.2015] Clean double whitespace in cells (test separately)