# Procédure – encoder un congé validé (expliquée par Kilian le 18/11/2026, testée le 18/11)

Déclencheur : un mail de demande de congé arrive ET Kilian l'a validée (validation donnée par Kilian en conversation). Sans validation de Kilian, ne rien encoder.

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

Constat 18/11 : après Valider, les shifts sont bien retirés, mais l'absence n'apparaît PAS dans la ligne Absences / ligne Congés (mode Absences), contrairement aux congés passés par "Mes congés > Nouvelle demande" (ex. congés de Kilian 21-25/12). À clarifier avec Kilian.

Encodés le 18/11 : Bastien Elisabeth 24/11 et 22-24/12 (Congés légaux, "Récup heures sup") ; Eli Egboki Lihau 01-02/12 (Congés légaux).

Réponse au collaborateur : brouillon seulement, jamais d'envoi.

## À ENCODER – validé par Kilian le 23/11/2026 ("go"), pas encore fait (session non reliée au navigateur)

Source : capture du calendrier Time Off de décembre 2026 envoyée par Kilian. Motif : Congés légaux.
- Eli Egboki Lihau : 28-31/12 (Plusieurs jours, 32 h).
- Loïc Muret : 21/12 ; 22-23/12 ; 24/12 ; 28/12 ; 29/12 (jours complets).
- Patrick Saraiva : 24/12 ; 31/12 (jours complets).
- Peter Masson : 08-10/12 ; 11/12 ; 21-22/12 ; 29-31/12 (jours complets).
- Petits blocs ambigus (heures ? demi-journées ?), non confirmés par Kilian : Loïc 24/12 (plusieurs), Peter 11/12, 23/12, 24/12, 28/12. Demander la durée avant d'encoder.
- Bastien : "2 days" barré 23-24/12 = supposé annulé, ne rien faire (déjà encodé 22-24/12).
- Ne pas toucher : congés de Kilian 21-24/12 (passés par Mes congés).
Après encodage : vérifier dans l'onglet Par personne, puis supprimer cette section.
