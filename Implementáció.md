## 3.1. Fejlesztőkörnyezet

### Felhasznált eszközök

* [**Git**](https://git-scm.com/) verziókezelő
* [**Node.js**](https://nodejs.org/en/download/current/) Javascript környezet
* [**Github**](https://github.com/) a projekt közzétételéhez

### Fejlesztőkörnyezet felállítása

1. [Git](https://git-scm.com/) verziókezelő telepítése  
   _[Githubon](https://github.com/) történő regisztráció ajánlott_
2. [Node.js](https://nodejs.org) környezet telepítése
3. Projekt klónozása lokális gépre: `git clone https://github.com/EroniX/Venus.git`
4. A kívánt adatbázisdriver telepítés, illetve beüzemelése`  
5. A projektkönyvtárban a függőségek telepítése: `npm install`  
6. App indítása: `npm start` 


## 3.2. Könyvtárstruktúra

- `backend` Backend megvalósítása logika
   - `dal` Database Acces Layer
	  - `model` Adatbázismodellek megvalósítása
      - `repository` Adatbázismodellek interfészei
   - `logic` Az alkalmazás logikájának megvalósítása
	  - `dto` Data Transfer Object, adatbázismodellek adatainak szállítása
	  - `exceptions` Kivételek kezelése
	  - `security` Biztonság kezelése
	  - `service` Service réteg megvalósítása
   - `web` Bejövő kérések figyelése   
      - `Api` Komponensek
      - `Config`Az app működését befolyásoló konfigurációs fájlok
- `frontend` Frontend megvalósítása
	- `node-modules` Modulok
   - `app` Webes felületek
	- `model` A modellek megvalósítása frontend oldalon
	- `helpers` Adatbázis seederek, példa/tesztadatok beszúrása
	- `config`Az app müködését befolyásoló konfigurációs fájlok
	- `pages` Oldalak megvalósítása frontend oldalon
	- `services` Szolgáltatás megvalósítása