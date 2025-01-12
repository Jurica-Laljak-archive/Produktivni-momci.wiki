# Poslužitelj

### /api/preference/oglasi/filter (POST)

Opis: kreiranje novog korisnika.

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "pretraga": "John Doe"
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}
...]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/oglasi (POST)

Opis: kreiranje novog oglasa

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "status": "ACTIVE",
    "korisnikId": 1,
    "ulaznicaId": 1
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### /api/oglasi/{id} (GET)

Opis: dohvaćanje oglasa sa specificiranim id-jem

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}`


<br/>

Slučaj 2 = 404 NOT FOUND:

Resbody (JSON):
`{
}`

<br/>
<br/>


### /api/oglasi/{id} (GET)

Opis: dohvaćanje oglasa sa specificiranim id-jem

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}`


<br/>

Slučaj 2 = 404 NOT FOUND:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/oglasi/list/random-max (GET)

Opis: dohvaćanje u .env datoteci specificiranog broja nasumičnih oglasa

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}...

]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

<br/>
<br/>

### /api/oglasi/list/{broj_random_oglasa} (GET)

Opis: dohvaćanje specificiranog broja nasumičnih oglasa

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}...

]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/oglasi/{oglas_id}/izvodaci (GET)

Opis: dohvaćanje svih izvođača koji nastupaju na koncertu za koji je ulaznica u oglasu sa specificiranim id-jem

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/korisnici (POST)

Opis: kreiranje novog korisnika

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "imeKorisnika":"John",
    "prezimeKorisnika":"Doe",
    "emailKorisnika":"johndoe@gmail.com",
    "brMobKorisnika":"0910000000",
    "fotoKorisnika":"john_doe_foto_test",
    "googleId":"john_doe_googleid_test"
}`

<br/>

Slučaj 1 = 201 CREATED:

Resbody (JSON):
`{
    "idKorisnika": null,
    "imeKorisnika": "John",
    "prezimeKorisnika": "Doe",
    "emailKorisnika": "johndoe@gmail.com",
    "brMobKorisnika": "0910000000",
    "fotoKorisnika": "john_doe_foto_test",
    "googleId": "john_doe_googleid_test",
    "omiljeniIzvodaciIds": [],
    "oglasiIds": [],
    "omiljeniZanroviIds": []
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/korisnici/{id} (GET)

Opis: dohvaćanje korisnika sa specificiranim id-jem

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idKorisnika": null,
    "imeKorisnika": "John",
    "prezimeKorisnika": "Doe",
    "emailKorisnika": "johndoe@gmail.com",
    "brMobKorisnika": "0910000000",
    "fotoKorisnika": "john_doe_foto_test",
    "googleId": "john_doe_googleid_test",
    "omiljeniIzvodaciIds": [],
    "oglasiIds": [],
    "omiljeniZanroviIds": []
}`


<br/>

Slučaj 2 = 404 Not Found:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/korisnici (GET)

Opis: dohvaćanje svih korisnika

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idKorisnika": null,
        "imeKorisnika": "John",
        "prezimeKorisnika": "Doe",
        "emailKorisnika": "johndoe@gmail.com",
        "brMobKorisnika": "0910000000",
        "fotoKorisnika": "john_doe_foto_test",
        "googleId": "john_doe_googleid_test",
        "omiljeniIzvodaciIds": [],
        "oglasiIds": [],
        "omiljeniZanroviIds": []
    },
    {
	"idKorisnika": null,
	"imeKorisnika": "Jane",
	"prezimeKorisnika": "Doe",
	"emailKorisnika": "janedoe@gmail.com",
	"brMobKorisnika": "0919999999",
	"fotoKorisnika": "jane_doe_foto_test",
	"googleId": "jane_doe_googleid_test",
        "omiljeniIzvodaciIds": [],
        "oglasiIds": [],
        "omiljeniZanroviIds": []
    }
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/zanrovi/{id} (GET)

Opis: dohvaćanje žanra sa specificiranim id-jem

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/zanrovi (GET)

Opis: dohvaćanje svih žanrova

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/ulaznice (POST)

Opis: kreiranje nove ulaznice

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
  "datumKoncerta": "2024-12-28",
  "lokacijaKoncerta": "Arena Zagreb",
  "odabranaZona": "PARTER",
  "vrstaUlaznice": "STANDARD"
}`

<br/>

Slučaj 1 = 201 CREATED:

