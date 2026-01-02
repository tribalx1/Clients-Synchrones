# 🚗 Étude de cas : Clients Synchrones (RestTemplate vs Feign vs WebClient)

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2022.x-blue)](https://spring.io/projects/spring-cloud)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📝 Présentation
Ce projet est une étude de cas comparative sur l'implémentation de clients synchrones dans une architecture microservices. L'objectif est d'analyser et de comparer trois approches majeures pour la communication inter-services : **RestTemplate**, **Feign Client**, et **WebClient**.

L'écosystème utilise **Eureka** pour la découverte de services, permettant une communication fluide et dynamique entre les composants.

---

## 🏗️ Architecture du Projet
Le projet est composé de trois modules principaux :

| Module | Description | Port |
| :--- | :--- | :--- |
| **`eureka-server`** | Serveur de nommage et de découverte. | `8761` |
| **`service-voiture`** | Microservice producteur fournissant les données sur les véhicules. | `8081` |
| **`service-client`** | Microservice consommateur intégrant les trois types de clients. | `8082` |

---

## 🚀 Clients Comparés

1.  **RestTemplate** : Le client classique de Spring (bloquant). Simple mais entrant en phase de dépréciation au profit de WebClient.
2.  **OpenFeign** : Client déclaratif qui facilite l'écriture de clients HTTP en utilisant des annotations Spring.
3.  **WebClient** : Client moderne, réactif et non bloquant, recommandé pour les nouvelles applications.

---

## 🛠️ Technologies Utilisées
- **Java 17+**
- **Spring Boot**
- **Spring Cloud Netflix Eureka**
- **Spring Cloud OpenFeign**
- **Spring WebFlux** (pour WebClient)
- **Maven**
- **JMeter** (pour les tests de charge)

---

## 🏁 Guide de Lancement

### 1. Prérequis
- Java JDK 17 ou supérieur.
- Maven installé ou via Wrapper.

### 2. Démarrage des Services
 respectez l'ordre suivant :
1.  **Eureka Server** :
    ```bash
    cd eureka-server && mvn spring-boot:run
    ```
2.  **Service Voiture** :
    ```bash
    cd service-voiture && mvn spring-boot:run
    ```
3.  **Service Client** :
    ```bash
    cd service-client && mvn spring-boot:run
    ```

### 3. Accès aux Interfaces
- **Dashboard Eureka** : [http://localhost:8761](http://localhost:8761)
- **API Voiture** : [http://localhost:8081/voitures](http://localhost:8081/voitures)
- **Client Endpoints** : [http://localhost:8082/api/test/...](http://localhost:8082/api/test/...)

---

## 📊 Critères de Comparaison
- **Facilité de développement** (Code boilerplate vs Déclaratif)
- **Performance** (Latence sous charge)
- **Gestion des erreurs**
- **Flexibilité de configuration**

---

## 👨‍💻 Auteurs
Projet réalisé dans le cadre d'un laboratoire sur les architectures microservices.

---
*Version optimisée pour le déploiement et la démonstration.*