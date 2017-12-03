## 1.1. Célkitűzés

### 1.1.1. Projektindító dokumentum

**Ez egy egyszerű, de nagyszerű tanulmányi rendszer oldala.**

Regisztráció után a felhasználó **beléphet a rendszerbe**, és utána fel tudja venni a számára megfelelő **szakot**.

Egy felhasználó **több szakot is felvehet**, ha úgy érzi, hogy párhuzamosan több szakot is képes teljesíteni

A felhasználó a **szakok listáját szűrheti**, hogy csak a felvett szakokat lássa, ha annyira sok szakot venne fel.

A felhasználó ha felvette az adott szakot, **fel tudja venni az adott szakhoz tartozó tárgyak kurzusait**, azokat , amelyek számára a legmegfelelőbb.

A felhasználó az **adott kurzuson belül** megtekintheti a **kurzus adatait**.

A kurzus adatainál a felhasználó megtaláltja a **hallgatók listáját**, a kurzus **limitét**, **jegyét**, illetve **egyéb megjegyzést**.

A felhasználó a tárgyak listájánál is tud **szűrni** a sajátjaira

A **moderátorok** egy nem szalonképesnek ítélt képet **priváttá tehetnek**, amely többé nem állítható vissza publikusra a felhasználó által.

Az **adminisztrátor** ezen felül **adhat vagy elvehet moderátori jogot**.

### 1.1.2. Funkcionális elvárások

* Regisztráció
* Publikus galériák, képek listázása
* Galériák, képek közti keresés (kulcsszó, dátum, név alapján)
* Találatok rendezése
* Felhasználók listázása
* Felhasználó adatlapjának megtekintése a galériáival és kedvelt képeivel
* Kép megtekintéseinek és kedveléseinek megjelenítése
* Képeknél kulcsszavak megjelenítése
* Kulcsszavakhoz tartozó galériák és képek listázása
* ~~Legtöbbet használt kulcsszavak listázása~~

#### Tagok által elérhető funkciók

* Saját galériák böngészése
* Galéria létrehozása, módosítása, törlése
* Galériához tartozhat:
  - név
  - leírás
  - dátum (tól-ig)
  - kulcsszavak
* A galéria lehet publikus vagy privát
  - A láthatóság állítása esetén a képeinek láthatósága is módosul


* Kép feltöltése galériába, kép módosítása, törlése
* Több kép feltöltése egyszerre
  - egyenként
  - zip állományban
* Egy képhez tartozhat:
  - cím
  - leírás
  - dátum - exif adatból automatikusan beállítódik
  - kulcsszavak
  - ~~személynevek (a képbeli pozícióval együtt tárolva)~~
    * ~~a képen kattintva kijelölhető az adott személy~~
* Egy kép lehet publikus vagy privát
  - Publikus galériában néhány kép priváttá tehető
  - Privát galériában néhány kép publikussá tehető
* ~~Képek keresése személyek alapján~~

#### Moderátorok által elérhető funkciók

* Nem szalonképes publikus képek véglegesen priváttá állítása

#### Adminisztrátor

* Felhasználóknak moderátori jog adása
* Felhasználóktól moderátori jog elvétele

### 1.1.3. Nem funkcionális elvárások

* Felhasználóbarát, egyszerű, letisztult felület
* Keresési eredmények gyors megjelenítése
* Jelszavas azonosítás, jelszavak biztonságos tárolása
* Feltöltött képekhez közepes méretű és thumbnail képek generálása
* Privát képek biztonságos elrejtése a látogatók elől

## 1.2. Szakterületi fogalomjegyzék

* **galéria**: összefüggő képek csoportja
* **kulcsszó**: egy rövid (1-2 szavas) kifejezés, amely összefüggésbe hozható egy galériával vagy képpel
* **.zip fájl**: tömörített, több fájlt összefogó archívum
* **exif adat**: képfájlokban lévő, a képre vonatkozó információk

## 1.3. Use-case modell

### 1.3.1. Szerepkörök

* **vendég**: nem regisztrált látogató, a publikus galériákat böngészheti
* **tag**: regisztrált és bejelentkezett látogató, aki saját galériáit menedzselheti, és kedvelhet képeket
* **moderátor**: ellenőrzi a publikus képeket, és elrejtheti a nem megfelelőeket
* **adminisztrátor**: moderátori jogot adhat vagy elvehet

## 1.3.2. Use-case modell

![Use-case diagram](images/usecase.png)

### 1.3.3. Képfeltöltés menete

![Képfeltöltés menete](images/story.png)
