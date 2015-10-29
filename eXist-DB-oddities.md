## Issues in document ordering vs. sequence ordering

If you wonder what `<a><b/><c/></a>/(c, b)` should return, read this : http://markmail.org/message/t4rbpvlstk3vjpr2

In particular there is a surprising side-effect when using the child axis on a sequence : 

    let $var := <a><b/><c/></a>/(c, b) 
    return (
        <before>{$var}</before>, 
        <action>{ if ($var/*) then $var else $var }</action>, 
        <after>{$var}</after>
        )

Returns (eXist 1.4.x or eXist 2.2)

    <before>
      <c/>
      <b/>
    </before>
    <action>
      <b/>
      <c/>
    </action>
    <after>
      <b/>
      <c/>
    </after>

See also XQuery test suite for eXist-DB in `EXIST_HOME/test/src/xquery` if you want on in-depth coverage of XQuery support