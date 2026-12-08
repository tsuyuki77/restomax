# Procédure – création de ticket dans le CRM (validée par Kilian le 18/11/2026, complétée le 23/11 et le 24/11)

Kilian donne en général : le sujet, le client/store, et parfois le statut final. Depuis le 23/11, Claude juge lui-même l'impact sur l'encaissement (bloqué / perturbé / fonctionnel) d'après la demande. Claude fait tout dans le CRM via Claude in Chrome (https://restomaxcrm.com/), sans repasser par lui sauf ambiguïté.

## Étapes

1. Service > Tickets (https://restomaxcrm.com/tickets) → "Nouveau ticket" (en haut à droite).
2. Fenêtre "Le store peut-il encore encaisser ?" : choisir la carte (Claude juge) :
   - Encaissement bloqué : impossible d'encaisser.
   - Encaissement perturbé : gênant, contournement possible.
   - Encaissement fonctionnel : question, demande, facturation, intervention planifiée, souci qui n'empêche pas d'encaisser.
3. Sujet : court et clair.
4. Client : taper le nom dans "Rechercher un client" (attendre 3-4 s). Astuce : utiliser le filtre de la colonne STORE (ex. "Wavre") pour isoler le bon store. Noms parfois orthographiés autrement : "Vegan Choucke" = store "Vegan Chouke" (société GROMEO) ; "Wanna Close" = Wanacloste ; "Shop Shop" = CHOP CHOP ; "Frites à Papa Wavre" = FRITAPAPA WAVRE (store FRITAPAPA Wavre WAVRE) ; Delhaize = société "Delhaize Le Lion/De Leeuw", seul store Kobbegem (Brusselsesteenweg 347, 1730 Asse). Choisir la ligne Société + Store. Plusieurs stores possibles : demander. Si le CRM affiche "Société bloquée (comptabilité)" : continuer mais le signaler à Kilian.
5. Équipe : Support. Assigné à : la personne qui traite (champ "Assigné à" : cliquer, taper le prénom, choisir). Par défaut Kilian.
6. Description : 1-2 phrases factuelles (qui, quoi, quand, à vérifier). NE JAMAIS écrire que quelqu'un remplace Kilian ("à la place de Kilian") ni d'information interne inutile : la description peut être vue par d'autres.
6b. Source : menu en bas (E-mail partenaire par défaut) → "Appel téléphonique" si Kilian a eu le client au téléphone.
7. "Créer" (bouton bleu en haut à droite). Le ticket s'ouvre (T-AAAA-NNNNN).
8. Timesheet (OBLIGATOIRE, règle du 23/11) : "Ajouter un timesheet" → Plage horaire, date du jour, durée réaliste à l'heure réelle, type, non facturable, note courte (ex. "Briefing, création du ticket et assignation"). Les champs heure (début/fin) ne réagissent pas à la frappe clavier : utiliser find ("début"/"fin") puis form_input avec "HH:MM". Vérifier dans la chronologie.
9. Statut (si Kilian le donne) : menu sous le titre ("Nouveau").
10. Changer de responsable ("enlève-moi et mets X") : bloc "RESPONSABLE & SUIVEURS" → "Ajouter une personne" → prénom → nom → garder "Co-responsable" → "Ajouter" → menu "..." de X → "Passer responsable" (Kilian passe Suiveur) → menu "..." de Kilian → "Retirer du ticket".
11. Modifier la description après création : bouton "Modifier" en haut du ticket → champ Description → Enregistrer.
12. Résumé à Kilian : numéro, encaissement, sujet, client/store, timesheet, statut, responsable.

## Planifier un déplacement / intervention sur site (appris le 23/11)

- Ticket → "Actions" → "Intervention sur site". Fenêtre "Planifier une intervention" : Sur site, Technicien (préremplit l'assigné), Date, Heure, Durée estimée (liste : 30/45/60/90/120/180/240 min), Adresse (préremplie depuis le store), Contact sur place, Objectif (= sujet), Description, Prise en charge (Sous contrat par défaut). "Planifier & notifier" crée la visite + aller/retour (2 × 30 min) dans l'agenda du technicien.
- La description de l'intervention NE PEUT PAS être modifiée ensuite (seulement "Replanifier" = date/heure). Donc la relire avant de valider, et ne jamais y mettre "à la place de Kilian".
- Annuler une intervention : Agenda > Mon équipe > vue jour (https://restomaxcrm.com/agenda?display=calendar&days=1&groupBy=day&step=myteam&week=AAAA-MM-JJ&sources=tickets) → cliquer la visite → "Annuler". ATTENTION (23/11) : l'annulation est peu fiable : elle a annulé le "Retour" puis l'"Aller" mais la visite est restée dans l'agenda. Si ça ne marche pas du premier coup, ne pas insister : demander à Kilian de supprimer lui-même, puis recréer quand il le demande. L'avertissement "X a déjà 1 événement sur ce créneau" signale un doublon possible.

## Exemples

- T-2026-29886 (18/11) : encaissement fonctionnel, "Encodage des boîtes noires pour les deux shops", Wanacloste / CHOP CHOP Hamme Mille, timesheet 1 h, statut Clôturé.
- T-2026-30159 (23/11) : encaissement fonctionnel, "Contestation de facture : boîte noire 2.0 et matériel", GROMEO / Vegan Chouke, timesheet 16:10-16:20, statut Nouveau, responsable Bastien Elisabeth (Kilian retiré).
- T-2026-30193 (23/11) : encaissement fonctionnel, "Remplacement borne Restomax sur site", Delhaize Le Lion / Kobbegem (société bloquée compta), assigné Patrick Saraiva, intervention sur site mar. 24/11 11:00-13:00 (120 min), timesheets Kilian 16:25-16:40 (briefing, création, assignation) et 16:40-16:50 (correction et replanification).
- T-2026-30269 (24/11) : encaissement fonctionnel, "Lancement du Click & Collect", FRITAPAPA WAVRE / FRITAPAPA Wavre WAVRE, source Appel téléphonique ([MASQUÉ]), assigné Kilian, timesheet 10:00-10:15 (appel de suivi 10 min + création du ticket), statut Nouveau.
