# Lucrarea de laborator nr. 5. Securitatea WordPress
# Covrig Andrei, grupa I2301
# 2026

## Scopul lucrării
Consolidarea celor mai importante practici de securitate în WordPress: gestionarea rolurilor și parolelor, actualizări, hardening de bază (`wp-config.php`, permisiuni, dezactivarea editorului), backup, monitorizarea activității și configurarea pas cu pas a All In One WP Security & Firewall (AIOS) pentru protecție împotriva atacurilor de tip brute-force, WAF de bază și controlul permisiunilor.

## Condiții

### Pasul 1. Pregătirea mediului

Am accesat panoul de administrare al instalării mele locale WordPress și m-am asigurat că folosesc un cont cu rol de administrator. Pentru a putea observa eventualele erori în timpul configurărilor, am activat modul de depanare în fișierul `wp-config.php`, adăugând linia `define('WP_DEBUG', true);` .

### Pasul 2. Gestionarea rolurilor și parolelor

Am creat un utilizator de test cu rolul Autor (pentru verificări ulterioare). Apoi am verificat toți utilizatorii cu rol de administrator și m-am asigurat că fiecare avea o parolă complexă: minim 8 caractere, combinație de litere, cifre și simboluri.

### Pasul 3. Actualizări ale nucleului, temelor și pluginurilor

Am verificat secțiunea `Updates` și am observat câteva actualizări disponibile pentru pluginuri și teme. Le-am instalat pe toate și am activat actualizările automate pentru teme și pluginuri. După actualizare, am verificat funcționalitatea site-ului pentru a mă asigura că nu au apărut incompatibilități.

### Pasul 4. Hardening de bază

Am dezactivat editorul de fișiere din panoul WordPress, adăugând în `wp-config.php` linia `define('DISALLOW_FILE_EDIT', true);`. Am configurat permisiunile corecte pentru fișiere și foldere: `755` pentru directoare și `644` pentru fișiere. Apoi am protejat fișierul `wp-config.php` prin adăugarea în `.htaccess` a regulii:

``` php
<files wp-config.php>
   order allow,deny
   deny from all
</files>
```

### Pasul 5. Instalarea și configurarea inițială a All In One WP Security & Firewall (AIOS)

Am instalat și activat pluginul `All In One WP Security & Firewall`. Am accesat secțiunea pluginului din panoul de administrare și am început configurarea următorilor parametri:

1. *User Login*:
- Am activat Login Lockdown cu setările:
    - `Max Login Attempts`: 5;
    - `Retry Time Period`: 15 min;
    - `Lockout Time`: 30 min.

![user_login](./images/image01.png)

- Am activat `Force Logout` la 24 de ore pentru a preveni sesiunile active pe termen nelimitat.

![force_logout](./images/image02.png)

2. *User Accounts*:
- Am verificat dacă există un utilizator cu numele `admin`. L-am redenumit prin AIOS.

![user_account](./images/image03.png)

3. *User Registration*:
- Am dezactivat auto-aprobarea utilizatorilor noi, pentru a preveni crearea automată de conturi.

![user_registration](./images/image04.png)

4. *Filesystem Security*:
- Am rulat verificarea `File Permissions` și am aplicat recomandările pluginului, evitând setările care ar permite scriere globală.

5. *Firewall*:
- Am activat `Basic Firewall`;
- Am activat protecția împotriva `Bad Query Strings`, `XSS`, `directory browsing`.

6. *Brute Force*:
- Am activat funcția `Rename Login Page`, schimbând URL-ul implicit `/wp-login.php` într-un URL unic. Am salvat noul URL într-un manager de parole, pentru a evita blocarea accidentală.

![brute_force](./images/image05.png)

7. *Scanner / Malware*:
- Am configurat `file change detection` (notificări pe email).

![file_change_detection](./images/image06.png)

8. *Backup*:
- În secțiunea `Database` am creat o copie de rezervă a bazei de date și am salvat-o în afara rădăcinii web. Am configurat și un program de backup.

![backup](./images/image07.png)

9. *Notifications*:
- Am activat notificările pe email pentru evenimente importante: blocări brute force, crearea unui cont admin, modificări de fișiere.

