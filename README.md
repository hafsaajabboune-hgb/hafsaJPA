# Projet JPA Hibernate - Gestion de Produits

##  Description
Ce projet est une application Java simple utilisant **JPA (Java Persistence API)** avec **Hibernate** pour gérer une liste de produits. 
Il permet d'effectuer des opérations CRUD (Créer, Lire) sur une base de données H2 en mémoire.

##  Technologies utilisées
- Java 8
- JPA 2.2
- Hibernate 5.6
- Base de données H2 (en mémoire)
- Maven

##  Structure du projethafsaJPA/
├── src/
│ ├── main/
│ │ ├── java/
│ │ │ └── com/
│ │ │ └── exampleH/
│ │ │ └── model/
│ │ │ ├── App.java
│ │ │ └── Produit.java
│ │ └── resources/
│ │ └── META-INF/
│ │ └── persistence.xml
├── pom.xml
└── README.md
##  Comment exécuter le projet

### Prérequis
- Java 8 installé
- Maven installé
- Git (optionnel)

### Étapes d'exécution

1. **Cloner le projet**
```bash
git clone https://github.com/hafsaajabboune-hgb/hafsaJPA.git
cd hafsaJPA
pour complier avec maven
mvn clean compile
pour executer l application
mvn exec:java -Dexec.mainClass="com.exampleH.model.App"                                                                                                                                  
