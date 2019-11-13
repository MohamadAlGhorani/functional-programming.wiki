Ik heb data gebruikt van onze klas om  het opschonen opdracht te maken omdat voor mijn concept zijn e data die ik nodig heb schoon.

## data format 
De data die ik heb is csv bestand om het data te kunnen opschonen moest ik eerst de data omzetten naar json bestand en data heb ik gedaan door een [converter](http://www.convertcsv.com/json-to-csv.htm) te gebruiken.
Nadat ik de css bestand naar een json bestand heb omgezet, heb ik de json bestand toegevoegd aan mijn files in mijn project. voor privacy heb ik deze bestand in mijn gitignore neergezet. 

## Data opschonen 

eerst heb fetch gedaan voor de json bestand 
en een functie gepoept getUglyData(data) die de data meekrijgt als parameter.
``` javascript
(function request() {
    fetch("enquete.json")
        .then(function (response) {
            return response.json();
        })
        .then(function (data) {
            getUglyData(data);
        });
})();
```
getUlydata function  pakt de variabel die ik nodig heb van de data die ik ga opschonen in deze opdracht
Ik heb .map methode gebruikt om een loopt te maken die de variabel pakt van de json bestand(all data).
Deze functie doet een return deze return is een functie niceData(data);
```javascript
function getUglyData(jsonObj) {
    let data = jsonObj
        .map(item => item["Kleur haar (HEX code)"]);
    return niceData(data);
}
```
Nadat ik de variabel heb gepakt van de data heb ik een functie geschreven die data opschoont niceData(data).
Deze functie maakt gebruik van .map methode om door de alle data van de variabel die ik gekozen heb te lopen.
Daarna heb ik .toString() methode gebruikt omdat in de data zijn er data die numeriek is. ik heb dat gedaan zodat ik .toUpperCase() methode kan gebruiken.
Ik heb.toUpperCase() methode gebruikt omdat ik een regex heb gebruikt die alleen maar oppercase letters accepteert. Op deze manier zorgde ik dat mijn resultaat hoog is.
Om de data te schonen en te filteren heb ik .filter() en .test() methoden gebruikt. .filter()methode checkt op alle data of er iets in is en neemt de data die de test past van .test() methode op de regex. 
Deze regex is hexcode color regex.
Nadat ik de data heb gefilterd wilde ik # toevoegen bij de data die geen # heeft zodat mij  resultaat consistent kan zijn.
Om dat te doen heb ik .map() gebruikt om door de gefilterd data te lopen. Daarna heb ik .charAt() methode gebruikt om de eerste character te kunnen selecteren en te checken of die een # is of niet. deze check heb ik gedaan door ? : te gebruiken. Als er geen # is heb ik de # toegevoegd aan het begin van elke item van de gefilterd data anders zet ik de item terug.
```javascript
function niceData(data) {
    let newData = data
        .map(item => item
            .toString()
            .toUpperCase()
        )
        .filter(item => item !== "" && (/^((0x){0,1}|#{0,1})([0-9A-F]{8}|[0-9A-F]{6})$/).test(item))
        .map((char) => char.charAt(0) !== "#" ? item = "#" + char : char);
    console.log(newData)
    return newData
}
```