### Pasul 6. Testarea protecției brute-force (pe un utilizator de test)

M-am deconectat din panoul de administrare și am accesat noul URL de autentificare. Am introdus intenționat o parolă greșită de 6 ori pentru utilizatorul de test. După depășirea limitelor, AIOS a activat `Lockdown`-ul, blocând IP-ul meu. 

![lockdown](./images/image08.png)

Am verificat înregistrarea blocării în `WP Security` → `Dashboard / Logs` și am deblocat IP-ul pentru a continua lucrul.

![logs](./images/image09.png)

### Pasul 7. Restaurarea din backup

Pentru a testa mecanismul de backup, am șters o postare de test și o imagine. Apoi am restaurat baza de date folosind fișierul SQL generat anterior. După restaurare, am verificat site-ul și am confirmat că atât postarea, cât și imaginea au fost recuperate corect.

![backup](./images/image10.png)

![backup](./images/image11.png)

## Întrebări de control

1. De ce `DISALLOW_FILE_EDIT` și permisiunile corecte pe `wp-config.php` reduc semnificativ riscul post-exploit?

Setarea `DISALLOW_FILE_EDIT` dezactivează editorul de fișiere din panoul WordPress. Dacă un atacator reușește să obțină acces la un cont administrator, nu va putea modifica direct fișierele temei sau pluginurilor pentru a introduce cod malițios. În plus, permisiunile corecte ale fișierelor limitează posibilitatea de modificare a acestora doar pentru utilizatorii autorizați. De exemplu, fișierele cu permisiunea `644` pot fi modificate doar de proprietar, iar folderele cu permisiunea `755` permit execuția dar nu scrierea pentru alți utilizatori. Astfel se reduce considerabil posibilitatea ca un atacator să altereze fișierele aplicației după compromiterea sistemului.

2. Ce setări ai ales pentru `Login Lockdown/Firewall` și de ce (explică echilibrul între securitate și experiența utilizatorului)?

Pentru protecția autentificării am configurat următoarele valori:

- `Max Login Attempts`: 5;
- `Login Retry Time Period`: 15 min;
- `Lockout Time`: 30 min.

Aceste valori oferă un echilibru între securitate și experiența utilizatorului: protejează eficient împotriva atacurilor brute force, dar nu blochează rapid utilizatorii legitimi care greșesc parola ocazional.

3. Cu ce se deosebesc măsurile de protecție la nivel WordPress (plugin/WAF) față de cele la nivelul serverului web și al sistemului de operare?

Măsurile de securitate la nivel WordPress includ pluginuri de securitate, firewall-uri la nivel de aplicație, autentificare, monitorizarea activității și protecția fișierelor din cadrul aplicației. Aceste mecanisme protejează aplicația web și utilizatorii acesteia.

Securitatea la nivel de server web și sistem de operare este mai fundamentală și include configurarea serverului Apache/Nginx, firewall-ul sistemului, actualizarea sistemului de operare, gestionarea permisiunilor și izolarea proceselor. Dacă serverul este compromis, securitatea WordPress devine insuficientă. Prin urmare, cele două niveluri de securitate trebuie utilizate împreună pentru o protecție completă.

4. Ce trebuie inclus neapărat într-un backup „complet” WordPress și cum verifici dacă restaurarea funcționează cu adevărat?

Un backup complet WordPress trebuie să includă:
- Baza de date MySQL;
- Directorul `wp-content` (teme, pluginuri, uploads)
- Fișierele de configurare.

Pentru verificarea restaurării trebuie realizat un test de recuperare. Se șterg unele date din site și se restaurează backup-ul. Dacă articolele, imaginile și configurațiile reapar corect, atunci backup-ul este funcțional și poate fi utilizat în situații reale de recuperare a sistemului.

## Bibliografie
1. [WordPress Security Guide](https://sucuri.net/guides/wordpress-security/)
2. [OWASP Top Ten Web Application Security Risks](https://owasp.org/www-project-top-ten/)
3. [WordPress Security Guide for Beginners](https://www.wpbeginner.com/wordpress-security/)