# 🚗 CarLink — Application répartie de location de voitures

**CarLink** est un projet universitaire développé dans le cadre du module **Développement d'Applications Réparties (DAR)**. Il propose une plateforme web de location de véhicules permettant de consulter un catalogue, de gérer les comptes et d'effectuer des réservations.

Le projet a été conçu en **Java classique, sans Maven**, avec une architecture client–serveur mettant en pratique **Java RMI** et les **sockets TCP**.

## 🎯 Objectifs du projet

- Développer une application de gestion d'agence de location de voitures.
- Mettre en pratique la communication entre des programmes Java distincts.
- Gérer les disponibilités des véhicules et éviter les réservations conflictuelles.
- Proposer une interface web accessible depuis un navigateur.
- Conserver les données de l'application entre les exécutions.

## ✨ Fonctionnalités

- **Catalogue de véhicules** : consultation des voitures et de leurs informations.
- **Authentification** : accès aux espaces selon le rôle de l'utilisateur.
- **Réservations** : recherche par dates, création et annulation d'une réservation.
- **Contrôle des disponibilités** : prévention de la double réservation sur une même période.
- **Gestion d'agence** : consultation et gestion des véhicules et des réservations.
- **Administration** : fonctionnalités de supervision selon le rôle.
- **Persistance** : stockage local des informations de l'application.

## 🛠️ Technologies utilisées

| Domaine | Technologies |
|---|---|
| Langage principal | Java (JDK 21) |
| Communication répartie | Java RMI, sockets TCP |
| Interface web | HTML5, CSS3, JavaScript |
| Serveur HTTP | Serveur HTTP intégré au JDK |
| Stockage | Fichiers locaux (sans base SQL obligatoire) |
| Environnement de développement | IntelliJ IDEA |
| Gestion de dépendances | Aucune : **sans Maven** |

## 🏗️ Architecture

```text
                  +------------------------+
                  | Navigateur web         |
                  | HTML / CSS / JS        |
                  +-----------+------------+
                              |
                              | HTTP (port 8080)
                              v
                  +------------------------+
                  | Serveur web Java       |
                  | CarLinkWebApplication  |
                  +-----------+------------+
                              |
                    +---------+---------+
                    |                   |
                 Java RMI          Sockets TCP
                    |                   |
                    v                   v
           +----------------+  +----------------+
           | Serveur RMI    |  | Service TCP    |
           | Véhicules et   |  | Communication  |
           | réservations   |  | réseau         |
           +--------+-------+  +--------+-------+
                    |                   |
                    +---------+---------+
                              |
                              v
                       Stockage local
```

**Rôle de Java RMI :** le serveur web invoque des méthodes exécutées à distance par le serveur métier Java.

**Rôle des sockets TCP :** ils illustrent un autre mécanisme de communication réseau étudié en DAR.

> Le schéma présente l'architecture fonctionnelle du projet. Les chemins exacts des classes et du service TCP sont à vérifier dans la version de code utilisée.

## 📋 Prérequis

- **JDK 21** installé et configuré.
- **IntelliJ IDEA** (Community ou Ultimate).
- Un navigateur web moderne.

Aucune installation de Maven, Spring Boot, Tomcat ou MySQL n'est nécessaire pour cette version.

## ▶️ Installation et exécution avec IntelliJ IDEA

### 1. Ouvrir le projet

1. Télécharger ou cloner le dépôt.
2. Dans IntelliJ IDEA, sélectionner **File → Open**.
3. Choisir le dossier principal du projet.
4. Dans **File → Project Structure → Project**, sélectionner le **JDK 21**.
5. Si nécessaire, marquer le dossier `src` comme **Sources Root**.

### 2. Démarrer le serveur RMI

1. Rechercher la classe **`RmiServerMain.java`** dans le projet.
2. Ouvrir cette classe.
3. Cliquer sur le bouton vert **Run** à côté de la méthode `main()`.
4. Garder le serveur actif.

Le registre RMI utilise le port **1099** et le service distant le port **1100** dans la configuration prévue.

### 3. Démarrer le serveur web

1. Rechercher la classe **`CarLinkWebApplication.java`**.
2. Lancer sa méthode `main()`.
3. Conserver les deux programmes Java en cours d'exécution.

### 4. Accéder à l'application

Ouvrir dans le navigateur :

**http://localhost:8080**

> **Important :** lancer d'abord le serveur RMI, puis le serveur web. Si l'application ne démarre pas, vérifier les ports et les paramètres du JDK.

### Alternative sous Windows

Si les scripts sont présents à la racine du projet, ils permettent de lancer les serveurs en dehors d'IntelliJ :

```bat
start-rmi.cmd
start-web.cmd
```

## 👤 Comptes de démonstration

Ces identifiants correspondent aux comptes de test prévus pour la démonstration locale :

| Rôle | Adresse e-mail | Mot de passe |
|---|---|---|
| Client | `client@carlink.tn` | `Client123!` |
| Agence | `agence@carlink.tn` | `Agence123!` |
| Administrateur | `admin@carlink.tn` | `Admin123!` |

⚠️ **Comptes de démonstration uniquement** : ne pas réutiliser ces mots de passe dans une application déployée publiquement.

## 🧪 Scénario de démonstration DAR

1. Démarrer le serveur RMI et le serveur web.
2. Se connecter avec le compte client.
3. Consulter les véhicules disponibles.
4. Choisir une voiture et une période de location.
5. Confirmer la réservation.
6. Essayer de réserver la même voiture aux mêmes dates depuis une autre session.
7. Vérifier que la deuxième réservation est refusée.
8. Consulter la réservation depuis l'espace agence.

Ce scénario illustre la **communication à distance**, la **gestion des accès concurrents** et la **cohérence des données**.

## 📁 Organisation du projet

Les principaux éléments à identifier dans le dossier du projet sont :

- `RmiServerMain.java` : point d'entrée du serveur RMI.
- `CarLinkWebApplication.java` : point d'entrée du serveur web Java.
- Classes métier : utilisateurs, véhicules et réservations.
- Fichiers HTML / CSS / JavaScript : interface utilisateur.
- Fichiers de stockage local : données persistantes.
- `start-rmi.cmd` et `start-web.cmd` : scripts de démarrage Windows, s'ils sont présents.

## 🔐 Remarques

Ce projet est un **prototype pédagogique**. Le stockage local et les comptes de démonstration sont adaptés à un environnement de cours, pas à une exploitation publique sans renforcement de la sécurité. Les paiements réels ne sont pas intégrés.

## 🚀 Évolutions possibles

- Ajouter une base de données MySQL ou PostgreSQL.
- Ajouter des notifications par e-mail.
- Intégrer un véritable système de paiement sécurisé.
- Déployer les serveurs Java sur des machines distinctes.
- Ajouter des tests automatisés et une journalisation centralisée.

## 🎓 Contexte académique

**Module :** Développement d'Applications Réparties (DAR)  
**Type :** Mini-projet universitaire en équipe  
**Environnement :** Java sans Maven — IntelliJ IDEA

---

*CarLink — Browse • Book • Drive*
