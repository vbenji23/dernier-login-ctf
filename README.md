# Dernier Login — CTF d'analyse de serveur

Cette nuit, le serveur de suivi de colis de **Lumen Logistique** (une entreprise fictive) a été piraté, et son assistant IA, LumenBot, a trop parlé.
Le joueur arrive en root sur une copie figée de la machine. Avec un faux terminal Linux, il fouille les journaux, les comptes, les processus, le réseau et les tâches planifiées, pour reconstituer l'attaque et remplir un rapport d'incident de **15 questions**, réparties en 4 chapitres : Intrusion, L'assistant bavard, Prise de contrôle et Implant.

## Jouer

Ouvre `index.html` dans un navigateur, ou utilise la version GitHub Pages. Le jeu ne demande ni installation ni serveur.

https://vbenji23.github.io/dernier-login-ctf/ liens web github pages 

## Phase 2 : confinement

Une fois le rapport complet, le terminal débloque `kill`, `rm`, `userdel` et `sed -i`. Il faut alors nettoyer la machine : 8 objectifs pour 200 points. L'ordre compte, car l'attaquant a laissé une persistance. Détruire une preuve sans l'avoir copiée coûte des points, tout comme abîmer un fichier ou un compte légitime.

## Ce que le jeu fait travailler

- Lecture de journaux Apache et `auth.log`, et comptage avec `cut | sort | uniq -c`
- Analyse du journal d'un chatbot victime d'**injection de prompt** (`jq`), et choix du bon correctif
- Repérage d'un webshell et d'une faille d'envoi de fichiers (CWE)
- Élévation de privilèges par une règle `sudo` trop large
- Persistance : comptes cachés, clés SSH, tâches cron
- Processus déguisés, `/proc`, connexions réseau (`ps`, `ss`)
- Analyse rapide d'un binaire (`strings`) et décodage (Base64, ROT13)
- Traces d'exfiltration
- Remédiation : bon ordre de nettoyage, conservation des preuves, pas de dommage collatéral

## Commandes du terminal

`ls`, `cd`, `cat`, `head`, `tail`, `grep` (`-o -r -c -v`), `find`, `file`, `stat`, `strings`, `xxd`, `sha256sum`, `base64 -d`, `tr`, `cut`, `sort`, `uniq`, `wc`, `awk`, `jq`, `ps`, `ss`, `netstat`, `lsof`, `ip`, `last`, `who`, `w`, `readlink`, `crontab -l`, `history`… Les pipes `|` fonctionnent, et Tab complète les noms. Tape `help` dans le jeu pour la liste complète.

## Règles

- 100 points par preuve : −30 si l'indice a été ouvert, −10 par erreur (jusqu'à −30).
- Un chrono démarre à la première commande, et un grade est attribué à la fin.
- Un carnet d'enquête permet de prendre des notes, et le rapport peut être copié en texte.
- Les réponses sont vérifiées par empreinte SHA-256 : elles ne sont écrites en clair nulle part dans le code.
- La progression est enregistrée dans le navigateur.

Toutes les adresses IP appartiennent aux plages réservées à la documentation (RFC 5737). L'entreprise, les personnes et les données sont inventées.

*Pas de solution ni de write-up publiés : à toi de mener l'enquête.*
