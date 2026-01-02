# Documentation Backend E-Bank - Spring Boot

## Vue d'ensemble

Application bancaire en ligne développée avec Spring Boot, offrant des services de gestion de comptes bancaires (courants et épargne), clients et opérations bancaires.

## Stack Technique

- **Framework**: Spring Boot 3.x
- **Langage**: Java 17+
- **Base de données**: H2 / PostgreSQL / MySQL
- **ORM**: Spring Data JPA / Hibernate
- **Sécurité**: Spring Security
- **Build**: Maven
- **Documentation API**: SpringDoc OpenAPI (Swagger)

## Architecture du projet

### Structure des packages

```
net.saad.ebank_backend
├── EBankBackendApplication.java   # Classe principale Spring Boot
├── dtos/                          # Data Transfer Objects
├── entities/                      # Entités JPA
│   ├── BankAccount.java          # Classe abstraite (compte bancaire)
│   ├── CurrentAccount.java       # Compte courant
│   ├── SavingAccount.java        # Compte épargne
│   ├── Customer.java             # Client
│   └── Operation.java            # Opération bancaire
├── mappers/                       # Mappers DTO ↔ Entity
├── repositories/                  # Interfaces Repository (Spring Data JPA)
├── services/                      # Services métier
└── web/                          # Controllers REST
```

### Architecture en couches

L'application suit le pattern architectural en couches classique :

```
Web Layer (Controllers) → Exposition des API REST
        ↓
Service Layer (Business Logic) → Logique métier
        ↓
Repository Layer (Data Access) → Accès aux données
        ↓
Database → Persistance
```

## Modèle de données

### Entités principales

#### Customer (Client)

Représente un client de la banque.

**Attributs** :
- `id` : Identifiant unique du client (Long, auto-généré)
- `name` : Nom complet du client (String)
- `email` : Adresse email du client (String)
- `bankAccounts` : Liste des comptes bancaires du client (relation One-to-Many)

#### BankAccount (Compte Bancaire)

Classe abstraite représentant un compte bancaire générique. Utilise l'héritage JPA avec stratégie SINGLE_TABLE.

**Attributs communs** :
- `id` : Numéro de compte ou RIB (String)
- `balance` : Solde du compte (double)
- `createdAt` : Date de création du compte (Date)
- `status` : Statut du compte (AccountStatus : CREATED, ACTIVATED, SUSPENDED)
- `customer` : Client propriétaire du compte (relation Many-to-One)
- `operations` : Liste des opérations effectuées sur le compte (relation One-to-Many)

#### CurrentAccount (Compte Courant)

Hérite de BankAccount. Représente un compte courant avec découvert autorisé.

**Attributs spécifiques** :
- `overDraft` : Montant du découvert autorisé (double)

#### SavingAccount (Compte Épargne)

Hérite de BankAccount. Représente un compte épargne rémunéré.

**Attributs spécifiques** :
- `interestRate` : Taux d'intérêt annuel en pourcentage (double)

#### Operation (Opération bancaire)

Représente une transaction bancaire (débit ou crédit).

**Attributs** :
- `id` : Identifiant unique de l'opération (Long, auto-généré)
- `operationDate` : Date et heure de l'opération (Date)
- `amount` : Montant de l'opération (double)
- `type` : Type d'opération (OperationType : DEBIT ou CREDIT)
- `description` : Description de l'opération (String)
- `bankAccount` : Compte concerné par l'opération (relation Many-to-One)

### Enumerations

#### AccountStatus
États possibles d'un compte bancaire :
- `CREATED` : Compte créé mais pas encore activé
- `ACTIVATED` : Compte actif et opérationnel
- `SUSPENDED` : Compte temporairement bloqué

#### OperationType
Types d'opérations bancaires :
- `DEBIT` : Retrait d'argent, paiement sortant
- `CREDIT` : Dépôt d'argent, virement entrant

### Relations entre entités

- **Customer ↔ BankAccount** : Un client peut avoir plusieurs comptes (One-to-Many)
- **BankAccount → CurrentAccount/SavingAccount** : Héritage (SINGLE_TABLE)
- **BankAccount ↔ Operation** : Un compte peut avoir plusieurs opérations (One-to-Many)

## Couche Repository

Les repositories utilisent Spring Data JPA pour l'accès aux données.

### CustomerRepository
- Opérations CRUD héritées de JpaRepository
- Recherche de client par email
- Recherche de clients par nom (recherche partielle)

### BankAccountRepository
- Opérations CRUD héritées de JpaRepository
- Récupération des comptes d'un client spécifique
- Filtrage des comptes par statut

### OperationRepository
- Opérations CRUD héritées de JpaRepository
- Récupération des opérations d'un compte spécifique
- Tri des opérations par date (ordre décroissant)
- Pagination des opérations pour affichage par page

