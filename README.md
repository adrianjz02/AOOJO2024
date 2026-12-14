# JO 2024 – Application de gestion des Jeux Olympiques

Application web de gestion des données des Jeux Olympiques de Paris 2024 : athlètes, pays participants et comptes utilisateurs.

Projet réalisé à trois dans le cadre du cours d'analyse et conception orientées objet (AOO) de la Licence 3 MIAGE, Université Paris 1 Panthéon-Sorbonne (2024).

## Fonctionnalités

- Inscription et connexion des utilisateurs (mots de passe chiffrés avec BCrypt)
- Consultation, ajout, modification et suppression des athlètes et des pays
- Fiche détaillée de chaque athlète
- Liste d'athlètes favoris par utilisateur
- Carte des pays participants

## Stack technique

- Java 17, Spring Boot 3.2
- Spring MVC, Thymeleaf
- Spring Security
- Spring Data JPA / Hibernate, MySQL
- JUnit 5, Mockito
- Maven

## Architecture

Architecture en couches :

```
jo2024/src/main/java/com/jeuxolympiques/jo2024/
├── controller/    # contrôleurs MVC (athlètes, pays, utilisateurs, sécurité)
├── service/       # logique métier
├── persistence/   # repositories Spring Data JPA
├── model/         # entités (User, Athlete, Country, Role)
├── security/      # configuration Spring Security
├── handler/       # gestion des succès et échecs d'authentification et d'inscription
└── Exception/     # exceptions métier
```

## Lancer le projet

Prérequis : Java 17 et un serveur MySQL local.

1. Créer la base de données :
   ```sql
   CREATE DATABASE aoojo2024;
   ```
2. Adapter si besoin les identifiants dans `jo2024/src/main/resources/application.properties`.
3. Lancer l'application :
   ```bash
   cd jo2024
   ./mvnw spring-boot:run
   ```
4. Ouvrir http://localhost:8080/accueil

## Tests

```bash
cd jo2024
./mvnw test
```

La suite couvre les contrôleurs, les services, les modèles et les handlers de sécurité.

## Ma contribution

- Mise en place de l'authentification avec Spring Security : configuration, inscription, connexion et déconnexion, gestion des erreurs
- Écriture de la majeure partie des tests unitaires (JUnit, Mockito)
- Participation aux modèles Athlete et Country et à la gestion des athlètes favoris
