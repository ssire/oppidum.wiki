It is simple to internationalize a web application UI with Oppidum. For that purpose you can add the `site:localize` function below to the application's `epilogue.xql`. You must call it at the end to transform the generated page using an XML dictionary key-value store.

For instance to transform this fragment (`$page`):

    <div>
      <p i18n="label.hello">Salut</p>
      <img src="images/flag-{$cmd/@lang}" alt-i18n="label.flag" alt="drapeau"/>
    </div>

into :

    <div>
      <p>Hello World !</p>
      <img src="images/flag-en.gif" alt="English flag"/>
    </div>

or :

    <div>
      <p>Bonjour Monde !</p>
      <img src="images/flag-fr.gif" alt="Drapeau Français"/>
    </div>

You can call `site:localize($dict/site:Translations[@lang = $cmd/@lang], $page)` using the following `$dict` structure:

    <Dictionary xmlns="http://oppidoc.com/oppidum/site">
      <Translations lang="fr">
          <Translation key="label.hello">Bonjour Monde !</Translation>
          <Translation key="label.flag">Drapeau Français</Translation>
      </Translations>
      <Translations lang="en">
        <Translation key="label.hello">Hello World !</Translation>
        <Translation key="label.flag">English flag</Translation>
      </Translations>
    </Dictionary>

Note that you must properly set the `lang` parameter when you call the `gen-process` function in the application's `controller.xql` file so that it initializes the command `$cmd/@lang` to the correct value.

Here is the `site:localize` function :

    declare namespace site = "http://oppidoc.com/oppidum/site";

    (: ======================================================================
       Typeswitch function
       -------------------
       Filters i18n and {name}-i18n attributes to localize content using a dictionary
       $dict is a translations key-value store of the proper language
       NOTE: that functoin could also rewrite '/static' URLs
       ======================================================================
    :)
    declare function site:localize( $dict as element()?, $source as element() ) as node()*
    {
      element { node-name($source) }
      {
        for $attr in $source/@*[local-name(.) != 'i18n']
        let $name := local-name($attr)
        return
          if (ends-with($name, '-i18n')) then
            let $key := string($attr)
            let $t := $dict/site:Translation[@key = $key]/text()
            return
              attribute { substring-before($name, '-i18n') } {
                if ($t) then
                  $t
                else
                  concat('missing label[', $key,', lang="', string($dict/@lang), '"]')
              }
          else if ($source/@*[local-name(.) = concat($name, '-i18n')]) then (: skip it :)
            ()
          else
            $attr,
        for $child in $source/node()
        return
          if ($child instance of text()) then
            if ($source/@i18n) then
              let $t := $dict/site:Translation[@key = string($source/@i18n)]/text()
              return
                if ($t) then
                  $t
                else (
                  attribute style { 'color:red' },
                  concat('missing label[', string($source/@i18n), ', lang="', string($dict/@lang), '"]')
                )
            else
              $child
          else if ($child instance of element()) then
            site:localize($dict, $child)
          else
            () (: FIXME: should we care about other stuff like coments ? :)
      }
    };

## Debugging dictionary trick

In your rendering pipeline epilogue comment out the call to site:localize. Return the un-localized raw page content instead, with the embedded loc attributes.

Then style it with the following CSS rules in your main CSS file :

    *[loc]:after {
      content: " (" attr(loc) ")";
    }
    *[loc]:hover {
      background: yellow!important;
    }
