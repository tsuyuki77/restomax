# Rapport de nettoyage – version de travail

Cette archive est une copie nettoyée des fichiers Markdown fournis. Les modifications portent sur les données présentes dans les fichiers, pas sur l'historique Git.

## Modifications effectuées

- Anonymisation des noms et coordonnées nominatives de collaborateurs.
- Suppression des exemples individuels d'absences et de congés.
- Suppression des références de tickets et des exemples CRM rattachés à des clients identifiables.
- Remplacement de domaines et d'hôtes propres à des clients par des exemples neutres.
- Remplacement des adresses IP de production par des indications à confirmer et normalisation de quelques exemples de réseau local.
- Suppression d'un identifiant Apple professionnel et remplacement d'un mot de passe par défaut de terminal par un libellé générique.
- Remplacement des coordonnées personnelles dans la signature par des champs à compléter.
- Correction du README afin qu'il ne présente plus le dépôt comme privé par défaut.

## Éléments conservés

- Les coordonnées génériques de support publiées par Restomax et Viva Wallet.
- Les exemples techniques génériques, les noms de variables d'environnement et les consignes qui expliquent comment gérer des identifiants sans en révéler les valeurs.
- Les informations commerciales et coordonnées d'entreprise présentes dans la documentation tarifaire.

## Limites importantes

- Cette opération ne constitue pas une certification de sécurité. Les expressions régulières et la revue ciblée ne détectent pas nécessairement tous les secrets ou toutes les données personnelles.
- Les procédures contiennent encore des informations opérationnelles internes (workflows CRM, organisation du support, outils, règles d'exécution). Leur publication doit être autorisée par l'entreprise.
- Les identifiants éventuellement exposés auparavant doivent être révoqués ou renouvelés. Le nettoyage des fichiers actuels ne révoque rien.
- L'archive fournie ne contient pas le dossier `.git` : l'historique Git n'a donc pas été nettoyé. Les anciennes versions du dépôt peuvent toujours contenir les données supprimées ici.
- Aucun commit ni push n'a été effectué. Cette archive est une version locale préparée pour revue et remplacement des fichiers dans le dépôt.