Resbody (JSON):
`{
    "idKoncerta": 1,
    "datumKoncerta": "2024-12-28",
    "lokacijaKoncerta": "Arena Zagreb",
    "odabranaZona": "PARTER",
    "vrstaUlaznice": "STANDARD",
    "izvodaciIds": [],
    "oglasiIds": []
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/ulaznice/{id} (GET)

Opis: dohvaćanje ulaznice sa specificiranim id-jem

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idUlaznice": 1,
    "datumKoncerta": "2025-03-22",
    "lokacijaKoncerta": "Nova Gorica",
    "odabranaZona": "VIP_LOZA",
    "vrstaUlaznice": "VIP",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/222/22266_marketing_banner_1522x682_1734094814.png?v=1734094814",
    "urlInfo": "https://www.entrio.hr/event/ceca-u-novoj-gorici-22266",
    "status": "PREUZETA",
    "idKorisnika": 1,
    "sifraUlaznice": "VIP_NG_001",
    "izvodaciIds": [
        1
    ],
    "oglasiIds": [
        1
    ]
}`


<br/>

Slučaj 2 = 404 Not Found:

Resbody (JSON):
`{
}`

<br/>
<br/>

### api/ulaznice/oglas-id/{id} (GET)

Opis: Dohvaćanje ulaznice preko id-ja oglasa

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "idUlaznice": 1,
    "datumKoncerta": "2025-03-22",
    "lokacijaKoncerta": "Nova Gorica",
    "odabranaZona": "VIP_LOZA",
    "vrstaUlaznice": "VIP",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/222/22266_marketing_banner_1522x682_1734094814.png?v=1734094814",
    "urlInfo": "https://www.entrio.hr/event/ceca-u-novoj-gorici-22266",
    "status": "PREUZETA",
    "idKorisnika": 12,
    "sifraUlaznice": "VIP_NG_001",
    "izvodaciIds": [
        1
    ],
    "oglasiIds": [
        20,
        22,
        23,
        25,
        11,
        31
    ],
    "transakcijePonudaIds": [],
    "transakcijeOglasIds": [
        11
    ]
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/ulaznice (GET)

Opis: dohvaćanje svih ulaznica

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idKoncerta": 1,
        "datumKoncerta": "2024-12-28",
        "lokacijaKoncerta": "Arena Zagreb",
        "odabranaZona": "PARTER",
        "vrstaUlaznice": "STANDARD",
        "izvodaciIds": [],
        "oglasiIds": []
    },
    {
        "idKoncerta": 2,
        "datumKoncerta": "2025-02-08",
        "lokacijaKoncerta": "Tvornica kulture",
        "odabranaZona": "PARTER",
        "vrstaUlaznice": "STANDARD",
        "izvodaciIds": [],
        "oglasiIds": []
    }
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/izvodaci (POST)

Opis: kreiranje novog izvođača

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
  "imeIzvodaca": "Josip",
  "prezimeIzvodaca": "Pekas",
  "starostIzvodaca": 21,
  "fotoIzvodaca": "josip_pekas_foto_test"
}
`

<br/>

Slučaj 1 = 201 CREATED:

Resbody (JSON):
`{
    "idIzvodaca": 1,
    "imeIzvodaca": "Josip",
    "prezimeIzvodaca": "Pekas",
    "starostIzvodaca": 21,
    "zanrId": null,
    "fotoIzvodaca": "josip_pekas_foto_test",
    "korisniciKojiSlusajuIds": []
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{}`

<br/>
<br/>

### /api/izvodaci/{id} (GET)

Opis: dohvaćanje izvođača sa specificiranim id-jem

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idIzvodaca": 1,
    "imeIzvodaca": "Josip",
    "prezimeIzvodaca": "Pekas",
    "starostIzvodaca": 21,
    "zanrId": null,
    "fotoIzvodaca": "josip_pekas_foto_test",
    "korisniciKojiSlusajuIds": []
}`


<br/>

Slučaj 2 = 404 Not Found:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/izvodaci (GET)

Opis: dohvaćanje svih izvođača

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idIzvodaca": 1,
        "imeIzvodaca": "Josip",
        "prezimeIzvodaca": "Pekas",
        "starostIzvodaca": 21,
        "zanrId": null,
        "fotoIzvodaca": "josip_pekas_foto_test",
        "korisniciKojiSlusajuIds": []
    },
    {
        "idIzvodaca": 2,
        "imeIzvodaca": "Miroslav",
        "prezimeIzvodaca": "Škoro",
        "starostIzvodaca": 62,
        "zanrId": null,
        "fotoIzvodaca": "miroslav_skoro_foto_test",
        "korisniciKojiSlusajuIds": []
    }
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /user (GET)

