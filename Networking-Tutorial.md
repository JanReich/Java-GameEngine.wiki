<h2>Einen Server aufsetzen</h2>
<p>Im Package Networking befinden sich 4 Klassen um einen Server aufzusetzen benötigt man die abstrakte Server-Klasse. Der Server ist in der Lage an alle Client, an eine bestimmte Gruppe von Clients oder auch an nur einen spezifischen Client ein Datenpaket zu senden. Wie dieses Datenpaket genau aufgebaut ist wird in diesem Tutorial im späteren auch noch erläutert.</p>
<h2>Ein einfache Server</h2>

``` Java
public class SimpleServer extends Server {

    public SimpleServer(int port, boolean logging) {
        
        super(port, logging);
    }

    @Override
    public void registerDatapackageIDs() {
        
        //In dieser Methode müssen die verschiedenen befehle, die der Server empfangen kann registriert werden!
            registerMethod("kickClient", new Executable() {
            
                @Override
                public void run(Datapackage pack, Socket socket) {
            
                    //Die Run-Methode wird jedes Mal ausgeführt, wenn der Server ein Datenpaket mit der Kennung 
                    //"kickClient" erhält. 
            }
        });
    }

    @Override
    public void onServerStopped() {

        //Diese Methode wird aufgerufen, wenn der Server gestoppt wird. In dieser Methode kann dann beispielsweise die 
        //Graphische Darstellung oder sontige Serverrelevante Daten geupdatet werden.
    }

    @Override
    public void onClientRemoved(RemoteClient remoteClient) {

        //Diese Methode wird jedes Mal aufgerufen, wenn ein Client removt wird
    }

    @Override
    public void onClientRegistered(Datapackage msg, Socket socket) {

        //Diese Methode wird jedes Mal aufgerufen, wenn sich ein neuer Client beim Server anmeldet
    }

    @Override
    public void onMessageReceived(Datapackage msg, Socket socket) {

        //Diese Methode wird aufgerufen, wenn der Server ein Datenpaket Empfängt. (Die Kennungen die man registriert  
        //hat, werden aber trotzdem ausgeführt. Diese Methode ist nur optinal!
    }
}
``` 

<h2>Mögliche Konstruktoren</h2>


<h2>Methoden zum senden eines Datenpakets</h2>

