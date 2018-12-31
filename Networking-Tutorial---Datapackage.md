<h2>Zusammensetzung eines Datenpaketes<h2>
<p>Ein Datenpaket besteht aus einer Kennung und dem Inhalt des Datenpaket. Anhand der Kennung des Datenpaktes bestimmt der Client oder der Server, was er als nächstes tun soll. Der Inhalt des Datenpaketes ist nicht begrenzt und kann aus sämtlichen Datentypen zusammengesetzt werden.</p>

<h1>Beispielhaftes Datenpaket</h1>

``` Java
Datapackage pack = new Datapackage("KennungDesDatenpaket", 10, "Ein String", 17.3);
``` 
