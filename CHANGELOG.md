# Historique des versions

Les fichiers de chaque version sont sur la page [Releases](https://github.com/guerinbruno1-wq/suivi-recharges-ve/releases). Utilisez de préférence la **dernière version**.

## 1.2.29 — lieu de recharge choisi automatiquement
- **Maison ou borne rapide, sans y penser** : avec la voiture connectée, enregistrez une fois la position de votre domicile (Réglages → « Domicile », voiture garée à la maison). Ensuite, chaque **nouvelle recharge** lit la voiture d’office (kilométrage, % de batterie et position) et choisit le lieu : **Maison** avec le tarif « Auto » (heures creuses / pleines selon l’heure) quand la voiture est près du domicile, **Borne rapide** quand elle est plus loin ou annonce une charge rapide.
- La raison du choix est affichée et il reste modifiable. Rayon du domicile réglable (150 m par défaut). La position du domicile est synchronisée entre téléphone et PC.

## 1.2.28 — prix du carburant en temps réel
- **Économies vs thermique** : le prix du carburant peut maintenant se **mettre à jour tout seul**. Dans Réglages → « Comparaison avec un véhicule thermique », choisissez **Prix en temps réel** et le carburant (SP95-E10, SP95, SP98, Gazole, E85, GPLc) : l’application prend la moyenne des prix affichés par les stations-service (flux officiel prix-carburants.gouv.fr), pour toute la France ou pour votre département.
- Prix relu à l’ouverture puis toutes les 30 minutes, bouton **Actualiser** pour le relire tout de suite. La carte des Statistiques indique le prix utilisé et l’heure du relevé. La saisie à la main reste possible.

## 1.2.27 — factures : photo ou PDF
- Dans l'onglet **Frais**, la pièce jointe d'une facture peut désormais être une **photo** (réduite, avec zoom) **ou un document PDF** (ouvert dans la visionneuse du système). Deux boutons « Photo » et « Document ». Une seule pièce par frais : en choisir une remplace l'autre. Synchronisée entre téléphone et PC.

## 1.2.26 — zoom sur les photos de factures
- Dans l'onglet **Frais**, la photo de facture agrandie se **zoome** : pincer pour agrandir (jusqu'à ×5), déplacer du doigt, double-taper pour (dé)zoomer (Android). Sur Windows, le clic ouvre la photo dans la visionneuse, qui gère déjà le zoom.

## 1.2.25 — frais : contrôle technique
- Nouvelle catégorie **Contrôle technique** dans l'onglet **Frais**.
- À partir de cette version, les fichiers téléchargés portent le **numéro de version** dans leur nom (par ex. `SuiviRechargesVE-Android-1.2.25.apk`).

## 1.2.24 — photos des factures synchronisées
- Les **photos de factures** jointes aux frais sont maintenant **synchronisées** entre le téléphone et le PC (réduites automatiquement pour rester légères).

## 1.2.23 — photo des factures
- Dans l'onglet **Frais**, on peut joindre une **photo de la facture** à chaque dépense (galerie sur Android, fichier sur Windows), l'agrandir et la supprimer. La photo reste sur l'appareil (non synchronisée).

## 1.2.22 — frais annexes
- Nouvel onglet **Frais** : suivez vos dépenses hors recharges (assurance, entretien, pneus, péages, parking, abonnement borne, carte grise…), par véhicule, avec leur total et le total de l’année. Suivies à part, elles n’entrent pas dans les coûts de recharge des Statistiques. Synchronisées entre téléphone et PC.

## 1.2.21 — widget Android
- **Widget d’écran d’accueil** (Android) : coût du mois en cours, énergie et kilomètres du véhicule sélectionné. Un appui ouvre l’application.

## 1.2.20 — économies et bilan annuel
- **Économies par rapport à une voiture thermique** : indiquez dans Réglages le prix du carburant et la consommation d’un modèle comparable ; les Statistiques affichent alors combien vous économisez.
- **Bilan par année** : un tableau récapitule chaque année (km, coût, énergie ou économie, consommation).

## 1.2.19 — version affichée et retrait des pneus
- La **version de l’application** est affichée en bas de l’écran Réglages (Android et Windows).
- L’onglet Voiture n’affiche plus la pression des pneus (données trop souvent indisponibles ou peu fiables selon les voitures). Les autres informations restent inchangées.

## 1.2.17 — retrait de la pression des pneus (non publiée)
- L’onglet Voiture n’affiche plus la pression des pneus (données trop souvent indisponibles ou peu fiables selon les voitures). Les autres informations (charge, autonomie, position, verrouillage, climatisation, alertes) restent inchangées.

## 1.2.16 — accès au verrouillage
- Onglet Voiture : un bouton **« Verrouiller / déverrouiller »** ouvre l’application officielle du constructeur (Bluelink, Kia Connect, Genesis). Le verrouillage à distance y est sûr et toujours à jour ; l’accès officiel utilisé par l’application reste en lecture seule.

