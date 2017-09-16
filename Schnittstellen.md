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
//TODO
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>200 - OK</td>
  </tr>
 </tbody>
</table>

## Bestellung als bezahlt markieren

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Markiert die im Body gesendete Bestellung im angesprochenen Meeting als bezahlt</td>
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
  "customer": "...",
  "payed": true/false,
  "items": [item1, item2, ... ]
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