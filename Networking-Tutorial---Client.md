<h2>Einen Client aufsetzen</h2>
<p>Im Package Networking befinden sich 4 Klassen um einen Client aufzusetzen benötigt man die abstrakte Client-Klasse. Der Client ist in der Lage Datenpakete an den Server zu schicken, oder welche von Ihm zu empfangen. Wie dieses Datenpaket genau aufgebaut ist wird in diesem Tutorial im späteren auch noch erläutert.</p>

``` Java
public class MyClient extends Client {

    public MyClient(String hostname, int port) {

        super(hostname, port);

        registerMethod("exampleMessage", new Executable() {

            @Override
            public void run(Datapackage pack, Socket socket) {

                //Die Run-Methode wird jedes Mal ausgeführt, wenn der Client ein Datenpaket mit der Kennung 
                //"exampleMessage" erhält. 
            }
        });
    }

    @Override
    public void onConnectionProblem() {

        //Wird aufgerufen, wenn es ein Problem mit der Verbindung gibt
    }

    @Override
    public void onConnectionGood() {

        //Wird aufgerufen, wenn die Verbindung stabil ist
    }

    @Override
    public void onReconnect() {

        //Wird beim Reconnect aufgerufen
    }

    @Override
    public void onMessageReceived(Datapackage pack, Socket socket) {

        //Wird jedes Mal aufgerufen 
    }
}
```

<h2>Mögliche Konstruktoren</h2>
<p><b>hostname</b> - IP zu der die Verbindung aufgebaut werden soll<br>
<b>port</b> - Port an dem die Verbindung aufgebaut werden soll<br>
<b>id</b> - Dient zur Identifizierung des Clients<br>
<b>timeout</b> - Wenn nach dieser Zeit kein Verbindungsaufbau erfolgt, dann wird der Versuch eine Verbindung zum Server herzustellen abgebrochen<br>
<b>group</b> - Zuweisung zu einer besimmten Gruppe, da Datenpaket auch an Clients mit einer bestimmten Gruppe gesendet werden können.<br></p>

``` Java
public Client(String hostname, int port) 

public Client(String hostname, int port, int timeout) 

public Client(String hostname, int port, String id)

public Client(String hostname, int port, String id, String group) 

public Client(String hostname, int port, int timeout, String id, String group)
``` 

<h2>Möglichkeiten Datenpakete zu senden</h2>
<p><b>id</b> - Die Kennung des Datenpakets (Alternativ kann auch ein fertiges Datenpaket übergeben werden) <br>
<b>content</b> - Der Inhalt des Datenpaketes (Alternativ kann auch ein fertiges Datenpaket übergeben werden) <br>
<b>timeout</b> - Wenn das Datenpaket nach dieser Zeit noch nicht an den Server übertragen wurde, wird die Übertragung abgebrochen<br></p>

``` Java
public Datapackage sendMessage(String id, Object... content)

public Datapackage sendMessage(Datapackage message, int timeout)
```