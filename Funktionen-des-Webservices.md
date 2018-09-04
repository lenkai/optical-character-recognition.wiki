Im nachfolgenden Artikel ist eine Übersicht aller Funktionen der "Server-API" zu sehen.

## Genereller Abfragesyntax:

`https://lennartkaiser.de/ocr/<method>.php?<parameters>`

`<method>`: Name der Methode

`<parameters>`: Parameter zum Beispiel barid=1&xyz=abc

**Ausgabe:** JSON in Form eines Strings. Im JSON-Objekt gibt es das `results` array und den `status`-String.

`status`-String: "OK" wenn keine Fehler aufgetreten sind, ansonsten den Fehler.


Beispiel:
`https://lennartkaiser.de/ocr/bar_details.php?barid=2`

## Beispiel einer Abfrage in Kotlin, ohne externe Bibliotheken:

```kotlin
//Network Request
val url = "https://lennartkaiser.de/ocr/list_bars_overview.php"
val obj = URL(url)
val response = StringBuffer()

with(obj.openConnection() as HttpURLConnection) {
	//default is GET
	//requestMethod = "GET"
	
	BufferedReader(InputStreamReader(inputStream)).use {
		var inputLine = it.readLine()
		while (inputLine != null) {
			response.append(inputLine)
			inputLine = it.readLine()
		}
		println(response.toString())
	}
	
	//Create a JSONObject from the String and returns the results JSONArray
	val jsonObj = JSONObject(response.substring(response.indexOf("{"), response.lastIndexOf("}") + 1))
	val results = jsonObj.getJSONArray("results")
	return results
}
```

***

## list_bars_overview

Gibt eine Liste mit allen Bars zurück enthalten sind folgende Daten:
- id
- name
- description
- logo_url

Bei weiteren benötigten Informationen für alle Bars bitte **list_bars** aufrufen, für Informationen einer Bar **bar_details**

**Parameter**: keine

**Beispiel-Ausgabe:**
```json
{ results: [ { id: "1", name: "Grüner Jäger", logo_url: "https://lennartkaiser.de/ocr/assets/logos/1.png" }, { id: "2", name: "Polly Esthers", logo_url: "https://lennartkaiser.de/ocr/assets/logos/2.png" }, { id: "3", name: "Hennes Cafébar", logo_url: "https://lennartkaiser.de/ocr/assets/logos/3.png" }, { id: "4", name: "The Red Shamrock", logo_url: "https://lennartkaiser.de/ocr/assets/logos/4.png" }, { id: "5", name: "Unikeller", logo_url: "https://lennartkaiser.de/ocr/assets/logos/5.png" } ], status: "OK" }
```

## list_bars

Gibt eine Liste mit allen Bars zurück, enthalten sind folgende Daten:
- name
- description
- logo_url
- Array mit Bilder-URLs
- features
- closing_time
- website
- adress
- latitude
- longtitude
- rating
- last_update
- create_date

**Parameter**: keine

**Beispiel-Ausgabe:**
```json
{ results: [ { name: "Grüner Jäger", description: "Der Grüne Jäger im Herzen Osnabrücks lädt seine Gäste als eine der ältesten Kneipen der Stadt seine Gäste seit dem 19. Jahrhundert an die Katharinenkirche 1.", logo_url: "https://lennartkaiser.de/ocr/assets/logos/1.png", images_urls: [ "https://lennartkaiser.de/ocr/assets/1_.png" ], features: [ "Drei Kicker-Tische", "elektronisches Dartboard", "Liveübertragungen", "Raucherbereich", "Billardtisch", "Freies WLAN" ], closing_time: "3:00", website: "https://www.grünerjäger-os.de/", adress: "An der Katharinenkirche 1, 49074 Osnabrück", latitude: "52.273522", longtitude: "8.0441", rating: "4.6", last_update: "2018-08-18 08:23:29", create_date: "2018-08-18 04:09:19" }], status: "OK" }
```

## bar_details

Gibt Details einer Bar zurück, enthalten sind folgende Daten:
- name
- description
- logo_url
- Array mit Bilder-URLs
- features
- closing_time
- website
- adress
- latitude
- longtitude
- rating
- last_update
- create_date

**Parameter**: 
- `barid`: Bar ID der Bar die abgefragt wird

