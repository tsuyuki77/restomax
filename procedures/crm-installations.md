# Procédure CRM – installations (expliquée par le responsable le 18/11/2026, testée le 18/11)

CRM : https://restomaxcrm.com/ (connexion d'un utilisateur autorisé, accessible via le navigateur de travail). Lecture seule pour les tâches automatiques : Claude n'encode rien dans le CRM, la personne autorisée encode elle-même les dates. Exception : ajouter au dossier un contact déjà existant (règle ci-dessous). Une modification ponctuelle est possible quand le responsable la demande explicitement en conversation.

## Règle : dossier vu = la personne responsable assignée + note (rappel de la personne responsable le 23/11)

Dans une conversation, chaque nouveau dossier passé en revue avec la personne responsable ("Non assigné") :
- Technicien : cliquer sur le bouton "Moi" à côté du champ Technicien (ÉQUIPE DU DOSSIER) → la personne responsable.
- "Les notes" = le champ DEMANDE SPÉCIALE (colonne de gauche du dossier) : y écrire la nature du dossier puis Enregistrer. Ex. "Livraison" (commande sans installation), "Success pack 2H sur site uniquement (pas de matériel)", "Click And Collect - App", "Proposition de date JJ/MM" une fois la proposition envoyée.

## Règle : contact toujours renseigné

Dans tout dossier ouvert dont la liste affiche "Pas de contact dans le dossier" : ouvrir le dossier, section "CONTACTS CLIENT", cliquer sur "+ ajouter un contact". La liste propose les contacts existants de la société avec leur rôle.
- De préférence le CEO (rôle CEO, gérant, administrateur délégué, gérant du store, Patron).
- Un seul contact proposé : l'ajouter.
- Plusieurs contacts sans CEO/gérant identifiable, ou aucun : ne rien ajouter et demander à la personne responsable.
- Ne jamais créer de contact ni taper de données.

## Règle : proposition de dates envoyée

