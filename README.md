# Flash Transfert

![Flash Transfert](docs/banniere.png)

**Transfert de photos, vidéos, fichiers et messages entre téléphone et PC, ou entre deux téléphones, en scannant un QR code. Chiffré de bout en bout, sans compte.**

🌐 [flashtransfert.com](https://flashtransfert.com) · 📱 Appli Android sur Google Play

Projet conçu, développé et mis en production de A à Z par **Johann Cros** : site web, API, appli Android native, panel d'administration, déploiement et publication sur Google Play.

> 🔒 Le code source est dans un dépôt privé, **disponible sur demande** (entretien, évaluation technique) : contact@flashtransfert.com

---

## Le principe

![Concept](docs/concept.png)

1. **Choisis** tes photos, vidéos, fichiers ou un message, sur le téléphone ou sur le site.
2. **Scanne** : l'appareil qui envoie scanne le QR code affiché par celui qui reçoit.
3. **Reçois** : aperçu des photos et vidéos, puis téléchargement (ZIP automatique sur PC).

Dans tous les sens : téléphone → PC, PC → téléphone, téléphone → téléphone.

| Accueil | Envoyer | Durée de conservation |
|:-:|:-:|:-:|
| ![](docs/capture-1-accueil.png) | ![](docs/capture-2-envoyer.png) | ![](docs/capture-3-duree.png) |
| **Recevoir** | **Téléphone → téléphone** | **Fichiers reçus** |
| ![](docs/capture-4-recevoir.png) | ![](docs/capture-5-telephone.png) | ![](docs/capture-6-recu.png) |

## Sécurité

![Sécurité](docs/securite.png)

Le serveur ne voit jamais le contenu des transferts.

- **Chiffrement côté client** en AES-256-GCM : WebCrypto dans le navigateur, `javax.crypto` dans l'appli. Les fichiers sont découpés en blocs de 4 Mo, chacun avec son propre nonce et des données authentifiées qui empêchent de réordonner ou d'échanger des blocs.
- **La clé ne passe jamais par le serveur** : elle voyage uniquement dans le QR code ou dans le fragment `#` du lien, que les navigateurs n'envoient pas au serveur.
- **Dérivation de clé** HKDF-SHA256 (clé aléatoire + code PIN optionnel, sel lié à l'identifiant du transfert).
- **Code PIN** optionnel, vérifié côté serveur avec un haché Argon2id ; 5 erreurs détruisent le transfert.
- **Appairage des appareils** : le QR de réception contient une clé de session qui chiffre l'échange des informations du transfert.
- **Effacement automatique** à 1 h, 24 h, 72 h ou après chaque téléchargement.
- **Côté serveur** : limitation de débit par IP hachée (HMAC, conservée 24 h max), jetons CSRF, cookies `HttpOnly` / `SameSite`, en-têtes de sécurité (CSP, HSTS), requêtes préparées.

## Simplicité

![Simplicité](docs/simplicite.png)

Aucun compte à créer, aucune pub, rien à installer sur le PC : un navigateur suffit. Sur Android, on peut envoyer directement depuis la galerie avec « Partager ».

## Technique

![Produit complet](docs/produit-complet.png)

| | |
|---|---|
| **Appli Android** | Kotlin, Jetpack Compose, Android 10 → 16, OkHttp, scanner QR Google Code Scanner, ZXing, App Links |
| **Site web & API** | PHP 8, MySQL / MariaDB, JavaScript sans framework, WebCrypto, envoi par blocs, ZIP généré dans le navigateur |
| **Administration** | Maintenance séparée site / appli, mise à jour forcée ou conseillée de l'appli, gestion des transferts, statistiques |
| **Production** | Serveur nginx (sans réécriture d'URL), HTTPS, base de données créée automatiquement, publication Google Play |

## Auteur

**Johann Cros**, BTS Cybersécurité, Informatique et Réseaux (CIEL), Montpellier
Contact : contact@flashtransfert.com

© 2026 Johann Cros. Tous droits réservés.
