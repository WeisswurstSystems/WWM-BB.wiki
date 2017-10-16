# Meeting-Endpunkte

## Alle Meetings

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Liefert alle Meetings in reduzierter Darstellung</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>GET</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/meetings/</pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>keine</td>
  </tr>
  <tr>
   <td>Antwort</td>
   <td><pre>
[
   {
      "id":"FuzzyButteryPhysignathus",
      "place":"Arbeitsplatz in Gebäude 5",
      "date":"2017-01-05T11:00:00Z",
      "closeDate":"2017-01-04T23:59:59Z",
      "closed":false
   },
   {
      "id":"SquigglyCuteRoyal",
      "place":"Innenhof",
      "date":"2017-01-12T15:00:00Z",
      "closeDate":"2017-01-12T12:00:00Z",
      "closed":false
   },
   ...
]
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
   <p>200 - OK</p>
   </td>
  </tr>
 </tbody>
</table>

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

## Meeting erstellen

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Endpunkt zum erstellen eines neuen Meeting</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td><pre>/meetings/do/createMeeting</pre></td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur registrierte und aktive Nutzer</td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
"meeting": {
  "place": "",
  "buyer": "",
  "date": "2017-11-25T11:00:00Z",
  "closeDate": "2017-11-24T23:59:59Z",
  "closed": false,
  "offer": [
    {"name": "Weisswurst", "price": 1.12},
    {"name": "Brezen", "price": 0.65},
    ...
  ]
},
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
   <p>201 - CREATED</p>
   </td>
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