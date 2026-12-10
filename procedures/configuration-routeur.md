# Configuration du routeur Restomax (TP-Link ER605)

Source : `Documentations/Onboarding et install/Network standards.pdf`, `Documentations/Config Devices/Réservation d'adresse mac dans le routeur.pdf`, `Documentations/Caisse/ouverture de port.pdf` et FAQ CRM (« Appliquer les standards réseau »).

> Ne jamais écrire ici le login, le mot de passe du routeur ni les mots de passe Wi-Fi réels : ils sont dans le PDF « Network standards » / la KB.

## 1. Accès administrateur
Identifiants standards de l'ER605 : voir `Network standards.pdf`.

## 2. Wi-Fi (standard réseau)
- **SSID** = `RMAX` + **Store ID du client** sur 6 chiffres. Exemple : `RMAX358541`.
- **Où trouver le Store ID** : back-office > Organisation > Stores > colonne ID.
- **Règle des 6 chiffres** : si le Store ID n'a que 5 chiffres, ajouter un **0 devant**. Exemple : `35854` devient `035854`, donc SSID `RMAX035854`.
- **Mot de passe** : `RMAX` + Store ID (6 chiffres) + code de fin, selon le format du PDF « Network standards ».
- **Plusieurs routeurs** : ajouter `_1`, `_2`, … dans l'ordre chronologique, au SSID et au mot de passe. Exemple : `RMAX035854_1`, `RMAX035854_2`.

## 3. Serveur DHCP
(d'après la capture de « Réservation d'adresse mac dans le routeur »)
- DHCP activé
- Plage d'adresses : 172.29.29.10 à 172.29.29.90
- Durée de bail : 120 minutes
- Passerelle : 172.29.29.254
- DNS primaire 1.1.1.1, DNS secondaire 8.8.8.8

Une caisse correctement connectée affiche une IP en 172.29.29.xx et un symbole Wi-Fi vert. « No-IP » ou une autre plage = la caisse ne passe pas par le routeur Restomax.

## 4. Réservation d'adresses (IP fixe par appareil)
Advanced > Network > DHCP Server > Address Reservation > Add : saisir l'adresse MAC (bouton « View connected devices ») et l'IP à réserver. Utile pour les caisses, imprimantes et terminaux demandant une IP fixe (ex. Yomani).

## 5. Branchements
- Port WAN du routeur relié à la box Internet.
- Imprimantes en câble réseau (pas de Wi-Fi).
- Les 5 voyants avant du routeur doivent être verts.

## 6. Réseau client sécurisé (pare-feu / proxy)
Autoriser les connexions sortantes vers :
- `ws-pos-02.plugandpos.com` : 80, 443
- `activate.restomax.com` : 80, 443
- `advpeuwrdmsa.blob.core.windows.net` : 22, 80, 111, 443, 8080, 8443

Filtrer par URL plutôt que par IP (les IP Azure peuvent changer). Restomax Classic : ports 3050, 3051 et 4899 vers l'IP du serveur.

## 7. iPad
IP manuelle, désactiver « Limiter le suivi de l'adresse IP », renseigner un DNS (obligatoire, sinon pas d'Internet).
