# Démarrage de Logistique et Transport

Chaque service est un projet Spring Boot indépendant. Avec un JDK 17 ou
supérieur, ouvrir deux terminaux dans le dossier contenant le Maven Wrapper.

| Service | Port | Commande Windows |
| --- | --- | --- |
| Logistique | 8085 | `.\mvnw.cmd -f Logistique/pom.xml spring-boot:run` |
| Transport | 8086 | `.\mvnw.cmd -f Transport/pom.xml spring-boot:run` |

Sous Linux et macOS, utiliser `./mvnw` avec les mêmes arguments. Pour
construire le JAR d’un service, remplacer `spring-boot:run` par `clean verify`.
