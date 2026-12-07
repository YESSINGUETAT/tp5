# TP5 Spring Cloud — Réponses aux questions

## Partie A

**Question A.4.1**  
Parce que les réglages d'inscription et de découverte Eureka (`eureka.instance.*`, etc.) se trouvent eux-mêmes dans le dépôt de configuration. Au démarrage, le client interroge `config-service` pendant la préparation de l'environnement, **avant** la création des beans et **avant** toute connexion à Eureka : il doit donc connaître l'adresse du serveur de configuration directement via `spring.config.import`.

**Question A.4.2**  
- **Si les autres programmes tournent déjà :** oui, les calculs continuent de fonctionner car chaque microservice garde sa configuration chargée en mémoire depuis le démarrage.
- **Si l'on relance `calcul-service` pendant la panne :** avec `optional:`, il continue le démarrage puis échoue lors de la création des beans (`PlaceholderResolutionException: Could not resolve placeholder 'calcul.max-operande'`) car la propriété obligatoire n'existe pas localement.

**Question A.4.3**  
À travers la passerelle (LoadBalancer en Round-Robin), l'instance `8081` renvoie la **nouvelle** configuration tandis que l'instance `8083` renvoie toujours l'**ancienne**. Cela provoque une incohérence entre instances : une même requête client reçoit des réponses et des limites différentes selon l'instance qui la traite.

---

## Partie B

**Question B.1**  
- L'instance `8081` déclare `calcul-service:8081` et l'instance `8083` déclare `calcul-service:8083`.
- Chaque instance résout les placeholders `${...}` localement dans son environnement : `spring.application.name` vient de son `application.properties` local (`calcul-service`), et `server.port` vient du `application.properties` local (`8081`) ou de la ligne de commande `--server.port=8083`.

---

## Partie C

**Question C.1**  
Le client retiendra **`100`**. Cela correspond à la règle de priorité **2 vs 3** du tableau A.2 : le fichier spécifique au service et au profil (`calcul-service-dev.properties`, priorité 2) l'emporte sur le fichier général du service (`calcul-service.properties`, priorité 3).

**Question C.2**  
- **Avantage :** un service sans fichier dédié `{nom}.properties` reçoit quand même automatiquement les propriétés communes de `application.properties`.
- **Inconvénient :** une faute de frappe dans `spring.application.name` passe inaperçue côté serveur (`200 OK` sans propriété métier) et ne provoque une erreur que plus tard au démarrage du microservice.

---

## Partie D

**Question D.1**  
- Pour `server.port` : valeur `"8081"`, source `Config resource 'class path resource [application.properties]' via location 'optional:classpath:/'`.
- Pour `spring.application.name` : valeur `"calcul-service"`, source `Config resource 'class path resource [application.properties]' via location 'optional:classpath:/'`.

**Question D.2**  
- **Avec `optional:` :** le chargement distant émet un `WARN` (`Could not locate PropertySource ... Connection refused: getsockopt`), poursuit le démarrage, puis échoue lors de l'injection dans les beans (`BeanCreationException` / `PlaceholderResolutionException: Could not resolve placeholder 'calcul.max-operande'`).
- **Sans `optional:` :** le démarrage s'arrête immédiatement dès `prepareEnvironment` avec un message beaucoup plus clair (*fail-fast*) : `ConfigClientFailFastException: Could not locate PropertySource and the resource is not optional, failing` (`ResourceAccessException: Connection refused`).
- **Conclusion :** un microservice qui exige des propriétés sans valeur de repli locale dépend fortement du Config Server au démarrage ; retirer `optional:` rend la panne immédiatement diagnosticable.

**Question D.3**  
1. **Côté passerelle :** bloquer ou désactiver la route vers `config-service` (exclure `CONFIG-SERVICE` de la découverte des routes ou interdire `/config-service/**`).
2. **Côté Config Server :** chiffrer les valeurs sensibles dans Git avec `{cipher}` et protéger l'accès HTTP au serveur de configuration (authentification / Spring Security).

---

## Partie E

**Question E.1**  
Parce que `config-service` ne garde pas les propriétés en mémoire : il relit le dépôt Git à chaque requête HTTP `GET /{service}/{profil}`. Seuls les microservices clients conservent leurs propriétés en mémoire et doivent être rafraîchis.

**Question E.2**  

| Mécanisme | Relu après `/actuator/refresh` ? |
|---|---|
| `@Value` dans un bean `@RefreshScope` | **Oui** (bean recréé au prochain appel) |
| `@Value` dans un bean ordinaire | **Non** (garde la valeur de démarrage) |
| Attribut d'un bean `@ConfigurationProperties` | **Oui** (setters rappelés automatiquement) |