## DTOs (Data Transfer Objects)

Les DTOs permettent de découpler la couche présentation de la couche persistance.

### CustomerDTO
Transfert des données client vers le frontend, contenant l'id, le nom et l'email.

### BankAccountDTO
Interface ou classe abstraite pour les comptes bancaires, contenant les informations communes (id, balance, date de création, statut, customer).

### CurrentAccountDTO
DTO pour compte courant, incluant le découvert autorisé en plus des informations de base.

### SavingAccountDTO
DTO pour compte épargne, incluant le taux d'intérêt en plus des informations de base.

### OperationDTO
DTO pour les opérations, contenant l'id, la date, le montant, le type et la description.

### DTOs de requête
- **DebitDTO** : Pour les demandes de débit (accountId, amount, description)
- **CreditDTO** : Pour les demandes de crédit (accountId, amount, description)
- **TransferDTO** : Pour les virements (accountIdSource, accountIdDestination, amount)

### AccountHistoryDTO
DTO pour l'historique paginé contenant les informations du compte, la liste des opérations, le numéro de page et la taille de page.

## Couche Mapper

Les mappers assurent la conversion bidirectionnelle entre entités et DTOs.

### BankAccountMapper
Responsable de la conversion entre :
- Customer ↔ CustomerDTO
- CurrentAccount ↔ CurrentAccountDTO
- SavingAccount ↔ SavingAccountDTO
- Operation ↔ OperationDTO

Utilisation possible de MapStruct pour automatiser ces conversions.

## Couche Service

### BankAccountService (Interface)

Définit le contrat des opérations métier disponibles :

**Gestion des clients** :
- Créer, consulter, modifier et supprimer un client
- Lister tous les clients
- Rechercher des clients par mot-clé

**Gestion des comptes** :
- Créer un compte courant avec découvert autorisé
- Créer un compte épargne avec taux d'intérêt
- Consulter les détails d'un compte
- Lister tous les comptes
- Récupérer les comptes d'un client spécifique

**Opérations bancaires** :
- Débiter un compte
- Créditer un compte
- Effectuer un virement entre deux comptes
- Consulter l'historique des opérations (complet ou paginé)

### BankAccountServiceImpl

Implémentation de l'interface avec la logique métier :

**Logique de débit** :
- Vérification de l'existence du compte
- Vérification du solde suffisant
- Création de l'opération de type DEBIT
- Mise à jour du solde du compte

**Logique de crédit** :
- Vérification de l'existence du compte
- Création de l'opération de type CREDIT
- Mise à jour du solde du compte

**Logique de virement** :
- Effectue un débit sur le compte source
- Effectue un crédit sur le compte destination
- Transaction atomique pour garantir la cohérence

Les services sont annotés avec @Transactional pour garantir l'intégrité des données.

## Couche Web (Controllers REST)

### CustomerRestController

Expose les endpoints REST pour la gestion des clients :
- Liste de tous les clients
- Détails d'un client spécifique
- Création d'un nouveau client
- Modification d'un client existant
- Suppression d'un client
- Recherche de clients par mot-clé

### BankAccountRestController

Expose les endpoints REST pour la gestion des comptes et opérations :
- Liste de tous les comptes
- Détails d'un compte spécifique
- Liste des comptes d'un client
- Historique complet des opérations d'un compte
- Historique paginé des opérations
- Effectuer un débit
- Effectuer un crédit
- Effectuer un virement

Tous les controllers utilisent l'annotation @CrossOrigin pour autoriser les requêtes depuis le frontend.

## API REST Endpoints

### Gestion des clients

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/customers` | Récupère la liste de tous les clients |
| GET | `/api/customers/{id}` | Récupère les détails d'un client |
| POST | `/api/customers` | Crée un nouveau client |
| PUT | `/api/customers/{id}` | Met à jour un client existant |
| DELETE | `/api/customers/{id}` | Supprime un client |
| GET | `/api/customers/search?keyword={keyword}` | Recherche des clients par mot-clé |

### Gestion des comptes et opérations

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/accounts` | Récupère la liste de tous les comptes |
| GET | `/api/accounts/{id}` | Récupère les détails d'un compte |
| GET | `/api/accounts/customer/{customerId}` | Récupère les comptes d'un client |
| GET | `/api/accounts/{id}/operations` | Récupère l'historique complet des opérations |
| GET | `/api/accounts/{id}/pageOperations?page=0&size=5` | Récupère l'historique paginé |
| POST | `/api/accounts/debit` | Effectue un débit sur un compte |
| POST | `/api/accounts/credit` | Effectue un crédit sur un compte |
| POST | `/api/accounts/transfer` | Effectue un virement entre deux comptes |

## Gestion des exceptions

### Exceptions personnalisées

