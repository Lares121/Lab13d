Laboratorium nr 13D — Stack LEMP + phpMyAdmin z Docker Secrets
Autor: Bartosz Owczarczyk
Przedmiot: Programowanie Aplikacji w Chmurze Obliczeniowej
Środowisko: Windows + Docker Desktop
1. Cel zadania
Modyfikacja rozwiązania LEMP tak, aby wszystkie dane wrażliwe (hasła MySQL) były
skonfigurowane jako Docker secrets, zamiast jako zwykłe zmienne środowiskowe.
2. Na czym polega zmiana
Sekret w Docker Compose to proces dwuetapowy:

top-level secrets — powiązanie nazwy sekretu z plikiem źródłowym,
atrybut secrets w usłudze + użycie zmiennych *_FILE zamiast haseł w jawnej postaci.

Po starcie kontenera Docker montuje zawartość plików sekretów (bind mount) w ścieżce
/run/secrets/<nazwa>. MySQL odczytuje hasło z pliku wskazanego przez zmienną *_FILE.
| Dane                        | Wrażliwe? | Konfiguracja              |
|-----------------------------|:---------:|---------------------------|
| hasło roota MySQL           |    TAK    | secret `db_root_password` |
| hasło użytkownika aplikacji |    TAK    | secret `db_password`      |
| nazwa użytkownika (appuser) |    nie    | zmienna `MYSQL_USER`      |
| nazwa bazy (appdb)          |    nie    | zmienna `MYSQL_DATABASE`  |

3. Struktura projektu
lab13D/
├── docker-compose.yml
├── secrets/
│   ├── db_root_password.txt
│   └── db_password.txt
├── nginx/
│   └── default.conf
├── src/
│   └── index.php
└── README.md
4. Polecenia i wyniki
4.1. Uruchomienie stacku w trybie detach
docker compose up -d
Wynik:
PS C:\Users\DELL\Downloads\lab13D\lab13D> docker compose up -d
[+] up 7/7
 ✔ Network lab13d_frontend     Created                                                            0.1s
 ✔ Network lab13d_backend      Created                                                            0.0s
 ✔ Volume lab13d_dbdata        Created                                                            0.0s
 ✔ Container lab13d_php        Created                                                            0.2s
 ✔ Container lab13d_mysql      Created                                                            0.3s
 ✔ Container lab13d_nginx      Created                                                            0.2s
 ✔ Container lab13d_phpmyadmin Created

4.2. Dowód: sekret został powiązany z usługą przez bind mount
docker compose exec mysql ls -l /run/secrets/
Wynik:
total 0
-rwxrwxrwx 1 root root 10 Jun  6 11:21 db_password
-rwxrwxrwx 1 root root 14 Jun  6 11:21 db_root_password
docker inspect lab13d_mysql --format "{{range .Mounts}}{{.Type}} {{.Destination}}{{println}}{{end}}"
Wynik:
volume /var/lib/mysql
bind /run/secrets/db_root_password
bind /run/secrets/db_password
4.3. Stack LEMP działa i wyświetla stronę PHP
curl.exe http://localhost:4001
Fragment wyniku:
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>Laboratorium 13 - Stack LEMP</title>
</head>
<body>
    <h1>Laboratorium nr 13 — Stack LEMP + phpMyAdmin</h1>
    <p>Autor: Bartosz Owczarczyk</p>
    ...
To, że zwracana jest wyrenderowana strona z tablicą phpinfo(), dowodzi, że Nginx
poprawnie przekazuje zapytania do PHP-FPM przez sieć backend.
4.4. Inicjacja testowej bazy danych
Logowanie do phpMyAdmin (http://localhost:6001):

Serwer: mysql
Użytkownik: root
Hasło: secret_root_pw (= zawartość pliku secrets/db_root_password.txt)

Utworzenie bazy z linii poleceń:
docker exec -it lab13d_mysql mysql -uroot -psecret_root_pw -e "CREATE DATABASE test_lab13d; SHOW DATABASES;"
Wynik:
+--------------------+
| Database           |
+--------------------+
| appdb              |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| test_lab13d        |
+--------------------+
5. Zatrzymanie i sprzątanie

docker compose down
docker compose down -v
6. Podsumowanie

Hasła MySQL (root i użytkownika aplikacyjnego) przeniesiono ze zmiennych
środowiskowych do Docker secrets (db_root_password, db_password).
Sekrety montowane są przez bind mount w /run/secrets/ — potwierdzone w sekcji 4.2.
MySQL odczytuje hasła przez MYSQL_ROOT_PASSWORD_FILE i MYSQL_PASSWORD_FILE.
Stack LEMP działa, wyświetla stronę PHP i pozwala zainicjować testową bazę danych.