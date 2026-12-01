<div align="center">

# Studio delle tecniche di penetration testing su DC-01

[![Target](https://img.shields.io/badge/Target-VulnHub%20DC--01-red?style=for-the-badge&logo=linux&logoColor=white)](https://www.vulnhub.com/entry/dc-1,292/)
[![OS](https://img.shields.io/badge/Attacker-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![CMS](https://img.shields.io/badge/CMS-Drupal%207-0678BE?style=for-the-badge&logo=drupal&logoColor=white)](https://www.drupal.org/)
[![Metasploit](https://img.shields.io/badge/Framework-Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)](https://www.metasploit.com/)
[![UNIVPM](https://img.shields.io/badge/Università-Politecnica%20delle%20Marche-004B87?style=for-the-badge)](https://www.univpm.it/)

**Documentazione tecnica dell'attività di penetration testing condotta in ambiente controllato sulla macchina virtuale vulnerabile DC-01 (VulnHub)**  
Corso di Laurea Magistrale in Ingegneria Informatica e dell'Automazione — A.A. 2024-2025

[Leggi il report completo (PDF)](./Report_Ethical_Hacking.pdf)

</div>

---

- **Docente:** Prof. Gianluca Bonifazi
- **Studenti:** Andrea Altieri, Andrea Flaiani

## Panoramica del progetto

L'esercitazione ha simulato un attacco informatico con approccio *black box* contro la macchina target **DC-1** (Debian GNU/Linux 7, 32-bit), utilizzando una macchina attaccante **Kali Linux** in rete isolata (*host-only* su VirtualBox / VMware Workstation).

L'obiettivo finale della challenge consiste nel compromettere il sistema, ottenere i privilegi di `root` e leggere la flag finale (`/root/thefinalflag.txt`), documentando tutte le fasi del penetration test secondo la metodologia standard. Il resoconto dettagliato di tutte le attività svolte è disponibile nel documento [`Report_Ethical_Hacking.pdf`](./Report_Ethical_Hacking.pdf).

---

## Metodologia e fasi del penetration test

### 1. Attività preliminari (pre-engagement)
- **Ambiente di lavoro:** rete locale isolata *host-only* (`192.168.56.0/24` / `192.168.58.0/24`).
- **Target in scope:** intera macchina DC-01, tutti i servizi esposti (HTTP, SSH, RPC) e il CMS Drupal 7.
- **Tipologia di test:** *black box*, senza credenziali o informazioni preliminari.

### 2. Raccolta delle informazioni (information gathering)
- **Ricognizione passiva:** analisi della documentazione ufficiale su VulnHub (autore DCAU, rilascio 28 febbraio 2019, 5 flag distribuite nel sistema).
- **Ricognizione attiva:**
  - `nmap` (`nmap -sV -sC -O -sS`): individuazione delle porte aperte:
    - `22/tcp`: OpenSSH 6.0p1 Debian 4+deb7u7
    - `80/tcp`: Apache httpd 2.2.22 (Debian) con **Drupal 7**
    - `111/tcp`: RPCBind v2-4 (e servizio dinamico `status` su porta elevata)
    - `4444/tcp`: servizio non identificato (`krb524?`)
  - `gobuster`: enumerazione delle directory e dei file del sito web (`/robots.txt`, `/includes/`, `/modules/`, `/user`, `/node`, ecc.).
  - **Enumerazione degli utenti:** verifica dell'esistenza dell'utente `admin` tramite la funzionalità di recupero password di Drupal.

### 3. Analisi delle vulnerabilità (vulnerability analysis)
Scansione automatizzata tramite **Nessus Essentials** (33 vulnerabilità rilevate) e analisi manuale delle CVE principali:
- **Sistema operativo:** Debian 7 (Wheezy) *end-of-life* (EOL).
- **Drupal 7:**
  - `CVE-2014-3704` (**Drupalgeddon 1**, CVSS 9.8) – SQL Injection pre-autenticazione.
  - `CVE-2018-7600` (**Drupalgeddon 2**, CVSS 9.8) – Remote Code Execution (RCE) non autenticata.
  - `CVE-2018-7602` / `CVE-2019-6340` (CVSS 9.8).
- **Apache 2.2.22 e PHP 5.4.x:** componenti obsoleti soggetti a molteplici vulnerabilità critiche (es. `CVE-2017-15715`, `CVE-2015-8605`).

### 4. Sfruttamento (exploitation)
Sono stati dimostrati due vettori di accesso iniziale:
1. **Drupalgeddon 1 (`CVE-2014-3704`):** modifica della password dell'utente `admin` tramite exploit Python (`34984.py`), accesso al pannello amministrativo, lettura di `flag 3` e caricamento di un modulo malevolo (`shell-7.x-1.0-beta5.tar.gz`) per ottenere una web shell e successivamente una reverse shell via `netcat` come `www-data`.
2. **Drupalgeddon 2 (`CVE-2018-7600`):** sfruttamento tramite **Metasploit** (`exploit/unix/webapp/drupal/drupalgeddon2`) per ottenere direttamente una sessione **Meterpreter** in `/var/www` e leggere `flag1.txt`.

### 5. Post-exploitation e privilege escalation
- **Flag 2 e dump del database:** individuazione delle credenziali MySQL in `/var/www/sites/default/settings.php` (`dbuser` / `R0ck3t`) ed estrazione della tabella `users` dal database `drupaldb`.
- **Movimento laterale:** lettura di `/etc/shadow` sfruttando il bit **SUID** su `/usr/bin/find`, estrazione dell'hash SHA-512 dell'utente `flag4`, cracking tramite **John the Ripper** (`rockyou.txt` → password `orange`) e accesso SSH come `flag4`.
- **Enumerazione automatica:** utilizzo di `linpeas.sh` (PEASS-ng) e `linux-exploit-suggester`.
- **Privilege escalation a `root`:**
  - sfruttamento diretto di `/usr/bin/find` con permesso SUID (`/usr/bin/find . -exec /bin/sh \; -quit`) e cattura della flag finale `/root/thefinalflag.txt`;
  - analisi sperimentale di **DirtyCow (`CVE-2016-5195`)** e delle motivazioni tecniche del mancato funzionamento persistente su `/etc/passwd` nell'ambiente di test.
- **Persistenza:** creazione di una backdoor `netcat` sulla porta `4443` (`/root/univpm/backdoor.sh`) resa persistente al riavvio tramite `/etc/rc.local`.

---

## Analisi dei rischi e raccomandazioni

La Tabella 1 riassume le principali criticità emerse durante l'attività di penetration testing e le relative misure di mitigazione consigliate.

| Categoria | Rischio | Raccomandazione principale |
| :--- | :--- | :--- |
| **Software obsoleto** | Critico | Aggiornare OS, Apache, PHP e OpenSSH; dismettere componenti EOL |
| **Web application (Drupal)** | Critico | Aggiornare il CMS, disabilitare l'installazione di moduli da backend, usare un WAF |
| **Servizi non filtrati** | Medio/Alto | Chiudere le porte inutilizzate e applicare firewall / segmentazione di rete |
| **Gestione privilegi** | Critico | Applicare il principio del minimo privilegio, verificare i binari SUID, introdurre EDR e logging centralizzato |

*Tabella 1: Riepilogo dei rischi individuati e delle raccomandazioni di sicurezza.*

---

## Note etiche

Tutte le attività descritte sono state eseguite esclusivamente a scopo didattico in un ambiente virtualizzato, isolato e privo di dati sensibili o connessioni a infrastrutture di produzione.
