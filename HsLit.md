HsLit Foo 
https://github.com/ghc/ghc/blob/ad0037ea3ea0eb9e2e693fa10f2171611c4e2217/compiler/hsSyn/HsLit.hs#L45

`data HsLit x`
  `= HsChar (XHsChar x) {- SourceText -} Char`
      `-- ^ Character`

  `| HsCharPrim (XHsCharPrim x) {- SourceText -} Char`
      `-- ^ Unboxed character`

  `| HsString (XHsString x) {- SourceText -} FastString`
      `-- ^ String`

  `| HsStringPrim (XHsStringPrim x) {- SourceText -} ByteString`
      `-- ^ Packed bytes`

  `| HsInt (XHsInt x)  IntegralLit`
      `-- ^ Genuinely an Int; arises from`
      `-- @TcGenDeriv@, and from TRANSLATION`

  `| HsIntPrim (XHsIntPrim x) {- SourceText -} Integer`
      `-- ^ literal @Int#@`

  `| HsWordPrim (XHsWordPrim x) {- SourceText -} Integer`
      `-- ^ literal @Word#@`

  `| HsInt64Prim (XHsInt64Prim x) {- SourceText -} Integer`
      `-- ^ literal @Int64#@`

  `| HsWord64Prim (XHsWord64Prim x) {- SourceText -} Integer`
      `-- ^ literal @Word64#@`

  `| HsInteger (XHsInteger x) {- SourceText -} Integer Type`
      `-- ^ Genuinely an integer; arises only`
      `-- from TRANSLATION (overloaded`
      `-- literals are done with HsOverLit)`

  `| HsRat (XHsRat x)  FractionalLit Type`
      `-- ^ Genuinely a rational; arises only from`
      `-- TRANSLATION (overloaded literals are`
      `-- done with HsOverLit)`

  `| HsFloatPrim (XHsFloatPrim x)   FractionalLit`
      `-- ^ Unboxed Float`

  `| HsDoublePrim (XHsDoublePrim x) FractionalLit`
      `-- ^ Unboxed Double`
