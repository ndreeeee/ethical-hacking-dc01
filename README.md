# Studio delle Tecniche di Penetration Testing su DC-01

Documentazione tecnica dell'attività di penetration testing condotta in ambiente controllato sulla macchina virtuale vulnerabile **DC-01** (VulnHub), svolta nell'ambito del Corso di Laurea Magistrale in Ingegneria Informatica e dell'Automazione presso l'**Università Politecnica delle Marche** (A.A. 2024-2025).

- **Docente:** Prof. Gianluca Bonifazi
- **Studenti:** Andrea Altieri, Andrea Flaiani

---

## Panoramica del Progetto

L'esercitazione ha simulato un attacco informatico con approccio **Black Box** contro la macchina target **DC-1** (Debian GNU/Linux 7, 32-bit), utilizzando una macchina attaccante **Kali Linux** in rete isolata (**Host-Only** su VirtualBox / VMware Workstation).

L'obiettivo finale della challenge consiste nel compromettere il sistema, ottenere i privilegi di `root` e leggere la flag finale (`/root/thefinalflag.txt`), documentando tutte le fasi del penetration test secondo la metodologia standard.

---

## Metodologia e Fasi del Penetration Test

### 1. Pre-engagement Interactions
- **Ambiente di lavoro:** Rete locale isolata Host-Only (`192.168.56.0/24` / `192.168.58.0/24`).
- **Target in scope:** Intera macchina DC-01, tutti i servizi esposti (HTTP, SSH, RPC) e il CMS Drupal 7.
- **Tipologia di test:** Black Box, senza credenziali o informazioni preliminari.

### 2. Information Gathering
- **Ricognizione passiva:** Analisi della documentazione ufficiale su VulnHub (autore DCAU, rilascio 28 febbraio 2019, 5 flag distribuite nel sistema).
- **Ricognizione attiva:**
  - **Nmap** (`nmap -sV -sC -O -sS`): individuazione delle porte aperte:
    - `22/tcp`: OpenSSH 6.0p1 Debian 4+deb7u7
    - `80/tcp`: Apache httpd 2.2.22 (Debian) con **Drupal 7**
    - `111/tcp`: RPCBind v2-4 (e servizio dinamico `status` su porta elevata)
    - `4444/tcp`: servizio non identificato (`krb524?`)
  - **Gobuster**: enumerazione delle directory e dei file del sito web (`/robots.txt`, `/includes/`, `/modules/`, `/user`, `/node`, ecc.).
  - **User Enumeration:** verifica dell'esistenza dell'utente `admin` tramite la funzionalità di recupero password di Drupal.

### 3. Vulnerability Analysis
Scansione automatizzata tramite **Nessus Essentials** (33 vulnerabilità rilevate) e analisi manuale delle CVE principali:
- **Sistema Operativo:** Debian 7 (Wheezy) End-of-Life (EOL).
- **Drupal 7:**
  - `CVE-2014-3704` (**Drupalgeddon 1**, CVSS 9.8) – SQL Injection pre-autenticazione.
  - `CVE-2018-7600` (**Drupalgeddon 2**, CVSS 9.8) – Remote Code Execution (RCE) non autenticata.
  - `CVE-2018-7602` / `CVE-2019-6340` (CVSS 9.8).
- **Apache 2.2.22 & PHP 5.4.x:** componenti obsoleti soggetti a multiple vulnerabilità critiche (es. `CVE-2017-15715`, `CVE-2015-8605`).

### 4. Exploitation
Sono stati dimostrati due vettori di accesso iniziale:
1. **Drupalgeddon 1 (`CVE-2014-3704`):** modifica della password dell'utente `admin` tramite exploit Python (`34984.py`), accesso al pannello amministrativo, lettura di `flag 3` e caricamento di un modulo malevolo (`shell-7.x-1.0-beta5.tar.gz`) per ottenere una web shell e successivamente una reverse shell via `netcat` come `www-data`.
2. **Drupalgeddon 2 (`CVE-2018-7600`):** sfruttamento tramite **Metasploit** (`exploit/unix/webapp/drupal/drupalgeddon2`) per ottenere direttamente una sessione **Meterpreter** in `/var/www` e leggere `flag1.txt`.

### 5. Post-Exploitation e Privilege Escalation
- **Flag 2 & Database Dumping:** individuazione delle credenziali MySQL in `/var/www/sites/default/settings.php` (`dbuser` / `R0ck3t`) ed estrazione della tabella `users` dal database `drupaldb`.
- **Lateral Movement:** lettura di `/etc/shadow` sfruttando il bit **SUID** su `/usr/bin/find`, estrazione dell'hash SHA-512 dell'utente `flag4`, cracking tramite **John the Ripper** (`rockyou.txt` → password `orange`) e accesso SSH come `flag4`.
- **Enumerazione automatica:** utilizzo di `linpeas.sh` (PEASS-ng) e `linux-exploit-suggester`.
- **Privilege Escalation a `root`:**
  - Sfruttamento diretto di `/usr/bin/find` con permesso SUID (`/usr/bin/find . -exec /bin/sh \; -quit`) e cattura della flag finale `/root/thefinalflag.txt`.
  - Analisi sperimentale di **DirtyCow (`CVE-2016-5195`)** e delle motivazioni tecniche del mancato funzionamento persistente su `/etc/passwd` nell'ambiente di test.
- **Persistenza:** creazione di una backdoor `netcat` sulla porta `4443` (`/root/univpm/backdoor.sh`) resa persistente al riavvio tramite `/etc/rc.local`.

---

## Analisi dei Rischi e Raccomandazioni

| Categoria | Rischio | Raccomandazione Principale |
| :--- | :--- | :--- |
| **Software obsoleto** | Critico | Aggiornare OS, Apache, PHP e OpenSSH; dismettere componenti EOL |
| **Web Application (Drupal)** | Critico | Aggiornare il CMS, disabilitare l'installazione di moduli da backend, usare un WAF |
| **Servizi non filtrati** | Medio/Alto | Chiudere le porte inutilizzate e applicare firewall / segmentazione di rete |
| **Gestione privilegi** | Critico | Applicare il principio del minimo privilegio, verificare i binari SUID, introdurre EDR e logging centralizzato |

---

## Note Etiche

Tutte le attività descritte sono state eseguite esclusivamente a scopo didattico in un ambiente virtualizzato, isolato e privo di dati sensibili o connessioni a infrastrutture di produzione.
