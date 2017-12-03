## 2.1. Oldaltérkép

- Főoldal
- Adminisztráció
  - Szak megtekintése
  - Szemeszter megtekintése
- Tárgyak böngészése
  - Kurzusok megtekintése
- Kijelentkezés
- Regisztráció
- Bejelentkezés

### Bejelentkezett felhasználóknak

- Saját tárgyak böngészése
  - kurzusok adatainak megtekintése
- Saját szakok böngészése
- Saját szemeszterek böngészése
- Kijelentkezés

## 2.2. Végpontok

- `GET /` Főoldal
- `GET /login` Bejelentkező oldal
- `POST /login` Bejelentkezés
- `GET /logout` Kijelentkezés
- `GET /register` Regisztrációs oldal
- `POST /register` Regisztrációs adatok elküldése

- `GET /subject` Tárgyak listázása
- `GET /course-create/` kurzus hozzáadása oldal
- `POST /course-create/` új kurzus adatainak elküldése
- `GET /training` szakok listázása 
- `GET /semester` szemeszter listázása
- `POST /training/register` szak felvétele
- `POST /semester/register` szemeszter felvétele
- `POST /training/unregister` szak leadása
- `POST /semester/unregister` szemeszter leadása
- `GET /user-course-list/:id` adott kurzus hallgatóinak listázása



## 2.3. Design

**Főoldal**

![Főoldal](images/page-main.png)

**Belépés** 

![Login](https://github.com/Tomizzje/pictures/blob/master/login.PNG)

**Regisztráció oldal** 

![Regisztráció oldal](https://github.com/Tomizzje/pictures/blob/master/register.PNG)

**Szakok oldal** 

![Szakok oldal](https://github.com/Tomizzje/pictures/blob/master/training.PNG)

**Tárgyak **

![Tárgyak oldal](https://github.com/Tomizzje/pictures/blob/master/subject.PNG)

**Kurzusok**

![Kurzusok oldal](https://github.com/Tomizzje/pictures/blob/master/course_details.PNG)

**Új kurzus**

![Új kurzus oldal](https://github.com/Tomizzje/pictures/blob/master/new_course.PNG)





