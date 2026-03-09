# Projet Hibernate Java – Gestion de Salles et Machines
## Description

Ce projet est une application Java utilisant **Hibernate** pour gérer des entités **Salle** et **Machine** avec une base de données MySQL.

L’objectif est de mettre en place :

* La configuration Hibernate avec Maven.

* Les entités JPA : Salle et Machine.

* Les services pour CRUD : SalleService et MachineService.

* Les tests unitaires avec **JUnit** pour valider le fonctionnement des services.

---
## Structure du projet

Voici les parties principales du projet :

* **entities/** : contient les classes Salle et Machine.

* **services/** : contient les services SalleService et MachineService.

* **test/**  : contient les tests JUnit SalleServiceTest et MachineServiceTest.

* **Test.java** : classe de test pour créer des objets et vérifier la persistance.

* **pom.xml** : configuration Maven avec dépendances Hibernate et JUnit.

---
## Screenshot de la structure du projet.
![alt](screens/img0.jpg)
---
# Fonctionnalités

**1. Gestion des Salles** : création, lecture, mise à jour, suppression.

**2. Gestion des Machines** : création, lecture, mise à jour, suppression, recherche par date d’achat.

**3. Tests unitaires** : valident toutes les opérations CRUD et la méthode findBetweenDate.

---
## Résultats de Test
**1. Résultats de Test.java**
### 1.Affichage des salles et leurs machines

Cette méthode permet de vérifier la relation entre les entités Salle et Machine en affichant chaque salle avec les machines qui lui sont associées.

### Résultat d'exécution

![Execution](screens/img1.jpg)
### 2. Afficher toutes les machines achetées dans une période donnée

Cette méthode permet de filtrer et afficher les machines selon leur date d’achat.

### Résultat d'exécution

![Execution1](screens/img2.jpg)


**2. Résultats JUnit – SalleServiceTest**

Tests CRUD pour l’entité **Salle**.

---
**3. Résultats JUnit – MachineServiceTest**

Tests CRUD et recherche par date pour l’entité **Machine**.

---
## Conclusion

Le projet montre comment utiliser **Spring** pour gérer l’injection de dépendances et **Hibernate** pour la persistance des entités dans une base MySQL. Les **tests JUnit** confirment que les opérations CRUD fonctionnent correctement.