**Règle de conception :** pour une configuration modifiable à chaud, utiliser des classes `@ConfigurationProperties` (avec setters) ou annoter `@RefreshScope` tous les beans qui utilisent `@Value`.

**Question E.3**  
Sur un dépôt local `file:///...`, JGit lit le répertoire de travail : la nouvelle valeur de `calcul.message` apparaît donc déjà dans `GET /calcul-service/default` et après `/actuator/refresh` (`["calcul.message"]`), **mais `version` ne change pas** tant que le commit n'est pas fait. Après `git commit`, `version` change et `/actuator/refresh` renvoie `["config.client.version"]`.  
Avec un dépôt distant (`https://...`), le serveur ne clone/pull que les **commits poussés** : une modification non commitée ne serait pas vue. Le commit est donc indispensable pour le suivi d'historique, `version` et le `git revert`.

---

## Partie F

**Question F.1**  
Elles proviennent de **`application.properties`** du dépôt Git (commun à tous les services et profils). Il ne fallait pas les recopier dans `calcul-service-prod.properties`, car le serveur fusionne les sources (`-prod` → `{service}` → `application.properties`) et seules les valeurs à ajouter ou surcharger en `prod` doivent être dans le fichier `-prod`.

**Question F.2**  
Créer dans `calculatrice-config-repo` le fichier **`application-prod.properties`** avec la ligne :
```properties
eureka.instance.lease-renewal-interval-in-seconds=30
```
(puis `git add` et `git commit`).

---

## Questions de synthèse

**1. Tableau A.3 et étapes d'observation**

| Aspect | TP4 | TP5 | Étape |
|---|---|---|---|
| Nombre de programmes | 5 | 6 (+ `config-service`) et dépôt Git | B.1, C.1, D.6 |
| Dépendances Maven | Eureka, Feign, Gateway, springdoc, Lombok | + `spring-cloud-config-server`, `spring-cloud-starter-config`, `spring-boot-starter-actuator` | C.2, D.1, D.5 |
| Emplacement des propriétés | Dans chaque `.jar` | Dans le dépôt Git (fichier local minimal) | B.1, D.2, D.5 |
| Réglages communs | Recopiés dans 3 fichiers | Centralisés dans `application.properties` du dépôt | B.1, D.4 |
| Changer une valeur | Modifier, recompiler, redémarrer | Modifier le dépôt, `git commit`, `POST /actuator/refresh` | E.1, E.2, E.3 |
| Environnements | Aucune distinction | Profils `dev` et `prod` (`{nom}-{profil}.properties`) | F.1, F.2, F.3 |
| Historique | Aucun | `git log` et `version` / `config.client.version` | B.2, C.5, E.1, E.2 |
| Lecture en Java | `@Value("${server.port}")` | `@Value` + `@RefreshScope` et `@ConfigurationProperties` | D.3, D.5, E.3 |
| Points Actuator | Passerelle seulement | Aussi sur `calcul-service` et `historique-service` | D.4, D.5, E.2 |
| Ordre de lancement | Annuaire d'abord | Annuaire → `config-service` → métiers → passerelle | C.5, D.4, D.5, D.6 |

**2. Trajet du démarrage d'`historique-service` avec `--spring.profiles.active=dev`**
1. Lecture du `application.properties` local (`spring.application.name=historique-service`, `server.port=8082`, `spring.config.import`, `eureka.client.service-url.defaultZone`) et de l'argument `--spring.profiles.active=dev`.
2. Requêtes HTTP vers `config-service` (`http://localhost:9999`) : `GET /historique-service/default` puis `GET /historique-service/dev`.
3. `config-service` lit dans `calculatrice-config-repo` : `historique-service-dev.properties`, `historique-service.properties` et `application.properties`, puis renvoie le JSON.
4. `historique-service` place ces sources devant son fichier local ; pour `historique.max-operations`, l'environnement contient `3` (depuis `-dev`, prioritaire) devant `2` (depuis `historique-service.properties`), et lie `3` dans `HistoriqueParams`.
5. Inscription dans `eureka-service` (`http://localhost:8761/eureka`) avec les réglages Eureka reçus du dépôt, puis démarrage de Tomcat sur le port `8082`.

**3. Les trois propriétés qui restent dans le fichier local**
- `spring.application.name` : nécessaire pour demander *sa* configuration (`GET /{nom}/{profil}`).
- `spring.config.import` : donne l'adresse du serveur de configuration avant tout contact avec lui.
- `server.port` : distingue plusieurs instances d'un même service portant le même `spring.application.name`.

**4. `optional:` dans `spring.config.import`**
- **Avantage :** permet de démarrer si le serveur est temporairement indisponible et que toutes les propriétés ont des valeurs par défaut locales.
- **Inconvénient :** retarde l'échec jusqu'à la création des beans avec une erreur `PlaceholderResolutionException` moins claire qu'un échec immédiat de connexion.
- **En production :** supprimer `optional:` (mode *fail-fast*) avec un `config-service` redondé et du retry.