Opis: dohvaćanje podataka o korisniku

Reqhead (JSON): 
`{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "authorities": [
        {
            "authority": "315951593348245210247"
        }
    ],
    "details": null,
    "authenticated": true,
    "principal": {
        "password": "",
        "username": "315951593348245210247",
        "authorities": [
            {
                "authority": "315951593348245210247"
            }
        ],
        "accountNonExpired": true,
        "accountNonLocked": true,
        "credentialsNonExpired": true,
        "enabled": true
    },
    "credentials": "",
    "name": "315951593348245210247"
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
}`

<br/>
<br/>

### /api/transakcije/kreiraj (POST)

Opis: Kreiranje nove transakcije

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
  "ulaznicaPonudaId": 41,
  "ulaznicaOglasId": 1,
  "oglasId": 1
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idTransakcije": 3,
    "idUlaznicaPonuda": 41,
    "idUlaznicaOglas": 1,
    "idKorisnikPonuda": 3,
    "idKorisnikOglas": 1,
    "statusTransakcije": "CEKA_POTVRDU",
    "idOglas": 1,
    "datumTransakcije": "2025-01-08T17:27:38.6087723"
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### /api/transakcije/{id_transakcije}/odbij (PUT)

Opis: Odbijanje ponude na transakciji

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idTransakcije": 3,
    "idUlaznicaPonuda": 41,
    "idUlaznicaOglas": 1,
    "idKorisnikPonuda": 3,
    "idKorisnikOglas": 1,
    "statusTransakcije": "ODBIJENA",
    "idOglas": 1,
    "datumTransakcije": "2025-01-08T17:27:38.6087723"
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/transakcije/{id_transakcije}/prihvati (PUT)

Opis: Prihvaćanje ponude na transakciji

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idTransakcije": 3,
    "idUlaznicaPonuda": 41,
    "idUlaznicaOglas": 1,
    "idKorisnikPonuda": 3,
    "idKorisnikOglas": 1,
    "statusTransakcije": "PROVEDENA",
    "idOglas": 1,
    "datumTransakcije": "2025-01-08T17:27:38.6087723"
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### /api/transakcije/izbrisi/{id_transakcije} (DELETE)

Opis: Brisanje neke transakcije

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 204 OK, NO CONTENT:

Resbody (JSON):
`{
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### api/preference/transakcije/za-potvrditi (GET)

Opis: Dohvaća listu svih transakcija koje čekaju potvrdu od strane trenutno prijavljenog korisnika

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idTransakcije": 4,
        "idUlaznicaPonuda": 41,
        "idUlaznicaOglas": 1,
        "idKorisnikPonuda": 3,
        "idKorisnikOglas": 1,
        "statusTransakcije": "CEKA_POTVRDU",
        "idOglas": 1,
        "datumTransakcije": "2025-01-08T17:43:33.74218"
    }
	...
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### api/preference/transakcije/poslane-ponude (GET)

Opis: Dohvaća listu svih transakcija u kojima je trenutno prijavljeni korisnik napravio ponudu, a čeka se prihvaćanje ili odbijanje od drugog korisnika

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idTransakcije": 4,
        "idUlaznicaPonuda": 41,
        "idUlaznicaOglas": 1,
        "idKorisnikPonuda": 3,
        "idKorisnikOglas": 1,
        "statusTransakcije": "CEKA_POTVRDU",
        "idOglas": 1,
        "datumTransakcije": "2025-01-08T17:43:33.74218"
    }
	...
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/preference/oglasi/filter (POST)

Opis: dohvaćanje oglasa koji odgovaraju filtru

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/preference/zanrovi (POST)

Opis: ažuriranje korisnikovih žanrovskih preferencija

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/preference/oglasi (GET)

Opis: dohvaćanje oglasa po korisnikovim preferencijama (po žanrovima koji mu se sviđaju)

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[{
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}...]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>



### /api/preference/ulaznice/preuzmi (POST)

Opis: Preuzimanje ulaznice na prijavljenog korisnika

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "sifraUlaznice": "VIP_NG_001"
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idUlaznice": 2,
    "datumKoncerta": "2025-03-22",
    "lokacijaKoncerta": "Nova Gorica",
    "odabranaZona": "TRIBINA_A",
    "vrstaUlaznice": "PREMIUM",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/222/22266_marketing_banner_1522x682_1734094814.png?v=1734094814",
    "urlInfo": "https://www.entrio.hr/event/ceca-u-novoj-gorici-22266",
    "status": "PREUZETA",
    "idKorisnika": 9,
    "sifraUlaznice": "PREM_NG_002",
    "izvodaciIds": [
        1
    ],
    "oglasiIds": []
}`

