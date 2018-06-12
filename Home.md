Compare two lines to check differeces  
=IFERROR(INDEX($G$2 G$1628,SMALL(IF(R$2=$I$2 O$1628,ROW($I$2 O$1628)-MIN(ROW($I$2 O$1628))+1,""), ROW()-2)),"") 
