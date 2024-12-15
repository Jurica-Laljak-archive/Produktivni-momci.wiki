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

1. slučaj = 200 OK:

Resbody (JSON):
`{}`

2. slučaj = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`




# Klijent

