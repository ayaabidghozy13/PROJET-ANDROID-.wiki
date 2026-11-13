
# 🧪 Rick and Morty Explorer
## Documentation technique et fonctionnelle

![Android](https://img.shields.io/badge/Platform-Android-green)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-orange)

**Projet universitaire – Développement d'une application mobile Android**

| Information | Détail |
|---|---|
| Nom du projet | Rick and Morty Explorer |
| Plateforme | Android |
| Langage | Kotlin |
| Interface | Jetpack Compose |
| Architecture | MVVM |
| API | Rick and Morty API |
| Stockage local | Preferences DataStore |
| Auteur | [Nom et prénom] |
| Année universitaire | [Année] |
| Dépôt GitHub | [Lien du dépôt] |

---

# 📚 Sommaire

1. [Présentation du projet](#1-présentation-du-projet)
2. [Objectifs](#2-objectifs-du-projet)
3. [Technologies utilisées](#3-technologies-utilisées)
4. [Architecture de l'application](#4-architecture-de-lapplication)
5. [Organisation du projet](#5-organisation-du-projet)
6. [Utilisation de l'API](#6-utilisation-de-lapi)
7. [Fonctionnalités](#7-fonctionnalités-principales)
8. [Navigation](#8-navigation)
9. [Gestion des données](#9-gestion-des-données)
10. [Installation et lancement](#10-installation-et-lancement)
11. [Tests et vérifications](#11-tests-et-vérifications)
12. [Difficultés et solutions](#12-difficultés-rencontrées-et-solutions)
13. [Améliorations possibles](#13-améliorations-possibles)
14. [Conclusion](#14-conclusion)
15. [Ressources](#15-ressources)

---

# 1. Présentation du projet

**Rick and Morty Explorer** est une application mobile Android développée en Kotlin dans le cadre d'un projet universitaire.

Elle permet aux utilisateurs de découvrir l'univers de la série *Rick and Morty* à travers une interface interactive et moderne.

L'application récupère les informations depuis une API REST publique et les présente sous forme de listes et de fiches détaillées.

Elle permet notamment de consulter les personnages, découvrir les épisodes, rechercher des informations et sauvegarder des personnages dans une liste de favoris.

L'application possède une interface graphique inspirée de l'univers de la série, avec un thème sombre et des éléments vert néon.

## 1.1. Objectif général

L'objectif principal est de développer une application Android native permettant de mettre en pratique les concepts fondamentaux du développement mobile moderne.

Le projet combine notamment :
- Le développement Android avec Kotlin.
- La création d'interfaces avec Jetpack Compose.
- La communication avec une API REST.
- L'architecture MVVM.
- La gestion des états avec StateFlow.
- La programmation asynchrone avec les coroutines.
- La sauvegarde locale avec DataStore.

---

# 2. Objectifs du projet

Les principaux objectifs sont :

- Développer une application Android native.
- Concevoir une interface moderne et intuitive.
- Consommer une API REST externe.
- Afficher des données dynamiques.
- Implémenter un système de recherche et de filtrage.
- Mettre en place une navigation entre plusieurs écrans.
- Gérer les données avec une architecture MVVM.
- Enregistrer les personnages favoris localement.
- Garantir une expérience utilisateur fluide.

---

# 3. Technologies utilisées

| Technologie | Rôle dans le projet |
|---|---|
| Kotlin | Langage principal |
| Android Studio | Environnement de développement |
| Jetpack Compose | Création des interfaces |
| Material 3 | Composants graphiques |
| Retrofit | Appels HTTP vers l'API |
| Gson | Conversion JSON vers Kotlin |
| Kotlin Coroutines | Opérations asynchrones |
| StateFlow | Gestion des états |
| Navigation Compose | Navigation entre les écrans |
| Coil | Chargement des images |
| Preferences DataStore | Stockage local des favoris |
| Git / GitHub | Versionnement du projet |

## 3.1. Kotlin

Kotlin est le langage utilisé pour développer l'application. Il permet d'écrire un code concis, lisible et adapté au développement Android.

## 3.2. Jetpack Compose

Jetpack Compose est utilisé pour construire les interfaces graphiques de manière déclarative.

Les écrans sont créés avec des fonctions `@Composable`. L'interface peut se mettre à jour automatiquement lorsque les états observés changent.

## 3.3. Retrofit et Gson

Retrofit assure la communication HTTP avec l'API Rick and Morty.

Gson convertit les réponses JSON reçues en objets Kotlin utilisables dans l'application.

## 3.4. Coroutines et StateFlow

Les coroutines permettent d'effectuer les appels réseau sans bloquer le thread principal.

StateFlow permet aux ViewModels d'exposer les données et les états observés par les écrans.

## 3.5. Preferences DataStore

Preferences DataStore est utilisé pour sauvegarder les personnages ajoutés aux favoris.

Les favoris sont conservés localement, même après la fermeture de l'application.

---

# 4. Architecture de l'application

## 4.1. Architecture MVVM

L'application utilise l'architecture **MVVM (Model – View – ViewModel)**.

Cette architecture permet de séparer les responsabilités et de rendre le code plus organisé, lisible et facile à maintenir.

Elle repose sur trois éléments principaux.

### Model

Le Model représente les données utilisées par l'application.

Il contient notamment les modèles Kotlin :
- `Character`
- `Episode`
- `FavoriteCharacter`

### View

La View correspond à l'interface utilisateur.

Elle affiche les données et permet à l'utilisateur d'interagir avec l'application.

Les interfaces sont développées avec Jetpack Compose.

### ViewModel

Le ViewModel gère les données et les états nécessaires à l'interface.

Il récupère les informations depuis les sources de données et les expose aux écrans.

## 4.2. Schéma général de l'architecture

```text
                 UTILISATEUR
                      |
                      v
              INTERFACE UTILISATEUR
                 Jetpack Compose
                      |
                      v
                   VIEWMODEL
              Gestion des états
              et de la logique
                      |
                      v
                  REPOSITORY
                      |
               +------+------+
               |             |
               v             v
            RETROFIT      DATASTORE
               |             |
               v             v
          Rick and Morty   Favoris
               API        enregistrés
```

Cette organisation sépare l'affichage, la logique applicative et l'accès aux données.

---

# 5. Organisation du projet

L'organisation du code suit une séparation par responsabilités.

```text
com.example.projectandroid
│
├── data
│   ├── model
│   │   ├── Character.kt
│   │   ├── Episode.kt
│   │   └── FavoriteCharacter.kt
│   │
│   ├── remote
│   │   └── ApiService.kt
│   │
│   └── repository
│       └── FavoritesRepository.kt
│
├── navigation
│   ├── Routes.kt
│   └── AppNavigation.kt
│
├── ui
│   └── screens
│       ├── home
│       │   └── HomeScreen.kt
│       ├── categories
│       │   └── CategoriesScreen.kt
│       ├── details
│       │   └── DetailsScreen.kt
│       └── favorites
│           └── FavoritesScreen.kt
│
├── viewmodel
│   ├── MainViewModel.kt
│   └── FavoritesViewModel.kt
│
└── MainActivity.kt
```

*Remarque : cette arborescence représente l'organisation logique du projet. Les noms peuvent être adaptés à l'arborescence réelle du dépôt.*

---

# 6. Utilisation de l'API

## 6.1. Présentation

L'application utilise la **Rick and Morty API**, une API REST publique permettant de récupérer des informations sur les personnages et les épisodes de la série.

Site officiel :

https://rickandmortyapi.com/

Documentation :

https://rickandmortyapi.com/documentation

## 6.2. Endpoints utilisés

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/character` | Récupération des personnages |
| GET | `/character/{id}` | Détails d'un personnage |
| GET | `/episode` | Récupération des épisodes |
| GET | `/episode/{id}` | Détails d'un épisode |
| GET | `/character/{ids}` | Récupération de plusieurs personnages |

## 6.3. Recherche et filtres API

L'API permet d'utiliser des paramètres pour filtrer les résultats.

Exemples :

```http
/character?page=1
/character?name=Rick
/character?status=Alive
/character?species=Human
/episode?name=Pilot
```

Les paramètres sont transmis à l'API afin de récupérer les résultats correspondant aux critères sélectionnés.

## 6.4. Récupération des personnages

Lorsqu'un utilisateur ouvre la section des personnages, l'application effectue une requête vers l'API.

Les données reçues sont converties en objets Kotlin puis transmises au ViewModel.

Les informations affichées comprennent notamment :
- Nom.
- Statut.
- Espèce.
- Genre.
- Origine.
- Localisation.
- Image.

## 6.5. Récupération des épisodes

L'application récupère également les épisodes depuis l'API.

Chaque épisode contient notamment :
- Son nom.
- Son code.
- Sa date de diffusion.
- Les personnages associés.

Pour afficher les personnages associés à un épisode, l'application utilise une requête groupée permettant de récupérer plusieurs personnages à partir de leurs identifiants.

Cette approche permet de réduire le nombre de requêtes réseau.

---

# 7. Fonctionnalités principales

## 7.1. Page d'accueil

La page d'accueil est le point d'entrée de l'application.

Elle propose :
- Une présentation visuelle inspirée de la série.
- Un arrière-plan illustré.
- Un thème sombre.
- Des éléments vert néon.
- Un bouton principal pour commencer l'exploration.
- Une navigation vers les différentes sections.

## 7.2. Section des personnages

Cette section affiche les personnages récupérés depuis l'API.

L'utilisateur peut :
- Consulter la liste des personnages.
- Voir leurs informations principales.
- Sélectionner un personnage.
- Accéder à sa fiche détaillée.

## 7.3. Section des épisodes

Cette section permet de découvrir les épisodes disponibles.

L'utilisateur peut consulter les informations de chaque épisode et ouvrir une page de détails.

## 7.4. Recherche et filtres

L'application propose des fonctionnalités de recherche et de filtrage.

Pour les personnages, les critères peuvent inclure :
- Le nom.
- Le statut.
- L'espèce.
- Le type.
- Le genre.

Pour les épisodes, la recherche peut être effectuée à partir :
- Du nom de l'épisode.
- Du code de l'épisode.

Ces fonctionnalités facilitent la recherche d'informations dans les listes.

## 7.5. Pagination

Les données de l'API sont organisées en plusieurs pages.

L'application prend en charge la pagination pour permettre de consulter progressivement les résultats disponibles.

Cela évite de charger tous les éléments en une seule fois.

## 7.6. Détails d'un personnage

Lorsqu'un personnage est sélectionné, une page détaillée affiche ses informations :

- Image.
- Nom.
- Statut.
- Espèce.
- Genre.
- Origine.
- Localisation.

Depuis cette page, l'utilisateur peut également ajouter ou retirer le personnage de ses favoris.

## 7.7. Détails d'un épisode

La page de détails d'un épisode présente :

- Le nom de l'épisode.
- Son code.
- Sa date de diffusion.
- Les personnages associés.

Les personnages affichés peuvent être sélectionnés afin d'accéder à leurs propres pages de détails.

## 7.8. Gestion des favoris

L'application dispose d'un système de favoris permettant de conserver une collection personnelle de personnages.

L'utilisateur peut ajouter ou retirer un personnage depuis sa page de détails.

Les favoris sont sauvegardés localement grâce à Preferences DataStore.

Les informations conservées sont :
- Identifiant.
- Nom.
- Statut.
- Espèce.
- Image.

La liste des favoris est accessible depuis la navigation principale.

**Avantage :** les favoris restent disponibles après la fermeture et le redémarrage de l'application, sans avoir besoin de les récupérer à nouveau depuis l'API.

---

# 8. Navigation

La navigation entre les écrans est gérée avec Navigation Compose.

Les routes principales sont centralisées dans le fichier `Routes.kt`.

| Route | Écran |
|---|---|
| `home` | Page d'accueil |
| `categories/{section}` | Personnages ou épisodes |
| `details/{type}/{id}` | Détails d'un élément |
| `favorites` | Liste des favoris |

Lorsqu'un utilisateur sélectionne un personnage ou un épisode, son type et son identifiant sont transmis à la page de détails.

Cette approche permet de réutiliser le même écran de détails pour les différents types de contenus.

---

# 9. Gestion des données

L'application distingue les données distantes des données locales.

## 9.1. Données distantes

Les personnages et les épisodes sont récupérés depuis l'API.

Retrofit effectue les appels réseau et Gson convertit les réponses JSON.

Les ViewModels exposent ensuite les résultats aux interfaces.

## 9.2. Données locales

Les favoris sont conservés sur l'appareil avec Preferences DataStore.

Ils restent disponibles indépendamment des appels à l'API.

## 9.3. Gestion des états

Les états sont gérés dans les ViewModels et observés par les écrans Compose.

Ils permettent notamment de représenter :
- Le chargement des données.
- L'affichage des résultats.
- L'absence de résultats.
- Les erreurs de récupération.
- La mise à jour des favoris.

L'interface peut ainsi s'adapter automatiquement aux changements de données.

---

# 10. Installation et lancement

## 10.1. Prérequis

Pour exécuter le projet, il faut disposer de :

- Android Studio.
- Android SDK compatible avec le projet.
- Kotlin.
- Un émulateur Android ou un appareil physique.
- Une connexion Internet pour accéder à l'API.

## 10.2. Cloner le dépôt GitHub

Ouvrir un terminal et exécuter :

```bash
git clone [URL_DU_DEPOT_GITHUB]
```

Remplacer `[URL_DU_DEPOT_GITHUB]` par l'adresse réelle du dépôt.

## 10.3. Ouvrir le projet

1. Lancer Android Studio.
2. Sélectionner **Open**.
3. Choisir le dossier du projet cloné.
4. Attendre la synchronisation Gradle.
5. Vérifier que les dépendances sont téléchargées.

## 10.4. Exécuter l'application

1. Sélectionner un émulateur Android ou connecter un appareil.
2. Vérifier la configuration de lancement.
3. Cliquer sur **Run**.
4. Attendre l'installation et le démarrage de l'application.

## 10.5. Connexion Internet

Une connexion Internet est nécessaire pour récupérer les personnages et les épisodes depuis l'API.

Les favoris déjà enregistrés sont conservés localement sur l'appareil.

---

# 11. Tests et vérifications

Les principales fonctionnalités à vérifier sont les suivantes :

| Fonctionnalité | Résultat attendu |
|---|---|
| Page d'accueil | Affichage correct |
| Liste des personnages | Données récupérées depuis l'API |
| Liste des épisodes | Données récupérées depuis l'API |
| Recherche | Résultats correspondant au critère |
| Filtres | Résultats mis à jour |
| Pagination | Chargement des pages suivantes |
| Détails personnage | Informations affichées |
| Détails épisode | Informations affichées |
| Personnages d'un épisode | Personnages associés visibles |
| Ajout aux favoris | Personnage sauvegardé |
| Suppression des favoris | Personnage retiré |
| Persistance | Favoris conservés après redémarrage |
| Navigation | Accès correct aux différents écrans |

---

# 12. Difficultés rencontrées et solutions

## 12.1. Gestion des appels réseau

Les appels réseau peuvent prendre du temps ou échouer.

Les coroutines permettent de réaliser ces opérations de manière asynchrone sans bloquer l'interface utilisateur.

## 12.2. Chargement des personnages d'un épisode

Un épisode peut être associé à de nombreux personnages.

Effectuer une requête individuelle pour chaque personnage peut générer un grand nombre d'appels réseau.

Pour améliorer ce fonctionnement, l'application utilise un endpoint permettant de récupérer plusieurs personnages en une seule requête groupée.

Cette solution réduit le nombre de requêtes et limite les risques de limitation du service API.

## 12.3. Conservation des favoris

Les favoris doivent rester disponibles après la fermeture de l'application.

Preferences DataStore permet de sauvegarder les informations localement et de les récupérer lors des prochaines ouvertures.

## 12.4. Organisation du code

La séparation entre les écrans, les ViewModels, les modèles et les sources de données permet de rendre le projet plus clair et plus facile à maintenir.

---

# 13. Améliorations possibles

Plusieurs évolutions pourraient être envisagées :

- Ajouter une gestion plus avancée des erreurs réseau.
- Améliorer les indicateurs de chargement.
- Ajouter des tests unitaires.
- Ajouter des tests d'interface utilisateur.
- Ajouter des options de tri supplémentaires.
- Améliorer l'accessibilité.
- Ajouter une gestion de compte utilisateur.
- Synchroniser les favoris entre plusieurs appareils.

Ces améliorations pourraient renforcer la robustesse et enrichir l'expérience utilisateur.

---

# 14. Conclusion

**Rick and Morty Explorer** est une application Android native qui permet d'explorer les personnages et les épisodes de la série Rick and Morty à partir d'une API REST.

Ce projet a permis de mettre en pratique plusieurs concepts importants du développement mobile moderne : Kotlin, Jetpack Compose, Retrofit, les coroutines, StateFlow, Navigation Compose et Preferences DataStore.

L'architecture MVVM permet de structurer le code et de séparer les différentes responsabilités de l'application.

Le système de favoris apporte une fonctionnalité de personnalisation grâce à la sauvegarde locale des personnages sélectionnés.

Ce projet constitue une mise en pratique des connaissances acquises en développement Android, en conception d'interfaces et en communication avec des services web.

---

# 15. Ressources et références

- [Rick and Morty API](https://rickandmortyapi.com/)
- [Documentation officielle de l'API](https://rickandmortyapi.com/documentation)
- [Android Developers](https://developer.android.com/)
- [Documentation Kotlin](https://kotlinlang.org/docs/home.html)
- [Jetpack Compose](https://developer.android.com/develop/ui/compose)
- [Retrofit](https://square.github.io/retrofit/)
- [Preferences DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [GitHub](https://github.com/)

---

**Fin de la documentation – Rick and Morty Explorer**
