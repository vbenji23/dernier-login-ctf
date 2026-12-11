# Dernier Login — CTF d'analyse de serveur

Cette nuit, le serveur de suivi de colis de **Lumen Logistique** (une entreprise fictive) a été piraté.
Le joueur arrive en root sur une copie figée de la machine. Avec un faux terminal Linux, il fouille les journaux, les comptes, les processus, le réseau et les tâches planifiées, pour reconstituer l'attaque et remplir un rapport d'incident de **12 questions**.

## Jouer

Ouvre `index.html` dans un navigateur, ou utilise la version GitHub Pages. Le jeu ne demande ni installation ni serveur.

https://vbenji23.github.io/dernier-login-ctf/ liens web github pages 

## Ce que le jeu fait travailler

- Lecture de journaux Apache et `auth.log`, et comptage avec `cut | sort | uniq -c`
- Repérage d'un webshell et d'une faille d'envoi de fichiers (CWE)
- Élévation de privilèges par une règle `sudo` trop large
- Persistance : comptes cachés, clés SSH, tâches cron
- Processus déguisés, `/proc`, connexions réseau (`ps`, `ss`)
- Analyse rapide d'un binaire (`strings`) et décodage (Base64, ROT13)
- Traces d'exfiltration

## Commandes du terminal

`ls`, `cd`, `cat`, `head`, `tail`, `grep`, `find`, `file`, `strings`, `base64 -d`, `cut`, `sort`, `uniq`, `wc`, `awk`, `ps`, `ss`, `netstat`, `last`, `who`, `w`, `readlink`, `crontab -l`, `history`… Les pipes `|` fonctionnent, et Tab complète les noms. Tape `help` dans le jeu pour la liste complète.

## Règles

- 100 points par preuve, et 70 si l'indice a été ouvert.
- Les réponses sont vérifiées par empreinte SHA-256 : elles ne sont écrites en clair nulle part dans le code.
- La progression est enregistrée dans le navigateur.

Toutes les adresses IP appartiennent aux plages réservées à la documentation (RFC 5737). L'entreprise, les personnes et les données sont inventées.

*Pas de solution ni de write-up publiés : à toi de mener l'enquête.*
