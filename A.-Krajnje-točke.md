# Poslužitelj

**POST /api/preference/oglasi/filter**

Opis: kreiranje novog korisnika.

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "imeIzvodaca": "John",
    "prezimeIzvodaca": "Doe"
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{}`

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`




# Klijent

