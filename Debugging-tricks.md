## POST request debugging

You can either use Oppidum builtin mapping simulator or a command line utility like curl or wget

With curl use `-d@filename` togther with `-H "Content-Type:text/xml"` or directly 👍 

    curl -i -X POST http://localhost:8080/exist/service/path -d "<hello>world</hello>" -H "Content-Type:text/xml"

Variants

    curl -i -X POST http://localhost:8080/exist/restxq/echo/json -H 'Content-Type:application/json' -d @sample.json
    curl -i -d "nom=Sire&prenom=Stephane&email=foo@bar.com=" ...URL...
    curl -i -F "web=@index.html;type=text/html" ...URL...
    curl -i -d @sample.json  ...URL...

