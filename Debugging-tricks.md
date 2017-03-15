## Incoming POST request debugging

You can either use Oppidum builtin mapping simulator or a command line utility like curl or wget

With curl use `-d@filename` togther with `-H "Content-Type:text/xml"` or directly : 

    curl -i -X POST http://localhost:8080/exist/service/path -d "<hello>world</hello>" -H "Content-Type:text/xml"

Variants

    curl -i -X POST http://localhost:8080/exist/restxq/echo/json -H 'Content-Type:application/json' -d @sample.json
    curl -i -d "nom=Sire&prenom=Stephane&email=foo@bar.com=" ...URL...
    curl -i -F "web=@index.html;type=text/html" ...URL...
    curl -i -d @sample.json  ...URL...

## Outgoing POST request debugging

To actually see the HTTP content sent by http:send-request you can use this trick from Alister Pillow http://markmail.org/message/ywbzfjahwacrdjpp :

Start netcat utility to listen on any port : `nc -l 8123 >> tcp-data.txt`

Then in your XQuery code post to port : `let $resp := http:send-request($content, 'http://localhost:8123') return $resp`

Example (using telnet instead of http:client):

    $ nc -l 8123 >> tcp-data.txt
    $ telnet localhost 8123
    Trying ::1...
    telnet: connect to address ::1: Connection refused
    Trying 127.0.0.1...
    Connected to localhost.
    Escape character is '^]'.
    Hello world
    ^]
    telnet> quit
    Connection closed.
    $ more tcp-data.txt 
    Hello world


