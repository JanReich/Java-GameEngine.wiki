<h2>Einen Server aufsetzen</h2>
<p>Im Package Networking befinden sich 4 Klassen um einen Server aufzusetzen benötigt man die abstrakte Server-Klasse. Der Server ist in der Lage an alle Client, an eine bestimmte Gruppe von Clients oder auch an nur einen spezifischen Client ein Datenpaket zu senden. Wie dieses Datenpaket genau aufgebaut ist wird in diesem Tutorial im späteren auch noch erläutert.</p>
<h2>Ein einfache Server</h2>

<pre><code class='haxe'>class Main
{
  static function main()
  {
    trace ('hello');
  }
}
</code></pre>

public class SimpleServer extends Server {

    public SimpleServer(int port, boolean logging) {
        
        super(port, logging);
    }

    @Override
    public void registerDatapackageIDs() {
        
    }

    @Override
    public void onServerStopped() {

    }

    @Override
    public void onClientRemoved(RemoteClient remoteClient) {

    }

    @Override
    public void onClientRegistered(Datapackage msg, Socket socket) {

    }

    @Override
    public void onMessageReceived(Datapackage msg, Socket socket) {

    }
}