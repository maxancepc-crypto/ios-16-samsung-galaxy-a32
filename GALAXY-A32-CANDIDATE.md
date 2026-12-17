# Candidat Samsung Galaxy A32 : iOS 16.7 sous Android

Ce dépôt reprend sans modification le code source ASoftware iOS for Android au tag `v0.1.9.3`. L’APK associée est la version officielle publiée par le projet upstream, pas un build personnalisé pour le Galaxy A32.

## Compatibilité annoncée par le projet

- iOS 16.7 sur Android 10 ou plus récent, appareil 64 bits.
- 4 Go de RAM peuvent suffire, mais le projet prévient que cela sera lent.
- iOS 16 utilise le rendu CPU et est documenté comme fonctionnant sur GPU Mali.
- Le projet ne documente pas la compatibilité iOS 26/27 sur GPU Mali.
- Prévoir environ 26,5 Go d’espace libre pendant l’installation, puis environ 6,5 Go pour iOS et environ 4 Go pour une sauvegarde.

## Limites documentées pour iOS 16

La connexion Apple ID, les téléchargements/achats App Store, le son et l’accélération GPU ne sont pas disponibles selon la documentation upstream. L’installation télécharge les composants iOS depuis les serveurs d’Apple sur l’appareil.

## Origine et licence

Projet original : https://github.com/alpersamur3/asoft-ios-android

Source figée au tag `v0.1.9.3`; le code applicatif porte une licence MIT. Le dépôt upstream documente également les licences des composants tiers et les scripts nécessaires aux composants natifs. Plusieurs composants générés/téléchargés ne sont pas inclus dans l’archive source, donc celle-ci n’est pas autonome pour une compilation reproductible.