Quand Claude a proposé des dates (brouillon) et que la personne responsable indique qu'il a envoyé le mail (vérifiable dans Éléments envoyés), dans le dossier CRM :
1. DEMANDE SPÉCIALE (deuxième colonne) : écrire "Proposition de date JJ/MM" avec la date du jour, puis cliquer sur Enregistrer (bouton sous le champ). Pour une relance, ajouter une ligne à l'historique existant dans le même style que les lignes précédentes (ex. "Nouvelles dates proposées le JJ/MM").
2. SOUHAITS CLIENT : remplir Choix 1, Choix 2, Choix 3 avec les 3 dates proposées (champs date-heure, valeur AAAA-MM-JJTHH:MM, ex. 2026-12-15T10:00), puis cliquer sur "Enregistrer les souhaits".
3. Vérifier sur la liste Service > Installations que les deux colonnes affichent bien les nouvelles valeurs.
Mettre aussi à jour le planning : retirer la note "Relance en brouillon..." et mettre envoi = date du jour.
Vérifier aussi le destinataire du mail envoyé (le 18/11, 3 relances sont parties vers l'adresse de la personne responsable au lieu des clients).
Brouillons de proposition ou de confirmation : toujours inclure le bloc signature de contexte.md.

## Règle : le client confirme une date (ajoutée le 18/11)

Les réponses arrivent par mail ("Re: <client> – Dates pour votre installation", "RE: <client> – Data voor uw installatie"). La vérif CRM automatique les lit (étape 2b), les signale en tête du résumé et prépare un brouillon de confirmation, sans toucher au CRM ni au planning.
Quand la personne responsable demande la mise à jour et désigne l'installateur, dans le dossier :
1. ÉQUIPE DU DOSSIER > Technicien : cliquer sur le nom actuel, taper le prénom, cliquer sur l'installateur. Toutes les tâches du dossier passent à son nom.
2. JOURS D'INSTALLATION > "Planifier l'installation" : régler Date et Heure de début (10:00). DURÉE SUR PLACE : JAMAIS PLUS DE 5 H (choisir "5 h 00", soit 10:00 → 15:00). Le CRM propose 6 h 45 par défaut : toujours corriger. Avertissement normal : "hors règle des créneaux client (9 h ou 14 h)". Cliquer sur "Planifier & notifier".
   Vérifier ensuite la ligne du jour : si elle affiche encore 16:45, corriger "Heure de départ" à 15:00. Pour modifier un jour existant : crayon "Modifier ce jour".
3. JOURS D'INSTALLATION > "Date convenue avec le client" : saisir la date (c'est ce champ qui fait apparaître la date dans la colonne Installation et le ✓ dans les souhaits client).
4. SOUHAITS CLIENT : ne garder que la date retenue, puis "Enregistrer les souhaits".
5. DEMANDE SPÉCIALE : remplacer par "Planifié" puis Enregistrer (vider le champ avant de taper).
6. TIMESHEET : "Ajouter du temps" dans le dossier, Plage horaire, date du jour, 15 min, type "Travail à distance" (le dialogue propose "Visite sur site" par défaut), non facturable, note "Planification de l'installation". Vérifier l'entrée.
7. Vérifier sur la liste : colonne Installation = date, un seul souhait avec ✓, technicien = installateur.
8. Message Teams à l'installateur (format dans contexte.md, 10h00 → 15h00, 5 h sur place).
Puis planning : passer le client en "confirme" à la date choisie avec inst, retirer ses autres propositions. Brouillon de réponse au client dans le fil (jamais d'envoi).

## Dossiers d'installation : menu latéral Service > Installations

URL : https://restomaxcrm.com/installations, onglet "Dossiers ouverts" (trié par date de signature). L'onglet "Tous les dossiers" (?state=all) inclut les dossiers clôturés.

Colonnes : Dossier (n° INS, nom, contact, téléphone, étape) · Demande spéciale · Signée le · Installation (date ou "À planifier") · Souhaits client · Technicien du dossier · Prochaine étape · État.

- Demande spéciale "Livraison", "Book" ou "Click And Collect - App" : ne rien faire (sauf la règle contact).
- Souhaits client : 3 dates sans ✓ = proposées ; une date avec ✓ = validée ; sinon état du formulaire client ("Formulaire jamais envoyé", "Envoyé le JJ/MM · pas encore ouvert", "Cliqué le JJ/MM").
- Technicien : "Non assigné" = nouveau dossier ; "la personne responsable" = dossier vu par le responsable ; nom d'un installateur = il s'en charge.
- Vérifier aussi "MATÉRIEL ET SERVICES COMMANDÉS" (ou le bouton "Offre Q…") : une commande sans caisse (Click & Collect, app, livraison seule) n'appelle pas de proposition de dates.

## Agenda de l'équipe

Agenda > "Mon équipe" > "Semaine". Filtres : Installations, Indisponibilités. URL : https://restomaxcrm.com/agenda?display=calendar&days=7&groupBy=week&sources=installations&step=myteam&week=AAAA-MM-JJ (lundi). Attendre le chargement avant de lire.

## Installateurs et équipe

- Les compétences linguistiques, disponibilités et spécialités des installateurs sont à vérifier dans l'annuaire et le planning internes.
- Le choix de l'installateur revient à la personne responsable. Durée d'une installation sur site : 5 h maximum (10h00-15h00).

## Décisions de la personne responsable (18/11)

- Nouveau dossier "à planifier" non assigné : brouillon de proposition avec 3 dates libres, dates réservées en proposition dans le planning, installateur conseillé. Jamais d'envoi automatique.
- Formulaires souhaits client en attente : les lister seulement, pas de relance (sauf demande explicite).
- Écarts entre CRM et planning : les lister seulement, ne pas modifier le planning.
- Réponses clients aux propositions : la vérif CRM doit les lire dans Outlook.
- Date planifiée : ne garder qu'elle dans les souhaits client ; 5 h max ; timesheet "Planification de l'installation" 15 min à chaque planification.

## Tâche planifiée

- Vérif CRM installations : lundi, mercredi, vendredi vers 14h00. Inclut la règle contact et la lecture des réponses clients dans Outlook. Nécessite l'ordinateur de la personne responsable allumé, l'application Claude et Chrome ouverts et la session CRM connectée ("Require this computer" activé).
