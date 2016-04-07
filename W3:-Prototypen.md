Vandaag in de les bezig geweest met een prototype te bouwen rond een Arduino. We hebben dit gebouwd naar het concept van gisteren, waar we vanuit stress naar een pauze werken. In ons concept gaat de koffie automaat koffie bereiden wanneer het stresslevel te hoog is tot de prikkel dat men pauze gaat houden door het activeren van de koffieautomaat.

We zijn begonnen samen met Mio hoe we een arduino inbehoud gebruiken. Zo hebben we de tutorial gedaan betreft een lampje laten knipperen. Hier zijn we vervolgens een nieuwe stap op gaan maken door een [temperatuur sensor](https://iprototype.nl/products/components/sensors/thermistor) op aan te sluiten. Hierdoor hebben  we de tutorial analog inputs gebruikt en een knipperlampje gebruikt om temperatuur verschillen te registreren. Vervolgens een consolelog er bij gezet om op te vragen welke waardes hij uitzend. Zie video:

[Video test met arduino](https://youtu.be/iSPW1T-9PXQ)

**Code**

`int sensorPin = A0;    // select the input pin for the potentiometer`
`int ledPin = 13;      // select the pin for the LED`
`int sensorValue = 0;  // variable to store the value coming from the sensor`

`void setup() {`
  `Serial.begin(9600);`
  `// declare the ledPin as an OUTPUT:`
  `pinMode(ledPin, OUTPUT);`
`}`

`void loop() {`
  `// read the value from the sensor:`
  `sensorValue = analogRead(sensorPin);`
  `// turn the ledPin on`
  `digitalWrite(ledPin, HIGH);`
  `// stop the program for <sensorValue> milliseconds:`
  `delay(sensorValue);`
  `// turn the ledPin off:`
  `digitalWrite(ledPin, LOW);`
  `// stop the program for for <sensorValue> milliseconds:`
  `delay(sensorValue);`
  `Serial.println("hoi");`
  `Serial.println(sensorValue);`
`}`

Nu de stap hoe kan ik dit zelf versterken? Zelf denk ik aan dat het lampje bij kamer temperatuur tot lichaamstemperatuur uit staat. Als de temperatuur daar boven komt gaat het lampje knipperen. Dit moet een kleine marge zijn. Als het lampje boven de 250 ms knippert gaat dan een signaal af. Dit signaal triggert vervolgens de koffiezet automaat om aan te gaan waar je door gehoor, zicht en geur geactiveerd tot pauze en tot rust komt om later terug te kunnen reflecteren of je nog juist bezig bent.

Voor de vervolg tests hebben we 2 ideeën om uit te werken en tegen elkaar te vergelijken.
* Een hardslagband wearable. Dit zouden we kunnen testen met een pulse sensor: [Heartrate voorbeeld](http://www.instructables.com/id/Talking-Arduino-Heart-Rate-Monitor/)
* Door een smartstoel te maken die op basis van beweging en drukmeters in de stoel een signaal uitzend.

### Reflectie
mijn nieuwe aanpak lijkt zijn vruchten af te werpen, want we hebben nu gericht gedesignt naar ons concept en prototype. Zodoende de basis van de arduino leren gebruiken. Ik moet zeggen dat de arduino knap lastig is in gebruik. Het word even oefenen om dit onder de knie te krijgen. Vooral op programmeer vlak word dit een ramp, gelukkig lijkt er wel veel open data te zijn die te gebruiken is om iets neer te zetten.