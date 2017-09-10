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

## Alle Meetings lesen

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