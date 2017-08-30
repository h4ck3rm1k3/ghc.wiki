example meta language construction

here are the most common elements of the ext dump applied to the recursive elements
we can see the most common elements are	App and Lit, the Ident and  Unqual and Int next followed by  Con, Paren, String,\
 List and RecConstr

 perl -n -p -e's/\(/(\n/g'  test_haskell1_a1.hs_tmp.hs_tmp.hs | grep -v SrcSpanInfo | sort | uniq -c | sort -n           

      1 [[Just]] (
      1 [[ModuleHead]] (
      1 [[ModuleName]] (
      1 [[UnGuardedRhs]] (
  92742 [[RecConstr]] (
  97366 [[List]] (
 148610 [[String]] (
 180220 [[Paren]] (
 210586 [[Con]] (
 483014 [[Int]] (
 488830 [[UnQual]] (
 488832 [[Ident]] (
 631624 [[Lit]] (
 786125 [[App]] (
