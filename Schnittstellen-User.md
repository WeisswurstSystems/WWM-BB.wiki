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
        "mail": "hans@test.com",
        "payPalMeLink": "paypal.me/hans",
        "roles": [
            "user"
        ]
    },
    {
        "mail": "fritz@test.com",
        "payPalMeLink": "",
        "roles": [
            "user",
            "admin"
        ]
    },
    ...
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
   <td>/users/do/register</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>keine Einschränkung</td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
{
  "mail": "",
	"password": "",
	"mailEnabled": false
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>todo</td>
  </tr>
 </tbody>
</table>

## Aktivieren

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Nach der Registrierung muss ein Nutzer sein Konto mithilfe eines einmalig generierten Schlüssels aktivieren. Dies geschieht über diesen Endpunkt</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST/td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>/users/do/activate</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td></td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
{
  "registrationID": ""
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <p>200 - Aktivierung erfolgreich</p>
   <td>
   </td>
  </tr>
 </tbody>
</table>

## PayPal-Link speichern

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Wenn ein Nutzer möchte, kann er über diesen Endpunkt einen paypal.me-Link seinem Konto zuweisen.</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>/users/do/setUpPayPal</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur registrierte Nutzer dürfen ihren eigenen Paypal-Link ändern.</td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
{
  "payPal": {
    "meLink": "paypal.me/HansTest"
  }
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <p>200 - Paypal-Link wurde gespeichert</p>
   <td>
   </td>
  </tr>
 </tbody>
</table>

## Passwort ändern

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Ein Nutzer kann hiermit sein Passwort ändern</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>/users/do/changePassword</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur eigener registrierter Nutzer</td>
  </tr>
  <tr>
   <td>Request Body</td>
   <td><pre>
{
  "password": "",
  "passwordRepeated": ""
}
   </pre></td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <p>200 - Das neue Passwort wurde gespeichert</p>
   <td>
   </td>
  </tr>
 </tbody>
</table>

## Account löschen

<table>
 <tbody>
  <tr>
    <td>Beschreibung</td>
    <td>Möchte in Nutzer die Weisswurstverwaltung nicht mehr nutzen, kann er hier seinen Account löschen. Dies kann nicht rückgängig gemacht werden!</td>
  </tr>
  <tr>
   <td>Methode</td>
   <td>POST</td>
  </tr>
  <tr>
   <td>Endpunkt</td>
   <td>/users/do/deleteAccount</td>
  </tr>
  <tr>
   <td>Sicherheitsregel</td>
   <td>Nur eigener registrierter Nutzer</td>
  </tr>
  <tr>
   <td>Antwort Codes</td>
   <td>
   <p>200 - Account wurde erfolgreich gelöscht</p>
   </td>
  </tr>
 </tbody>
</table>