# Neosv

Poste de test pour piloter NEO SV+ (application carte Vitale sur terminal Android PAX) depuis un logiciel.

| Fichier | Contenu |
| --- | --- |
| `index.html` | Le logiciel de test, aux couleurs de Neo Santé : écran de borne lisible avec conseils patient, terminal simulé avec panneau patient, choix du matériel (PAX A35 sans caméra, PAX A8500 avec caméra pour les QR Codes), réglages du terminal en langage simple, journal technique. Fonctionne aussi avec un vrai terminal relié en USB (Chrome ou Edge sur ordinateur). |
| `explications.html` | Les explications : principe de la liaison, cas d'usage, maquettes d'écrans, messages affichés pour chaque réponse, référence complète du protocole et exemple Python. |

## Ouvrir le poste de test

**En ligne, sans rien installer : https://lappotre.github.io/Neosv/** (explications : https://lappotre.github.io/Neosv/explications.html)

- **Fichier téléchargé, sur ordinateur** : ouvrir `index.html` dans Chrome, Edge, Firefox ou Safari.
- **Android** : ouvrir le fichier depuis les téléchargements de Chrome.
- **iPhone** : l'aperçu de l'app Fichiers n'exécute pas le logiciel ; utiliser l'adresse en ligne ci-dessus dans Safari.

Garder `explications.html` dans le même dossier que `index.html` pour que le lien « Explications » fonctionne.

## Matériel

Dans Réglages › Matériel, choisir le terminal installé (le choix est retenu sur ce poste) :

- **PAX A35**, sans caméra : carte Vitale et appli carte Vitale sans contact. Pas de QR Code.
- **PAX A8500**, avec caméra, indépendant de la borne : en plus, « Scanner un QR Code » (commande `CDE_LIRE_QR`, lecture par la caméra du terminal).

## Limites

- Le mode « Terminal réel (USB) » utilise Web Serial : uniquement Chrome ou Edge sur ordinateur, terminal en mode POSVCOM (115200 bauds).
- Un navigateur ne peut pas ouvrir de connexion TCP directe : pour tester par le réseau (port 9000), utiliser l'exemple Python de `explications.html`.
