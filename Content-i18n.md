This discussion is about storing and editing content in multiple languages using Oppidum. We suppose the semi-structured document editors are created with XTiger XML document templates using AXEL.

How to optimize content storage when :

* some content is common to any language (ex: an email address, a postal address, etc.)
* some content is variable accross languages (ex: redactional content)

That gives two type of content to be edited : _universal content_ (independent of language) and _local content_ (belonging to a language).

Three possible approaches for editing :

1. edit universal content apart and each local content apart
2. edit universal content and all local content at the same time
3. edit universal content together with one local content 

The second and third approaches minimizes the number of editors / pages to create.

## First approach

Oppidum allows to use a `$lang` variable to define the value of the `collection` and `resource` attributes defining the reference resource associated with a given mapping entry. The variable is substituted with the current language. 

For instance :

    <site db="/db/sites/example"...>
      <item name="foo" collection="pages/$lang" resource="foobar.xml"...>

defines `/db/sites/example/pages/en/foobar.xml` as the reference resource when the current language is english (`en` language code)

Reciprocally :

    <site db="/db/sites/example"...>
      <item name="foo" collection="pages" resource="foobar-$lang.xml"...>

defines `/db/sites/example/pages/foobar-en.xml` as the reference resource when the current language is english (`en` language code)

The current language is the language passed to the `gen:process` function call in the `controller.xql` script (see [URL i18n](Url-i18n)).

## Second approach

The cost of this approach is to write an XTiger XML template compatible with universal and several versions of local content at the same time. To remain usable such a template can use CSS / Javascript to hide / show document parts. 

## Third approach

_This section is for historical purpose to keep presenting an algorithm we have been using for some time that we ultimately abandoned in favor of the 1st and/or 2nd approach_

With semi-structured content (XML) you can store content as mixed-languages documents. It's practical to impose a limitation that local content must be stored as leafs (terminal sub-trees).

Then, the 2nd approach requires
* a read method that filters out local content to extract one language
* a write method that merges back submitted local content with all the other local contents before replacing the document inside the database

This can be done using the following `copy-union` typeswitch algorithm as a _write_ method. That method takes a `$source` document with universal content and a single local content, and it merges it back with the original mixed-languages document from which it was extracted before beeing edited :

    declare function local:copy-union( $source as element(), $ee as node() ) as element()
    {
      element { node-name($source) }
      {
        $source/@*,
        for $child at $i in $source/*
        return
            if ($ee and  ($child[@lang])) then
              (
                (: Append child with sibling branches having a different lang :)
                $child,
                (:$ee/*[($child/@lang != ./@lang)]:)
                for $e in $ee/*
                (: where $e/@lang != $child/@lang  :)
                where ($e/@lang != $child/@lang) and (node-name($e) eq node-name($child))
                return
                  $e
              )
            else if ($child/*) then
              (: Recurse on child, giving the current node's name :)
              if ($ee/*[node-name($child) = node-name(.)]) then
                local:copy-union($child, $ee/*[node-name($child) = node-name(.)])
              else
                $child
            else
              $child
      }
    };

 