## 1.2.15 — pression des pneus
- Onglet Voiture : si la voiture n’envoie pas la pression des pneus dans son état actuel, l’application reprend le dernier relevé de vos trajets (7 derniers jours), avec sa date.
- La carte « Pression des pneus » s’affiche toujours, avec une explication quand la voiture ne transmet aucune valeur.

## 1.2.14 — corrections de l’audit de sécurité
- Synchronisation et import CSV : les valeurs absurdes (dates impossibles, nombres non valides, tarifs hors limites) sont ignorées ou ramenées à des valeurs normales ; un fichier altéré ne peut plus geler l’application ni empêcher de corriger ses propres recharges.
- Calcul heures creuses / pleines plus robuste ; recalcul de toutes les recharges sans bloquer l’écran sur Android.
- Export CSV : protection contre les formules Excel renforcée.
- Autorisation de la borne Legrand sur PC : seule la réponse de Netatmo à la demande en cours est acceptée ; les autres requêtes sont ignorées.

## 1.2.13 — fiabilité et sécurité
- Synchronisation : une recharge saisie ou corrigée pendant une synchronisation n’est plus perdue.
- Android : les codes d’accès à la borne et à la voiture ne sont plus inclus dans la sauvegarde Google ni dans le transfert vers un nouveau téléphone (à ressaisir sur un nouvel appareil).
- Autorisation de la borne Legrand : contrôle renforcé de l’adresse de retour.
- Export CSV : une note commençant par « = », « + », « - » ou « @ » ne peut plus être interprétée comme une formule par Excel.

## 1.2.12 — écran « Voiture »
- Nouvel onglet **Voiture** (Hyundai, Kia, Genesis connectées) : % de batterie et autonomie, charge en cours et temps restant, objectifs de charge, kilométrage, position sur la carte, verrouillage et ouvrants, pression des pneus, climatisation, température extérieure, voyants d’alerte.
- Lecture seule, par l’accès officiel (EU Data Act) : les commandes à distance restent dans l’application du constructeur.

## 1.2.11 — synchronisation téléphone ↔ PC
- Les recharges, véhicules et tarifs se synchronisent **automatiquement** entre Android et Windows, par un fichier placé dans votre cloud (kDrive, OneDrive…).
- Réglages → « Synchronisation téléphone ↔ PC » : « Créer le fichier » sur le premier appareil, « Choisir le fichier existant » sur l’autre.
- Les recharges déjà importées par CSV sont reconnues (pas de doublons) ; les suppressions sont reportées.
- Les codes d’accès à la borne et à la voiture restent propres à chaque appareil.

## 1.2.10 — nom générique
- L’application s’appelle **« Suivi Recharges VE »** sur Android, comme sur Windows (avant : « Recharge Ioniq 5 »).
- Le véhicule créé à la première installation s’appelle « Ma voiture » (à renommer et régler dans Réglages).
- Une installation existante garde ses données et son véhicule.

## 1.2.9 — durée de charge mesurée par la borne
- Borne Legrand : la durée de charge mesurée est lue (ex. 33,0 kWh en 4 h 49).
- Bouton « Fin = début + durée » pour fixer l’heure de fin à partir de l’heure de début réelle.
- Messages de réussite en couleur neutre.

## 1.2.8 — autorisation directe de la borne
- Bouton « Autoriser l’accès à la borne » : demande à Netatmo l’autorisation `read_boreal`, absente du « Token generator ».
- Sur PC, l’autorisation est récupérée automatiquement ; sur téléphone, il suffit de coller l’adresse affichée.

## 1.2.7 — diagnostic de la borne
- Instructions corrigées : la borne Green’Up Home relève de l’autorisation `read_boreal`.
- Le test de connexion indique les autorisations du jeton et le nombre de maisons / appareils vus.

## 1.2.6 — voiture connectée plus fiable
- Le VIN devient facultatif : il est détecté automatiquement.
- Message clair quand la clé Pleos est refusée ; diagnostic étape par étape.
- Le téléphone et le PC ne se « déconnectent » plus l’un l’autre.

## 1.2.5 — voiture connectée
- Bouton « Lire la voiture » : kilométrage et % de batterie lus via l’accès officiel Hyundai / Kia / Genesis (EU Data Act).

## 1.2.4 — borne Legrand
- Bouton « Remplir depuis la borne Legrand » : kWh mesurés par la borne Green’Up Home (via Netatmo).

## 1.2.3 — photo entière sur Windows
- La photo du véhicule s’affiche en entier, sans recadrage.

## 1.2.2 — installeur Windows
- Première version publiée avec l’installeur Windows (`.msi`).

## 1.2.1 — version Windows 11
- Version Windows 11, avec les mêmes écrans que la version Android.
- Export / import CSV pour échanger les recharges entre téléphone et PC.
- (Cette version ne contenait que le fichier Android.)

## Avant 1.2.1 (versions Android distribuées à la main)
- Suivi de plusieurs véhicules.
- Km parcourus par mois ; consommation aux 100 km par recharge et par mois.
- Saisie du % de batterie au clavier ; bandeau avec photo du véhicule.
- Première version : pré-enregistrement et fin de recharge, coût EDF heures creuses / pleines, bornes rapides, graphiques mensuels.
