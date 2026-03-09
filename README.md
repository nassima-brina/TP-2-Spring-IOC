# TP 2 : Spring IOC
## Description :
#### Ce projet est une application Java utilisant le framework Spring afin de démontrer les concepts d’Inversion de Contrôle (IoC) et d’Injection de Dépendances (DI) à l’aide des annotations.L’application est structurée en plusieurs couches (DAO, Métier et Présentation) où Spring gère automatiquement la création des objets et l’injection des dépendances.
## Objectif :
#### - Comprendre le principe de l’Inversion de Contrôle (IoC) avec Spring.
#### - Utiliser les annotations Spring pour déclarer et gérer les beans.
#### - Mettre en place l’Injection de Dépendances (DI) entre les couches de l’application.
#### - Découvrir comment Spring sélectionne une implémentation avec @Qualifier.
#### - Tester différentes configurations (annotations, XML, profils).
## Technologies utilisées :
#### - Java
#### - Spring Framework (Spring Context)
#### - Maven
#### - JUnit
#### -  IntelliJ IDEA
## Structure du projet :

![WhatsApp Image 2026-03-09 at 23 13 34](https://github.com/user-attachments/assets/9cbeac14-28a2-41ad-b189-41934be486d7)

## Explication :
#### - IDao : interface représentant la couche d’accès aux données.
#### - DaoImpl / DaoImpl2 : implémentations de l’interface DAO retournant différentes valeurs.
#### - IMetier : interface définissant la logique métier.
#### - MetierImpl : implémentation métier qui utilise une DAO injectée par Spring.
#### - Presentation2 : classe principale qui démarre l’application avec une configuration basée sur les annotations.
#### - PresentationXML : version alternative utilisant une configuration XML.
#### - applicationContext.xml : fichier de configuration Spring pour l’injection des beans.
#### Spring gère automatiquement les dépendances grâce aux annotations comme @Component, @Autowired et @Qualifier.
##  Captures d Exécution :
### Presentation2 :

![WhatsApp Image 2026-03-09 at 22 54 13](https://github.com/user-attachments/assets/8ded846c-32ce-438b-a0a6-fd4b4a0d1452)

### PresentationXML :

![WhatsApp Image 2026-03-09 at 22 54 48](https://github.com/user-attachments/assets/1ff900fc-69d2-4c0e-9f6f-9e8779fc2a75)

### MetierImplTest :

![WhatsApp Image 2026-03-09 at 23 01 14](https://github.com/user-attachments/assets/efb54122-4382-4c1d-bbd8-c4273eab635a)

## Conclusion :
#### Ce TP permet de comprendre les bases du framework Spring, notamment les concepts fondamentaux d’Inversion de Contrôle (IoC) et d’Injection de Dépendances (DI).
#### L’utilisation de Spring facilite la gestion des objets et rend les applications plus modulaires, flexibles et maintenables.
