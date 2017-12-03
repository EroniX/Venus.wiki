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
- `POST /api/user/login` Bejelentkezés
- `POST/api/user/logout` Kijelentkezés
- `POST /api/user/register` Regisztrációs adatok elküldése
- `POST/api/subject/create` Tárgyak létrehozása
- `POST /api/course/course-create/` új kurzus adatainak elküldése
- `POST/api/training/training` szakok létrehozása
- `POST/api/semester/semester` szemeszter létrehozása
- `POST /api/training/register` szak felvétele
- `POST /api/semester/register` szemeszter felvétele
- `POST /api/semester/unregister` szak leadása
- `POST /api/user/semester/unregister` szemeszter leadása
- `GET /api/course/user-course-list/` adott kurzus hallgatóinak listázása
- `GET /api/course` kurzusok listázása
- `GET /api/training` szakok listázása
- `GET /api/semester` szemeszterek listázása

## 2.2.1 URL

- `user/login`
- `user/register` 
- `user/logout` 
- `training/register` 
- `training/unregister`
- `semester/register`
- `semester/unregister`
- `subject/find-all`
- `course/list`
- `course/create`
- `user-course/create`
- `user-course/delete`
- `user-course/mark`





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