**5. Spring Cloud Bus**  
Il introduit un **broker de messages** (RabbitMQ ou Kafka) reliant toutes les instances. Le point Actuator **`POST /actuator/busrefresh`** remplace `/actuator/refresh` : un seul appel diffuse le rafraîchissement à toutes les instances.

**6. `@Value + @RefreshScope` vs `@ConfigurationProperties`**
- **Code :** `@Value` demande une annotation par attribut + `@RefreshScope` sur la classe ; `@ConfigurationProperties` regroupe un préfixe entier dans une classe dédiée injectée par constructeur.
- **Types :** `@ConfigurationProperties` offre le *relaxed binding* (`max-operations` → `maxOperations`), la conversion de structures complexes et des valeurs Java par défaut sans crash si une clé manque.
- **Refresh :** `@RefreshScope` détruit et recrée le bean au prochain appel ; `@ConfigurationProperties` met à jour les setters du même bean immédiatement.
- **Usage :** `@Value + @RefreshScope` convient pour 1 ou 2 propriétés isolées ; `@ConfigurationProperties` est préférable dès qu'un module possède plusieurs paramètres structurés.

**7. Chiffrement (`{cipher}`, `/encrypt`, `/decrypt`)**  
La clé (symétrique ou asymétrique) est détenue par **`config-service`**. Les valeurs chiffrées via `POST /encrypt` sont stockées préfixées par `{cipher}` dans Git et **déchiffrées par `config-service`** (ou via `/decrypt`) juste avant d'être envoyées au microservice client au démarrage ou au refresh.

**8. Passer `gateway-service` (et `eureka-service`) en client de configuration**
- **Pour `gateway-service` :** ajouter `spring-cloud-starter-config` dans `gateway-service/pom.xml`, réduire `application.yml` à `server.port`, `spring.application.name`, `spring.config.import`, `eureka.client.service-url.defaultZone` et `management.endpoints`, puis déplacer les routes, `loadbalancer.cache.ttl` et `springdoc.swagger-ui.urls` dans `gateway-service.yml` du dépôt Git. On gagne le rechargement à chaud des routes et réglages de la passerelle sans reconstruire son `.jar`.
- **Pour `eureka-service` :** ce n'est pas souhaitable dans cette architecture où `eureka-service` démarre en premier et où `config-service` s'y inscrit (`eureka-service` ne peut pas dépendre d'un service qui démarre après lui).

**9. Retour arrière avec `git revert`**  
Exécuter `git revert <hash_commit>` dans `calculatrice-config-repo` crée un nouveau commit annulant la modification fautive. Côté microservices, cela demande **1 appel `POST /actuator/refresh` par instance active** (ou **1 seul `POST /actuator/busrefresh`** avec Spring Cloud Bus).

**10. Mode `native` de Spring Cloud Config Server**  
On y perd tout l'historique des modifications (auteur, date, `git log`), l'identifiant de version (`version` / `config.client.version`), le retour arrière par `git revert`, les branches/tags (`label`) et la synchronisation avec un dépôt distant. Il suffit uniquement pour du développement local rapide ou lorsque le versioning est géré en dehors (ex. ConfigMaps Kubernetes).

**11. Commandes CLI pour construire et lancer les 6 programmes dans l'ordre**
```bash
# Construction des 5 modules à la racine calculatrice-spring-cloud
mvn clean package -DskipTests

# Lancement dans l'ordre (6 terminaux)
java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```

---

## Captures d'écran finales (Swagger UI)

1. **`calcul-service` (port 8081, profil `dev`) — `GET /calcul/config`**  
   ![calcul-service 8081 profil dev - GET /calcul/config](captures/01_calcul_8081_dev_config.png)

2. **`calcul-service` (port 8081, profil `dev`) — `GET /calcul/somme?a=150&b=1` (`400`)**  
   ![calcul-service 8081 profil dev - GET /calcul/somme 400](captures/02_calcul_8081_dev_limite_400.png)

3. **`calcul-service` (port 8083, profil `prod`) — `GET /calcul/config`**  
   ![calcul-service 8083 profil prod - GET /calcul/config](captures/03_calcul_8083_prod_config.png)

4. **`historique-service` (port 8082, profil `dev`) — `GET /operations/config`**  
   ![historique-service 8082 profil dev - GET /operations/config](captures/04_historique_8082_dev_config.png)

5. **`historique-service` (port 8082, profil `dev`) — `POST /operations` (`409`)**  
   ![historique-service 8082 profil dev - POST /operations 409](captures/05_historique_8082_dev_plein_409.png)

