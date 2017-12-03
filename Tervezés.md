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
- `GET /api/user/login` Bejelentkező oldal
- `POST /login` Bejelentkezés
- `GET /api/user//logout` Kijelentkezés
- `GET /api/user//register` Regisztrációs oldal
- `POST /api/user//register` Regisztrációs adatok elküldése

- `GET /api/subject//subject` Tárgyak listázása
- `GET /api/course//course-create/` kurzus hozzáadása oldal
- `POST /api/course//course-create/` új kurzus adatainak elküldése
- `GET /api/training/training` szakok listázása 
- `GET /api/semester//semester` szemeszter listázása
- `POST /api/training/register` szak felvétele
- `POST /api/semester/register` szemeszter felvétele
- `POST /api/semester//unregister` szak leadása
- `POST /api/user/semester/unregister` szemeszter leadása
- `GET /api/course/user-course-list/` adott kurzus hallgatóinak listázása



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





