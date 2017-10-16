# User-Endpunkte

## Alle User lesen

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td></td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>GET</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>/users/</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Must be active and logged in</td>
  </tr>
  <tr>
   <td>Antwort</td>
   <td><pre>
[
 {
  "username": "hans",
  "usermail": "hans@test.de"
 }, {
  "username": "test",
  "usermail": "test@test.de"
 }, ...
]
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
     200 - Users were found<br>
     401 - Unauthorized
   </td>
  </tr>
 </tbody>
</table>

## Registrieren

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Erlaubt es einem neuen Nutzer, sich mit einer E-Mail Adresse und einem Passwort zu registrieren.</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>todo</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>keine Einschränkung</td>
  </tr>
  <tr>
   <td>Antwort</td>
   <td><pre>
todo
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>todo</td>
  </tr>
 </tbody>
</table>

# Meeting-Endpunkte

## Meeting-Detail

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Liefert die detailierten Daten eines Meetings</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>GET</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/meetings/{meeting-id}</pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>keine</td>
  </tr>
  <tr>
   <td>Antwort</td>
   <td><pre>
{
    "id": "",
    "place": "",
    "creator": "",
    "buyer": "",
    "date": "0001-01-01T00:00:00Z",
    "closeDate": "0001-01-01T00:00:00Z",
    "closed": false,
    "orders": [
        {
            "customer": "",
            "payed": false,
            "items": [],
            "totalPrice": 0,
            "payLink": ""
        }
    ],
    "offer": [],
    "totalPrice": 0,
    "totalItems": null
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>200 - OK</td>
  </tr>
 </tbody>
</table>

## "Bezahlt"-Status einer Bestellung wechseln

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Toggled den Bezahlt-Status der Bestellung des Customers, der im Body genannt wird.</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/{meetingId}/do/payOrder</pre></td>
  </tr>
  <tr>
    <td>Request Body</td>
    <td><pre>
{
  "customer": "..." // Mail-Adresse des Customers, der eine Bestellung in diesem Meeting besitzt.
}
    </pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Meeting-Ersteller und Meeting-Käufer</td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td><p>200 - OK</p>
   <p>401 - Unauthorized</p></td>
  </tr>
 </tbody>
</table>

## Einladen

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Über diesen Endpunkt können Kunden eingeladen werden.</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/meetings/{meetingId}/do/invite/</pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur Creator</td>
  </tr>
  <tr>
   <td>Anfrage</td>
   <td><pre>
{ "userMails": ["asd@asd.de", ...] }
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td><p>200 - OK</p><p>401 - Unauthorized</p></td>
  </tr>
 </tbody>
</table>

## Benachrichtigen

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Erlaubt es dem Ersteller oder Käufer eines Meetings, eine Nachricht an alle Teilnehmer des Meetings zu versenden.
 Aktuell geschieht dies ausschließlich per Mail.</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/meetings/{meetingID}/do/notify</pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur Ersteller und Käufer eines Meetings</td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
{
	"topic": "",
	"shortText": "", // Optional
	"longText": ""
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
     <p>200 - OK</p>
     <p>401 - Unauthorized</p>
     <p>500 - Fehler beim versenden der Mail</p>
   </td>
  </tr>
 </tbody>
</table>

# Endpunkt-Template zum einfügen

---

## Endpunktname

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td></td>
  </tr>
  <tr>
   <td>Methode</td>
   <td></td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td></td>
  </tr>
  <tr>
   <td>Antwort</td>
   <td><pre>
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
   </td>
  </tr>
 </tbody>
</table>