L'application définit des exceptions métier spécifiques :

**CustomerNotFoundException** : Levée lorsqu'un client demandé n'existe pas dans la base de données.

**BankAccountNotFoundException** : Levée lorsqu'un compte bancaire demandé n'existe pas.

**BalanceNotSufficientException** : Levée lors d'une tentative de débit avec un solde insuffisant.

### GlobalExceptionHandler

Un gestionnaire global d'exceptions intercepte toutes les exceptions et renvoie des réponses HTTP appropriées :
- 404 NOT FOUND pour les ressources introuvables
- 400 BAD REQUEST pour les opérations invalides (solde insuffisant)
- Format de réponse uniforme avec code d'erreur et message

## Configuration

### Application Properties

**Configuration du serveur** :
- Port d'écoute : 8085 (par défaut)

**Configuration de la base de données H2** :
- URL JDBC pour base mémoire
- Console H2 activée pour le debug
- Mode create pour recréer le schéma à chaque démarrage

**Configuration JPA/Hibernate** :
- Affichage des requêtes SQL dans les logs
- DDL auto : create (recréation automatique du schéma)
- Dialecte H2

**Alternative PostgreSQL** :
Configuration commentée disponible pour basculer vers PostgreSQL en production.

## Initialisation des données

L'application peut implémenter CommandLineRunner pour initialiser des données de test au démarrage :
- Création de clients de test
- Création de comptes courants et épargne
- Génération d'opérations bancaires aléatoires
- Affichage des données créées dans les logs

Utile pour le développement et les tests.

## Tests

### Structure des tests

Les tests sont organisés dans le package test avec la même structure que le code source.

**Types de tests recommandés** :
- Tests unitaires des services avec Mockito
- Tests d'intégration des repositories avec @DataJpaTest
- Tests des controllers REST avec MockMvc
- Tests de bout en bout avec base H2 en mémoire

### Outils de test

- JUnit 5 pour l'exécution des tests
- Mockito pour les mocks
- Spring Boot Test pour l'intégration
- AssertJ pour les assertions fluides
- H2 comme base de données de test

## Déploiement

### Prérequis

- JDK 17 ou supérieur
- Maven 3.6+ ou Gradle
- PostgreSQL (pour production) ou H2 (pour développement)

### Build et exécution

**Avec Maven** :
- Build : `mvn clean install`
- Exécution : `mvn spring-boot:run`
- Package : `mvn package` puis `java -jar target/ebank-backend-0.0.1-SNAPSHOT.jar`

**Avec les wrappers fournis** :
- Linux/Mac : `./mvnw spring-boot:run`
- Windows : `mvnw.cmd spring-boot:run`

### Profils Spring

Possibilité de créer différents profils :
- `dev` : Base H2, logs détaillés
- `prod` : PostgreSQL, logs minimaux
- `test` : Configuration de test

## Améliorations futures

### Fonctionnalités métier
- Gestion des bénéficiaires pour virements récurrents
- Planification de virements automatiques
- Génération de relevés bancaires (PDF)
- Gestion des prêts et crédits
- Cartes bancaires associées aux comptes
- Notifications par email/SMS

### Aspects techniques
- Authentification et autorisation (Spring Security + JWT)
- Validation des données avec Bean Validation
- Audit des opérations bancaires
- Cache avec Redis pour améliorer les performances
- API de documentation avec Swagger/OpenAPI
- Monitoring avec Spring Actuator
- Migration vers architecture microservices
- Event sourcing pour l'historique des comptes

### Sécurité
- Authentification à deux facteurs (2FA)
- Chiffrement des données sensibles
- Rate limiting pour prévenir les attaques
- HTTPS obligatoire en production

## Documentation API

La documentation interactive de l'API peut être générée avec SpringDoc OpenAPI (Swagger UI).

Accessible à : `http://localhost:8085/swagger-ui.html`

Permet de :
- Visualiser tous les endpoints disponibles
- Tester les requêtes directement depuis le navigateur
- Consulter les modèles de données (DTOs)
- Voir les codes de réponse possibles

## Points d'attention

### Cohérence des données
- Les opérations bancaires utilisent des transactions pour garantir la cohérence
- Un virement est une opération atomique (débit + crédit)
- Vérification systématique du solde avant débit

### Performance
- Pagination des opérations pour éviter de charger trop de données
- Index sur les colonnes fréquemment recherchées
- Lazy loading des relations pour optimiser les requêtes

### Sécurité
- Validation des entrées utilisateur
- Protection contre les injections SQL (via JPA)
- CORS configuré pour le frontend
- Gestion des erreurs sans exposer d'informations sensibles

## Conclusion

Cette architecture offre une base solide pour une application bancaire, avec une séparation claire des responsabilités et une structure extensible pour les évolutions futures.
