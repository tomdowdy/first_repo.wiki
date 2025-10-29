Welcome to the first_repo wiki!

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:8.325in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:8.325in'>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<div style='direction:ltr'>


 
--
\ Structure:     \| count/max (sid)   \|      n cells    \|
 
 
hex       : times ( xt n --   * ) 0 do dup >r  execute r> loop   drop ;   : cp 0sp page ;       \ Very simple   array system    \ Structure:     \| count/max (sid)   \|      n cells    \|   \ Supports two   types of array.    \ One is name   based, arr.new, where array is created using create and is referred to by   name.   \ The other,   arr.noname,  is address based where   array is created using allot.   \    \ The name based   array used the words that require an sid to be put on the stack done by   inputing the array name   \ The address   based can be used with the name based words (putt, gett, peekk, etc.) but is   really inteded    \ to be used with   the put, get, pic, etc. words. In order to use these words, the address (sid)   of the desired array is    \ first stored in   the variable arra .       \ A support array,   arrs, is created to store the array addresses for those without a name.       Marker array.stuff       0 Value arra \   variable to hold address of active array       : arr.noname ( n   -- ) here dup >r 0 swap w! dup r@ cell 2 / + w! 1+ cells allot r> ; \   like arr.new but with no name, just address   : arr.new ( n   <name> -- ) create latest name> >body ( n sid ) dup >r 0 swap   w! ( n ) dup r> cell 2 / + w! 2 + cells allot ;    : arr.stats ( sid   -- count max ) @ dup $ ffff and swap $ 10 >> ;    : arr.full.err (   count max -- ) over = if abort" Array full." then ;   : arr.empty.err (   count max -- count ) over 0= if abort" Array empty." then drop ;    : arr.count ( sid   -- n ) w@ ;   : arr.reset ( sid   -- ) 0 swap w! ;       : get ( -- x )   arra  dup ( arr.stats arr.empty.err )   w@ (  sid count ) 2dup 2>r cells + @   2r> 1 - swap  w!  ;   : put ( x -- )   arra  dup ( arr.stats arr.full.err ) w@   ( x sid count ) 2dup 2>r 1+ cells + ! 2r> 1+ swap w! ;   : peekk ( sid --   x) dup arr.stats arr.empty.err cells + @ ;   \ : picc ( n sid   -- x ) dup arr.stats over 1- 4 pick swap > if Abort" Index exceeds   array count." then arr.empty.err ( n sid count ) rot - cells + @ ;   :   picc ( n sid -- x ) dup arr.stats over 1- 4 pick swap > if Abort"   Index exceeds array count." then arr.empty.err ( n sid count ) drop swap   1+ cells + @ ;   : arr.dump ( sid   -- x** ) dup arr.count 0= if abort" Array empty." then dup , w@ 0   do dp @ cell - @ i 1+ cells + @ loop    ,drop ;   : arr.load ( n*x n   sid -- ) , 0 do ,peek putt Loop ,drop ;   \ : arr.load ( n*x   n sid -- ) 2dup w! ,  0 do i 1+ cells   dp @ cell - @ + ! loop 0 cell - dp +! ;   \ : arr.load ( n*x   n sid -- ) , dup >r 0 do i pick ,peek putt loop ,drop r> ndrop ;       \ prior to using   these set arra  to sid   : get ( -- x )   arra  dup arr.stats arr.empty.err   (  sid count ) 2dup 2>r cells + @   2r> 1 - swap  w!  ;   : put ( x -- )   arra  dup arr.stats arr.full.err      ( x sid count ) 2dup 2>r 1+ cells +   ! 2r> 1+ swap w! ;   : pic arra picc ;   : pek pic ;   : arr.dmp   arra  arr.dump ;   : arr.lod ( n*x n   -- ) arra  arr.load ;   : arr.cnt arra   arr.count ;       22 arr.new arrs \   array to store array addresses in, 22 hex max       22 arr.new qq   22 arr.noname   To arra    22 33 put put



</div>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>
