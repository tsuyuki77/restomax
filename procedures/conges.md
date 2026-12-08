# Procédure – encoder un congé validé (procédure opérationnelle)

Déclencheur : un mail de demande de congé arrive ET le responsable l'a validée (validation donnée par le responsable en conversation). Sans validation du responsable, ne rien encoder.

Dans le CRM (https://restomaxcrm.com/, via Claude in Chrome) :
1. Planning, onglet Équipe, mode Présences, équipe "Support" (le sélecteur d'équipe peut être resté sur une autre équipe : vérifier).
   URL directe : https://restomaxcrm.com/planning?tab=team&week=AAAA-MM-JJ(lundi)&range=week&mode=presence
2. Ligne "Absences" en bas : cliquer le "+" du premier jour ("Déclarer une absence le <jour>").
3. Dialogue "Ajouter une absence" :
   - Collaborateur : choisir la personne.
   - Durée : "Journée complète" (1 jour), "Quelques heures", ou "Plusieurs jours" (Du / Au).
   - Motif : Congés légaux (défaut), Réduction du temps de travail, Maladie (confidentiel), Petit chômage (confidentiel), Congé sans solde.
     Pas de motif "récup heures sup" → Congés légaux + commentaire "Récup heures sup".
   - Commentaire facultatif (visible des managers).
   - Valider.
4. Vérifier : la personne disparaît des shifts de ces jours (onglet Par personne → "Repos").

Constat 18/11 : après Valider, les shifts sont bien retirés, mais l'absence n'apparaît PAS dans la ligne Absences / ligne Congés (mode Absences), contrairement aux congés passés par "Mes congés > Nouvelle demande" (ex. congés du responsable 21-25/12). À clarifier avec le responsable.

Les exemples nominatifs et historiques d'absences sont exclus de cette documentation publique. Consulter le planning interne pour les dossiers individuels.

Réponse au collaborateur : brouillon seulement, jamais d'envoi.

## Confidentialité

Ne pas conserver dans cette base les noms des collaborateurs, dates d'absence individuelles, captures de calendrier ni demandes de congé. Ces informations restent dans les outils RH/CRM autorisés.
