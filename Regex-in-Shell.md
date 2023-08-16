    '\s' -> Match space 
    '\' -> Escape char
    '\t' -> tabspace
    '.' -> Match any charecter, excluding new line
    '*' -> Match the sequence of zero or more instances of matches for the preceding regular experession.
    '+' -> As * , But macthes one or more.
    [] -> Macthes any single charecter in the list.
    {} -> Macthes required number of repetations.
    () -> This will search for zero or more whole sequence. 


Create a file as **test** with below text:
==========================================

    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt 
    Thi is a line
    Thisispot
    . * \+ \?
    This    is  tab line
    this pot broken
    this is pat token
    This 
    Thiss
    Thisss
    Thissss

    asdfasdfasdf
    asdfasdf
    asdfasdfasdfasdf

    this is func asdf
    this is def asdf
    
Exesrsize:
=========

print the lines which line have space.

    $ sed -n '/\s/p' test
    output: 
    ------- 
    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt
    Thisispot
    Thi is a line
    . * \+ \?

Print the values which have pot or put 

    $ sed -n '/p[ou]t/p' test
    This is put
    This is pot
    Thisispot
    this pot broken

Print where ever '\s' line it will
    
    $ sed -n '/\\s/p' test
    output:
    ========
    This is \s a pyt

Print the line which are having tab space.

    $ sed -n '/\t/p' test

Print the line which are having between p and t .

    $ sed -n '/p.t/p' test
    o/p: 
    ===
    This is put
    This is pot
    This is pit
    This is \s a pyt
    Thisispot

Print the line which are having put .

    $  sed -n '/put/p' test


Print the line which are having between p and t only world line with spaces like pit , pot , pyt

    $ sed -n '/\sp.t/p' test 
    This is put
    This is pot
    This is pit
    This is \s a pyt

 Print the line which are having between p and t only world line with spaces starting and ending like 
* this pot broken
* this is pat token
        
        $sed -n '/\sp.t\s/p' test


This* ==> Thi This Thiss Thisss Thissss .....
 

    $ sed -n '/This*/p' test

    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt
    Thi is a line
    Thisispot
    This    is  tab line
    This
    Thiss
    Thisss
    Thisssss


This\+ ==> This Thiss Thisss
at least 's' must be there one time or more

    sed -n '/This\+/p' test
    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt
    Thisispot
    This    is  tab line
    This
    Thiss
    Thisss
    Thissss


This\? ==> Thi This
s must be zero ore one time
    
    $ sed -n '/This\?/p' test
    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt
    Thi is a line
    Thisispot
    This    is  tab line
    This
    Thiss
    Thisss
    Thissss

print This or Thi which are separated by space.

    sed -n '/This\?\s/p' test
    This is put
    This is pot
    This is pit
    This is \s a pyt
    This is only pt
    Thi is a line
    This    is  tab line
    This

Print which line have put , pyt , pot

    $sed -n '/p[uoy]t/p' test
    This is put
    This is pot
    This is \s a pyt
    Thisispot
    this pot broken

Print which line have pat , pbt , pct , pdt , .....

    $ sed -n '/p[a-z]t/p' test
        This is put
        This is pot
        This is pit
        This is \s a pyt
        Thisispot
        this pot broken
        this is pat token
    ex2: $ sed -n '/p[a-o]t/p' test --> upto o
    ex3: $ sed -n '/p[a-ch-im-qx-z]t/p' test
    a to c , h to i , m to q , x to z


Print the line s have minimum three times in lines?

    $ sed -n '/This\{3\}/p' test
    Thisss
    Thissss


Print the line 's' have only three times in lines?
 
 $ sed -n '/This\{3\}\b/p' test
   Thisss
note: space we are using with backslash b '\b'

Print the line 's' have three or 4 times  in lines?

    $ sed -n '/This\{3,4\}\b/p' test
        Thisss
        Thissss


Print the line 's' have three or more  in lines?

    $ sed -n '/This\{3,\}\b/p' test
        Thisss
        Thissss


Print **asdf** word atleast 2 times.
    note: we can use() for grouping word

    $ sed -n '/\(asdf\)\{2\}/p' test

    asdfasdfasdf
    asdfasdf
    asdfasdfasdfasdf

Print **asdf** word atleast 1 time or more than 1 time.

    $ sed -n '/\(asdf\)\+/p' test
        asdfasdfasdf
        asdfasdf
        asdfasdfasdfasdf

        (or)
    $ sed -n '/\(asdf\)\{1\}/p' test
    asdfasdfasdf
    asdfasdf
    asdfasdfasdfasdf

Print **asdf** as a word 

    $sed -n '/\b\(asdf\)\+/p' test
    asdfasdfasdf
    asdfasdf
    asdfasdfasdfasdf
    this is func asdf
    this is def asdf