# Pub backend felhasználói dokumentáció

```bash
cd api
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
```

## Végpontok

| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /drinks | GET | nem | read | Italok lekérése |
| /drink | GET | nem | read | Egy ital lekérése |
| /newdrink | POST | nem | create |  Új ital felvétele |
| /updatedrink | UPDATE | nem | update | Ital frissítése |
| /deletedrink | DELETE | nem | delete | Ital törlése|


| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /packages| GET| nem | read | Csomagolások lekérdezése |
| /create | POST | nem | create | Csomagolás létrehozása| 

| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /types | GET | nem | read | Típusok lekérdezése |
| /newtype | POST | nem | create | Új típus felvétele |
| /updatetype/{id} | PUT | nem | create | Típus módosítása |
| /deletetype/{id} | DELETE | nem | Típus törlése |

| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /packages | GET | nem | read | Csomagok lekérdezése |
| /newpackage | POST | nem | create | Új csomag felvétele |
| /updatepackage/{id} | PUT | nem | create | Csomag módosítása |
| /deletepackage/{id} | DELETE | nem | Csomag törlése |

## Italok kezelése

### Italok lekérdezés

GET /api/drinks

### Egy ital lekérése

GET /api/drink

Nincs megvalósítva

### Ital felvétele

POST /api/newdrink

A következő mezőket kell megadni: 

* drink 
* amount 
* price
* type - létező típusnév megadása kötelező
* package - létező csomagnév megadása kötelező

## Típusok kezelése

## Csomagok kezelése