<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>



### /api/preference/oglasi/kreiraj (POST)

Opis: Kreiranje oglasa prijavljanog korisnika

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
    "ulaznicaId": 1
}`

<br/>

Slučaj 1 = 201 CREATED:

Resbody (JSON):
`{
    "idOglasa": 7,
    "status": "AKTIVAN",
    "korisnikId": 9,
    "ulaznicaId": 2
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>



### /api/preference/transakcije/provedene (GET)

Opis: Vracanje korisnikovih zavrsenih (povijesti) transakcija

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
 TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>



### /api/preference/oglasi/aktivni (GET)

Opis: Vraca listu aktivnih oglasa koje je korisnik objavio

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{}`


<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
    "idOglasa": 90,
    "status": "AKTIVAN",
    "korisnikId": 12,
    "ulaznicaId": 15,
    "datumKoncerta": "2025-03-29",
    "lokacijaKoncerta": "Zagreb, Arena Zagreb",
    "odabranaZona": "GALERIJA",
    "vrstaUlaznice": "STUDENT",
    "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/192/19299_marketing_banner_1522x682_1729596298.png?v=1729596299",
    "urlInfo": "https://www.entrio.hr/event/bijelo-dugme-turneja-dozivjeti-stotu-arena-zagreb-19299",
    "statusUlaznice": "PREUZETA",
    "sifraUlaznice": "STU_ZA_005",
    "idKorisnika": 12,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": null,
    "izvodaci": [
        {
            "idIzvodaca": 2,
            "imeIzvodaca": "Bijelo",
            "prezimeIzvodaca": "Dugme",
            "starostIzvodaca": 60,
            "zanrId": 2,
            "fotoIzvodaca": "https://example.com/rock_image.jpg",
            "korisniciKojiSlusajuIds": []
        }
    ]
}
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/preference/korisnici/aktivni-id (GET)

Opis: Vraca id trenutno prijavljenog korisnika

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`9`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### /api/preference/korisnici/ulaznice (GET)

Opis: Vraca sve preuzete ulaznice trenutno prijavljenog korisnika

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idUlaznice": 1,
        "datumKoncerta": "2025-03-22",
        "lokacijaKoncerta": "Nova Gorica",
        "odabranaZona": "VIP_LOZA",
        "vrstaUlaznice": "VIP",
        "urlSlika": "https://cdn.entr.io/images/events/campaigns/organizer_uploads/222/22266_marketing_banner_1522x682_1734094814.png?v=1734094814",
        "urlInfo": "https://www.entrio.hr/event/ceca-u-novoj-gorici-22266",
        "status": "PREUZETA",
        "idKorisnika": 9,
        "sifraUlaznice": "VIP_NG_001",
        "izvodaciIds": [
            1
        ],
        "oglasiIds": [
            6
        ]
    },
    ...
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### /api/preference/korisnici/update-info (PATCH)

Opis: Ažuriranje informacija o korisniku (ako ne želite ažurirati šaljete NULL vrijednost)

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
  "imeKorisnika": "Ivan",
  "prezimeKorisnika": null,
  "brMobKorisnika": "123456789",
  "prikazujObavijesti": false
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
    "idKorisnika": 1,
    "imeKorisnika": "Ivan",
    "prezimeKorisnika": "Kanjuh",
    "emailKorisnika": "ivan.kanjuh6@gmail.com",
    "brMobKorisnika": "123456789",
    "fotoKorisnika": "https://lh3.googleusercontent.com/a/ACg8ocI2s90K-_mML9Zw5llzX-fEz7a_Nnq8Csgg-djd_JEPGtUST50q=s96-c",
    "googleId": "107577287352299440903",
    "prikazujObavijesti": false,
    "omiljeniIzvodaciIds": [],
    "oglasiIds": [
        1,
        2,
        3
    ],
    "omiljeniZanroviIds": [
        1,
        2,
    ],
    "roleIds": [
        1
    ]
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/preference/korisnici/izbrisi (DELETE)

Opis: Brisanje korisničkog računa trenutno prijavljenog korisnika (brišu se i svi njegovi oglasi i transakcije,a preuzete ulaznice se vraćaju na nepreuzete)

Reqhead (JSON): `{
  "Authorization": Bearer ${accessToken},
  "Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 204 OK, NO CONTENT:

Resbody (JSON):
`{}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### api/preference/obavijesti (GET)

Opis: Dohvaća listu svih korisnikovih obavijesti 

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`[
    {
        "idObavijesti": 2,
        "zanrId": null,
        "oglasId": 4,
        "transakcijaId": 10,
        "korisnikId": 5,
        "obavijestType": "ODBIO"
    },
    {
        "idObavijesti": 3,
        "zanrId": 2,
        "oglasId": 5,
        "transakcijaId": null,
        "korisnikId": 5,
        "obavijestType": "OGLAS"
    }
]`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### api/obavijesti/izbrisi/{id} (GET)

Opis: Brisanje obavijesti sa određenim id-jem

Reqhead (JSON): `{
"Authorization": Bearer ${accessToken},
"Content-Type": "application/json"
}`

Reqbody (JSON):
`{
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>


### ...

...

## TBA

### /api/korisnici/{id} (POST)

Opis: uređivanje podataka korisničkoga profila

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/korisnici/{id} (DELETE)

Opis: deaktivacija/brisanje korisničkoga profila

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/grupe/{id} (GET)

Opis: pregledavanje grupe korisnika

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/oglasi/{id} (POST)

Opis: uređivanje oglasa

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/oglasi/{id} (DELETE)

Opis: brisanje oglasa

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/grupe/{id} (POST)

Opis: dodavanje korisnika u grupu

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/grupe (GET)

Opis: pregledavanje svih grupa korisnika

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/grupe/{id} (POST)

Opis: uređivanje grupe korisnika

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

### /api/grupe/{id} (DELETE)

Opis: brisanje grupe korisnika

Reqhead (JSON): `{
TO-DO
}`

Reqbody (JSON):
`{
TO-DO
}`

<br/>

Slučaj 1 = 200 OK:

Resbody (JSON):
`{
TO-DO
}`


<br/>

Slučaj 2 = 500 Internal Server Error:

Resbody (JSON):
`{
TO-DO
}`

<br/>
<br/>

# Klijent

| **Klijentska ruta** | **Uloge koje imaju dopuštenje** | **Funkcionalnosti** |
|:---:|:---:|:---:|
| **_/ (početna)_** | neregistrirani korisnik, registrirani korisnik, administrator | Registracija/Prijava (UC1/UC2), Pregledaj profil (UC3), Kreiraj oglas (UC10), Pretraži oglase (UC14), Pregledaj oglas (UC15) |
| Direktan pristup /user, /group, /admin |  |  |
| Pregled oglasa | - \|\| - | Lajkaj oglas, Ignoriraj oglas, Prikaži vremensku prognozu (UC16), Pregledaj tuđi korisnički profil (UC22) |
| . |  |  |
| **_/user (korisnička)_** | registrirani korisnik | - |
| Default = Korisnički podaci | - \|\| - | Logout (UC2),Uredi podatke (UC4), Uredi preferencije (UC5), Obriši profil (UC7) |
| Ulaznice | - \|\| - | Pregledaj sve ulaznice, Dodaj ulaznicu (UC6),  |
| Oglasi | - \|\| - | Pregledaj sve oglase, Uredi oglas (UC12), Obriši oglas (UC13), Pregledaj povijest transakcija, Koš za smeće oglasa |
| . |  |  |
| **_/viewuser (tuđi korisnik)_** | registrirani korisnik | Prati korisnika (UC23), Dodaj u grupu (UC27) |
| . |  |  |
| **_/group (grupna)_** | registrirani korisnik | Pregledaj popis grupa, Pregledaj sve grupne transakcije |
| Pregled određene grupe | - \|\| - | Uredi grupu (UC25), Obriši grupu (UC26), Dodaj korisnika u grupu (UC27), Pregledaj aktivne grupne transakcije |
| . |  |  |
| **_/admin (administratorska)_** | administrator | Kreiraj izvještaj (UC9) |
| . |  |  |
| **_Cijela aplikacija_** | registrirani korisnik | Obavijesti korisnika o novom događaju (UC11), Obavijesti o uspješno obavljenoj transakciji |