**Beispiel-Ausgabe:**
```json
{ results: [ { name: "Polly Esthers", description: "Kleine typische Studentenkneipe und Café", logo_url: "https://lennartkaiser.de/ocr/assets/logos/2.png", images_urls: [ "https://lennartkaiser.de/ocr/assets/2_.png" ], features: [ "Cocktails", "Kleine Snacks" ], closing_time: "3:00", website: "https://www.pollyesthers.de/", adress: "Domhof 7c, 49074 Osnabrück", latitude: "52.276398", longtitude: "8.043814", rating: "3.8", last_update: "2018-08-18 05:23:38", create_date: "2018-08-18 12:15:37" } ], status: "OK" }
```

## list_prices

Gibt die Getränkepreise einer Bar zurück, enthalten sind folgende Daten:
- id [des Getränks]
- name
- price
- quantity_in_ml
- drink_description
- last_update

**Parameter**: 
- `barid`: Bar ID der Bar die abgefragt wird

**Beispiel-Ausgabe:**
```json
{ results: [ { drink_id: "1", name: "Pils", price: "3.9", quantity_in_ml: "300", drink_description: "Klassisches Bier. Das meist Getrunkenste in Deutschland", last_update: "2018-08-23 08:14:03" }, { drink_id: "1", name: "Pils", price: "4.4", quantity_in_ml: "500", drink_description: "Klassisches Bier. Das meist Getrunkenste in Deutschland", last_update: "2018-08-23 08:41:35" } ], status: "OK" }
```

## list_drinks

Gibt die alle vorhandenen Getränke der Datenbank zurück
- id
- name
- drink_description

**Parameter**: keine

**Beispiel-Ausgabe:**
```json
{ results: [ { drink_id: "1", name: "Pils", drink_description: "Klassisches Bier. Das meist Getrunkenste in Deutschland" }, { drink_id: "2", name: "Piña Colada", drink_description: "Die Piña Colada wurde in den 1950er Jahren populär und gehört zu den weltweit bekanntesten Cocktails. Er ist ein süßer, cremiger Cocktail aus Rum, Kokosnusscreme und Ananassaft." } ], status: "OK" }
```

## modify_prices

Ändert die Getränkedaten einer Bar.

**Parameter**:
- `barid`: Bar ID der Bar die abgefragt wird
- `password`: Bar Passwort der Bar die abgefragt wird
- `deleteothers`: Sollen alle Getränke die vorher für die Bar eingetragen waren gelöscht werden? [0|1]
- `drink_ids`: Komma-seperiertes Array mit allen Drink-IDs
- `quantities`: Komma-seperiertes Array mit allen Mengenangaben in ml
- `prices`: Komma-seperiertes Array mit allen Preisen in cent
- `description`: Komma-seperiertes Array mit allen Beschreibungen

Alle Arrays müssen die gleiche Länge haben, falls ein Wert nicht gesetzt werden soll z.B. `description` **dennoch** einfach Kommata einfügen, also z.B.: `",,"` für drei leere Beschreibungen

**Beispiel-Aufruf:**
`https://lennartkaiser.de/ocr/modify_prices.php?barid=1&password=654545&deleteothers=0&drink_ids=1,2&quantities=500,200&prices=440,320&description=Test,`

**status Codes:**
- OK
- Wrong password : Falsches Passwort übergeben
- Different length of array : Falsche Arraylänge / Parameter fehlt komplett
- None-numeric number in URL : Keine Passwort was aus Zahlen besteht / Bar ID

## modify_prices_by_names

Ändert die Getränkedaten einer Bar.

**Parameter**:
- `barid`: Bar ID der Bar die abgefragt wird
- `password`: Bar Passwort der Bar die abgefragt wird
- `deleteothers`: Sollen alle Getränke die vorher für die Bar eingetragen waren gelöscht werden? [0|1]
- `drinks`: Komma-seperiertes Array mit allen Drinknamen, wenn der Name bisher nicht in der Datenbank existiert, wird er erstellt!
- `quantities`: Komma-seperiertes Array mit allen Mengenangaben in ml
- `prices`: Komma-seperiertes Array mit allen Preisen in cent
- `description`: Komma-seperiertes Array mit allen Beschreibungen

Alle Arrays müssen die gleiche Länge haben, falls ein Wert nicht gesetzt werden soll z.B. `description` **dennoch** einfach Kommata einfügen, also z.B.: `",,"` für drei leere Beschreibungen

**Beispiel-Aufruf:**
`https://lennartkaiser.de/ocr/modify_prices.php?barid=1&password=654545&deleteothers=0&drinks=Bier,ColaBier&quantities=500,200&prices=440,320&description=Test,`

**status Codes:**
- OK
- Wrong password : Falsches Passwort übergeben
- Different length of array : Falsche Arraylänge / Parameter fehlt komplett
- None-numeric number in URL : Keine Passwort was aus Zahlen besteht / Bar ID