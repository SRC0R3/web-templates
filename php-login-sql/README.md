# PHP Login mit SQL

Dies ist ein Projekt, das ein einfaches Login-System mit PHP und einer MySQL/MariaDB-Datenbank enthält. Die Hauptdateien des Projekts sind `index.html`, `authenticate.php`, `home.php`, `profile.php`, `logout.php` und `style.css`.

## Beschreibung

In diesem Ordner befindet sich ein einfaches Login-Formular. Die Zugangsdaten werden per Prepared Statement gegen die Tabelle `accounts` geprüft, Passwörter sind mit `password_hash` gespeichert. Nach dem Login gibt es eine Startseite und eine Profilseite, die nur mit aktiver Session erreichbar sind.

Ursprünglich lag das Projekt im eigenen Repository `php-loging-with-sql`, die Commit-Historie wurde übernommen.

## Installation

1. Klone das Repository:
   ```bash
   git clone https://github.com/SRC0R3/web-templates.git
   ```

2. Lege die Datenbank an:
   ```bash
   mysql -u root -p
   ```
   ```sql
   CREATE DATABASE phplogin;
   USE phplogin;

   CREATE TABLE IF NOT EXISTS `accounts` (
     `id` int(11) NOT NULL AUTO_INCREMENT,
     `username` varchar(50) NOT NULL,
     `password` varchar(255) NOT NULL,
     `email` varchar(100) NOT NULL,
     PRIMARY KEY (`id`)
   ) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

   INSERT INTO `accounts` (`id`, `username`, `password`, `email`)
   VALUES (1, 'test', '$2y$10$SfhYIDtn.iOuCW7zfoFLuuZHX6lja4lF4XA4JqNmpiH/.P3zB8JCa', 'test@test.com');
   ```
   Passwörter werden als Hash gespeichert. Einen eigenen Hash erzeugst du z. B. mit:
   ```bash
   php -r "echo password_hash('deinPasswort', PASSWORD_DEFAULT);"
   ```

3. Trage bei Bedarf deine Datenbank-Zugangsdaten in `authenticate.php` und `profile.php` ein und lege den Ordner `php-login-sql` auf einen Webserver mit PHP.

## Hinweis

Das Template ist ein Lernbeispiel und nicht für den produktiven Einsatz gedacht.
