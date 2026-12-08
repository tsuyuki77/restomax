# Procédure : bloquer / débloquer des licences (CRM uniquement)

> **Règle absolue : on ne bloque et on ne débloque PLUS jamais une licence dans le back-office.** Tout se fait depuis le CRM (restomaxcrm.com), sur la fiche de la société.
> Pourquoi : le CRM garde l'historique, envoie automatiquement le message au client (FR/NL/EN + lien de paiement) et reste synchronisé avec la compta. Un déblocage fait en back-office n'est pas tracé et peut être écrasé par le CRM.

## Étapes

1. **Rechercher le client** : barre de recherche du CRM (Ctrl K), taper le nom (ex. « cheval marin »).
2. **Ouvrir la société** : cliquer sur le résultat de type **Société** (ex. CHEVAL MARIN SRL), pas sur le store.
3. **Ouvrir le carré « Blocage »** : dans le bloc Paiement en haut à droite, bouton cadenas **« Blocage x/y »** (x = licences bloquées / y = total).
4. La fenêtre **« Licences de la société »** s'ouvre :
   - Choisir l'action en haut : **Bloquer** ou **Débloquer**.
   - Filtres de sélection : **Toutes / Actives / Bloquées / Aucune**.
   - Liste : licence, type, POS ID, store, état (**Active / Bloquée / Inactive**). Cocher les licences concernées.
5. **Pour un blocage** :
   - Date « Bloquée à partir du (dès minuit) » : Aujourd'hui, +7 j, +14 j ou +30 j.
   - Un message est envoyé automatiquement au client (FR/NL/EN) avec le **lien de paiement**.
   - Vérifier la ligne de résumé en bas (nombre de licences, date, langues).
6. **Pour un déblocage** : onglet **Débloquer**, filtre **Bloquées**, cocher les licences à rouvrir.
7. Cliquer **Confirmer**. Vérifier que le compteur « Blocage x/y » sur la fiche a changé.

## Points d'attention

- Ne cocher que les licences **Actives** (blocage) ou **Bloquées** (déblocage). Les **Inactives** ne sont pas concernées.
- Une société peut avoir plusieurs stores : vérifier la colonne Store avant de confirmer.
- Débloquer seulement si le paiement est reçu ou si un accord est validé (note dans le ticket client).
- Mettre un timesheet dans le ticket du client si c'est une action de support.
