# 🏢 WorkSpace Book — Gestion des Réservations de Salles et Équipements

![Java](https://shields.io)
![Quarkus](https://shields.io)
![MySQL](https://shields.io)
![TailwindCSS](https://shields.io)

> **Projet de stage (1 mois)** — Application web de gestion centralisée des réservations de salles de réunion, véhicules de service et équipements partagés, avec tableau de bord statistique de restitution.

---

## 📋 1. Présentation et Objectifs

En entreprise, la réservation manuelle des ressources partagées (salles, vidéoprojecteurs, véhicules) entraîne fréquemment des conflits d'horaires et une sous-utilisation du matériel. **WorkSpace Book** résout cette problématique en offrant :
* Une consultation en temps réel de la disponibilité des ressources.
* Un moteur de réservation avec **détection automatique des chevauchements horaires**.
* Une séparation claire des droits entre **Employés** et **Administrateurs**.
* Un **tableau de bord décisionnel** (KPI et graphiques) pour suivre le taux d'occupation.

---

## ⚙️ 2. Spécifications Fonctionnelles

### 2.1 Acteurs et Rôles (RBAC)
* **Employé (`EMPLOYEE`) :**
  * S'authentifier sur la plateforme.
  * Consulter le catalogue des salles/équipements et filtrer par catégorie ou capacité.
  * Réserver une ressource sur un créneau disponible.
  * Consulter et annuler ses propres réservations à venir.
* **Administrateur (`ADMIN`) :**
  * Tous les droits d'un employé.
  * Gérer le catalogue (ajouter, modifier ou désactiver une ressource en maintenance).
  * Gérer les comptes utilisateurs et leurs rôles.
  * Consulter les statistiques globales et annuler n'importe quelle réservation si nécessaire.

### 2.2 Modules et Pages de l'Application (5 pages)
1. **`login.html`** : Authentification sécurisée et redirection selon le rôle.
2. **`index.html`** : Tableau de bord (KPI du jour, graphiques hebdomadaires et par catégorie, planning du jour).
3. **`rooms.html`** : Catalogue interactif des ressources avec filtres et modale de réservation rapide.
4. **`my-bookings.html`** : Historique personnel des réservations avec option d'annulation.
5. **`admin.html`** : Espace d'administration (CRUD des salles/équipements et gestion des utilisateurs).

### 2.3 Règles de Gestion (RG)
* **RG-01 (Cohérence temporelle) :** L'heure de fin doit être strictement postérieure à l'heure de début, et la réservation doit être planifiée dans le futur.
* **RG-02 (Anti-chevauchement) :** Deux réservations confirmées (`CONFIRMED`) sur une même ressource ne peuvent pas se chevaucher (`Nouveau Début < Fin Existante` ET `Nouvelle Fin > Début Existant`).
* **RG-03 (Disponibilité ressource) :** Une ressource désactivée (`is_active = false`) ne peut plus recevoir de nouvelles réservations.
* **RG-04 (Traçabilité) :** L'annulation passe le statut à `CANCELLED` sans suppression physique en base afin de préserver l'historique statistique.

---

## 🏗️ 3. Architecture Technique

L'application repose sur une **architecture monolithique modulaire en 3 tiers** :

```text
[ Navigateur Web ]  <--- (HTML / Tailwind / JS Fetch) --->  [ Back-End Quarkus ]  <--- (JDBC / Panache) --->  [ Base MySQL ]
  (Présentation)                                            (API REST & Métier)                                (Persistance)
```

### Stack Technique
* **Back-End :** Java 17/21, **Quarkus 3.x**
  * *Quarkus REST (JAX-RS) & Jackson* : Exposition d'API RESTful et sérialisation JSON.
  * *Hibernate ORM with Panache* : Accès aux données et mapping objet-relationnel simplifié.
  * *Hibernate Validator* : Validation stricte des données entrantes (`@NotNull`, `@Future`, `@Email`).
  * *Quarkus Security* : Authentification et contrôle d'accès par rôles (`@RolesAllowed`).
* **Base de données :** **MySQL 8.x** avec indexation composite sur les créneaux horaires.
* **Front-End :** **HTML5**, **Tailwind CSS** (via CDN), **JavaScript ES6+ (`fetch` API)** et **Chart.js** pour la restitution graphique.

### Arborescence du Projet
```text
src/main/
├── java/com/workspacebook/
│   ├── entity/         # Entités JPA/Panache (User, Room, Booking)
│   ├── dto/            # Objets de transfert (Requête / Réponse API)
│   ├── service/        # Logique métier, détection de conflits et statistiques
│   ├── resource/       # Contrôleurs REST (/api/rooms, /api/bookings, /api/stats)
│   └── exception/      # Gestion centralisée des erreurs HTTP (400, 404, 409)
└── resources/
    ├── META-INF/resources/  # Pages HTML (index, login, rooms, my-bookings, admin) + JS
    └── application.properties # Configuration MySQL, port serveur et logs
```

---

## 🗄️ 4. Modèle de Données (MCD / MLD)

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "effectue"
    ROOMS ||--o{ BOOKINGS : "est reservee dans"

    USERS {
        bigint id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        enum role "EMPLOYEE, ADMIN"
        varchar department
        timestamp created_at
    }

    ROOMS {
        bigint id PK
        varchar name
        enum category "MEETING_ROOM, VEHICLE, EQUIPMENT"
        int capacity
        varchar location
        boolean is_active
    }

    BOOKINGS {
        bigint id PK
        bigint user_id FK
        bigint room_id FK
        varchar title
        datetime start_time
        datetime end_time
        enum status "CONFIRMED, CANCELLED, COMPLETED"
        timestamp created_at
    }
```

---

## 🚀 5. Installation et Démarrage Rapide

### Prérequis
* **JDK 17** ou **21**
* **MySQL 8.0+**
* **Maven 3.8+** (ou utilisation du wrapper `./mvnw` inclus)

### Étapes de lancement
1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com
   cd workspace-book
   ```

2. **Créer la base de données MySQL :**
   ```sql
   CREATE DATABASE booking_system CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

3. **Configurer `src/main/resources/application.properties` :**
   ```properties
   quarkus.datasource.db-kind=mysql
   quarkus.datasource.username=root
   quarkus.datasource.password=votre_mot_de_passe
   quarkus.datasource.jdbc.url=jdbc:mysql://localhost:3306/booking_system?useSSL=false&serverTimezone=UTC
   quarkus.hibernate-orm.database.generation=update
   ```

4. **Démarrer l'application en mode développement :**
   ```bash
   ./mvnw quarkus:dev
   ```
   L'application et le tableau de bord sont accessibles sur : `http://localhost:8080`
