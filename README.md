# TP5 Spring Cloud : Configuration centralisée de la « Calculatrice » avec Spring Cloud Config

**Faculté des Sciences de Sfax — Département d'informatique et des Communications**  
*Matière :* Architecture MicroServices | *Filière :* MPSRCC1  
*Enseignantes :* Corinne Amel ZAYANI, Amal ABID  
*Année Universitaire :* 2026-2027  

---

## 1. Structure du projet et historique du dépôt de configuration

Le projet `calculatrice-spring-cloud` regroupe désormais **cinq modules Maven** (exécutés en six processus avec deux instances de `calcul-service`) :

| Programme | Port | Rôle |
|---|---:|---|
| `eureka-service` | `8761` | Annuaire des services (TP4, inchangé) |
| `config-service` | `9999` | **Nouveau.** Serveur de configuration Spring Cloud Config lisant `calculatrice-config-repo` |
| `calcul-service` (instance 1) | `8081` | Client Config Server, `@Value` + `@RefreshScope`, profil `dev` en partie F |
| `calcul-service` (instance 2) | `8083` | Second exemplaire, profil `prod` en partie F |
| `historique-service` | `8082` | Client Config Server, `@ConfigurationProperties` (`HistoriqueParams`), profil `dev` en partie F |
| `gateway-service` | `8888` | Passerelle Spring Cloud Gateway (TP4, inchangée) |

L'archive du dépôt de configuration (incluant son dossier `.git`) est déposée à la racine : [`calculatrice-config-repo.zip`](calculatrice-config-repo.zip).

### Sortie de `git log --oneline` de `calculatrice-config-repo`

```text
b49dade Modification message calcul-service (question E.3)
5942e9c Limite d'historique-service abaissee a 2, nom d'equipe modifie
24b18bb Limite de calcul-service relevee a 2000
5fd5388 Configuration initiale de la calculatrice
```

---

## 2. Réponses aux questions des parties A à F

### Partie A — Questions A.4

**Question A.4.1 — Pourquoi `historique-service` ne peut-il pas obtenir l'adresse du serveur de configuration depuis l'annuaire Eureka, comme il obtient celle de `calcul-service` ?**
> Parce que les réglages d'inscription et de découverte Eureka (`eureka.instance.*`, `eureka.client.registry-fetch-interval-seconds`, etc.) sont eux-mêmes centralisés dans le dépôt de configuration. Au démarrage, Spring Cloud Config Client interroge le serveur de configuration pendant la phase de préparation de l'environnement (*EnvironmentPostProcessor* / `ConfigDataLoader`), **avant** la création des beans Spring et **avant** toute connexion à l'annuaire Eureka : il doit donc connaître l'URL du `config-service` directement via `spring.config.import`.

**Question A.4.2 — Si le serveur de configuration tombe en panne alors que les quatre autres programmes tournent, les calculs continuent-ils de fonctionner ? Et si l'on relance `calcul-service` pendant la panne ?**
> - **Si les programmes tournent déjà :** oui, les calculs continuent normalement, car chaque microservice a déjà chargé sa configuration en mémoire au démarrage et n'interroge plus `config-service` à chaque requête métier.
> - **Si l'on relance `calcul-service` pendant la panne :** avec `spring.config.import=optional:configserver:...`, le démarrage se poursuit malgré l'échec de connexion au serveur, puis échoue lors de l'initialisation des beans (`BeanCreationException` / `PlaceholderResolutionException: Could not resolve placeholder 'calcul.max-operande'`) car la propriété obligatoire `calcul.max-operande` n'a pas de valeur locale par défaut (vérifié à la question D.2).

**Question A.4.3 — Deux instances de `calcul-service` tournent. On modifie une propriété dans Git et on envoie `POST /actuator/refresh` à l'instance 8081 seulement. Que renvoie, selon l'instance, `GET /calcul/config` à travers la passerelle ? Quel problème cela pose-t-il ?**
> En passant par la passerelle (`GET :8888/calcul-service/calcul/config`), le LoadBalancer alterne en Round-Robin : les requêtes routées vers l'instance **8081** renvoient la **nouvelle** valeur, tandis que celles routées vers l'instance **8083** renvoient encore l'**ancienne** valeur. Cela crée une **incohérence d'état entre instances d'un même service** : pour un même appel client, le comportement et les limites appliquées changent d'une requête à l'autre.

---

### Partie B — Question B.1

**Question B.1 — Le fichier `application.properties` du dépôt contient `eureka.instance.instance-id=${spring.application.name}:${server.port}`. Quel identifiant chacune des deux instances de `calcul-service` (8081 et 8083) déclare-t-elle à l'annuaire, et où chacune trouve-t-elle les valeurs à substituer ?**
> - L'instance 8081 déclare `calcul-service:8081` et l'instance 8083 déclare `calcul-service:8083`.
> - Le serveur de configuration ne résout pas les placeholders `${...}` : chaque instance les résout localement dans son propre environnement Spring : `spring.application.name` provient de son `application.properties` local (`calcul-service`), et `server.port` provient soit du `application.properties` local (`8081`), soit de l'argument en ligne de commande `--server.port=8083` (priorité 1).

---

### Partie C — Questions C.1 et C.2

**Question C.1 — Dans la requête 2 (`/calcul-service/dev`), `calcul.max-operande` apparaît deux fois (`100` et `1000`). Laquelle le client retiendra-t-il, et à quelle règle du tableau de l'étape A.2 cela correspond-il ?**
> Le client retiendra **`100`**. Cela correspond à la règle de priorité **2 vs 3** du tableau A.2 : la source spécifique au service et au profil (`calcul-service-dev.properties`, priorité 2) précède et l'emporte sur la source générale du service (`calcul-service.properties`, priorité 3).

**Question C.2 — La requête 6 (`/inconnu-service/default`) ne renvoie pas d'erreur pour un service inconnu. Est-ce un avantage ou un inconvénient ?**
> - **Avantage :** un nouveau microservice qui n'a pas encore de fichier dédié `{nom}.properties` reçoit automatiquement les réglages communs de `application.properties` (Eureka, LoadBalancer, etc.) sans provoquer d'erreur.
> - **Inconvénient :** si l'on fait une faute de frappe dans `spring.application.name` (par exemple `calcl-service`), le serveur répond `200 OK` avec uniquement `application.properties` sans avertissement ; le microservice échoue ensuite plus tard sur les propriétés métier manquantes, rendant l'erreur moins immédiate à diagnostiquer.

---

### Partie D — Questions D.1, D.2 et D.3

**Question D.1 — Que répondrait `/actuator/env/{propriété}` sur `calcul-service` (8081) pour `server.port` et pour `spring.application.name` ?**
> Relevé réel obtenu sur `http://localhost:8081/actuator/env/...` :
> - Pour `server.port` : `"value": "8081"`, `"source": "Config resource 'class path resource [application.properties]' via location 'optional:classpath:/'"` (ligne `2:13` du fichier local embarqué dans le `.jar`).
> - Pour `spring.application.name` : `"value": "calcul-service"`, `"source": "Config resource 'class path resource [application.properties]' via location 'optional:classpath:/'"` (ligne `1:25` du fichier local embarqué dans le `.jar`).

**Question D.2 — Expérience : arrêt de `config-service` puis relance de `calcul-service` (8081), avec et sans `optional:`**
> - **Avec `optional:` (`spring.config.import=optional:configserver:http://localhost:9999`) :**
>   La phase de préparation de l'environnement affiche seulement des `WARN` (`Could not locate PropertySource ... Connection refused: getsockopt`) et poursuit le démarrage. L'application échoue ensuite **pendant la création des beans** (initialisation du contexte `RefreshScope` / `CalculController`) avec l'erreur :
>   ```text
>   org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'scopedTarget.calculController': Injection of autowired dependencies failed
>   Caused by: org.springframework.util.PlaceholderResolutionException: Could not resolve placeholder 'calcul.max-operande' in value "${calcul.max-operande}"
>   ```
> - **Sans `optional:` (`--spring.config.import=configserver:http://localhost:9999`) :**
>   Le démarrage s'arrête **immédiatement dès `prepareEnvironment`** (avant même l'affichage complet du contexte Spring ou de Tomcat) avec un message beaucoup plus clair et direct (*fail-fast*) :
>   ```text
>   org.springframework.cloud.config.client.ConfigClientFailFastException: Could not locate PropertySource and the resource is not optional, failing
>   Caused by: org.springframework.web.client.ResourceAccessException: I/O error on GET request for "http://localhost:9999/application/default": Connection refused: getsockopt
>   ```
> - **Conclusion :** si un microservice dépend de propriétés critiques provenant du serveur de configuration (sans valeur de repli locale), il est fortement dépendant de `config-service` au démarrage ; l'absence de `optional:` (*fail-fast*) permet de diagnostiquer immédiatement l'indisponibilité du serveur au lieu de masquer la panne jusqu'à une erreur de placeholder.

**Question D.3 — La requête 3 (`GET :8888/config-service/calcul-service/default`) montre que tout client de la passerelle peut lire la configuration de tous les microservices. Proposez deux moyens d'empêcher cela.**
> 1. **Côté passerelle (`gateway-service`) :** ne pas exposer `config-service` via la passerelle (désactiver la découverte automatique pour ce service, filtrer/exclure la route `CONFIG-SERVICE` ou bloquer `/config-service/**` dans les règles de routage/sécurité, voire ne pas inscrire `config-service` dans Eureka si la découverte automatique est active).
> 2. **Côté Spring Cloud Config Server :** chiffrer les valeurs sensibles (mots de passe, clés API) dans le dépôt Git avec le préfixe `{cipher}` (et une clé symétrique ou asymétrique côté serveur) et restreindre/authentifier l'accès HTTP aux endpoints du Config Server (Spring Security) afin que personne ne puisse lire les secrets en clair.

---

### Partie E — Questions E.1, E.2 et E.3

**Question E.1 — Le `POST /actuator/refresh` a été envoyé à `calcul-service`, pas à `config-service`. Pourquoi le serveur n'a-t-il rien à recharger ?**
> Parce que `config-service` est **sans état** vis-à-vis du dépôt Git : à chaque requête `GET /{service}/{profil}`, il lit directement l'état courant du dépôt Git. Il ne met pas les propriétés métier en cache en mémoire, contrairement aux clients qui conservent les valeurs lues au démarrage dans leur `Environment` et leurs beans.

**Question E.2 — Tableau comparatif de ce qui est relu après un `POST /actuator/refresh` et règle de conception**

| Mécanisme d'injection | Relu après `POST /actuator/refresh` ? | Comportement observé |
|---|---|---|
| `@Value` dans un bean `@RefreshScope` | **Oui** | Le bean proxifié est marqué à détruire puis recréé à l'appel suivant avec les nouvelles valeurs (`ConfigController`, `CalculController`). |
| `@Value` dans un bean ordinaire (sans `@RefreshScope`) | **Non** | Le bean n'est pas recréé ; l'attribut conserve indéfiniment sa valeur de démarrage (`equipe` dans `HistoriqueConfigController`). |
| Attribut d'un bean `@ConfigurationProperties` | **Oui** | Spring Cloud ré-injecte (*re-bind*) automatiquement les nouvelles valeurs via les setters sur le même singleton (`HistoriqueParams`), sans `@RefreshScope`. |

> **Règle de conception :** pour tout microservice dont la configuration doit évoluer à chaud, regrouper les propriétés métier dans une classe `@ConfigurationProperties` (avec setters) ou, à défaut, placer `@RefreshScope` sur chaque bean utilisant `@Value`.

**Question E.3 — Expérience : modification de `calcul.message` sans commit puis avec commit**
> - **Avant commit** (`git status` indique `M calcul-service.properties`, dernier commit `5942e9c`) :
>   Sur un dépôt local `file:///...`, JGit / Spring Cloud Config Server lit directement les fichiers du répertoire de travail : `GET http://localhost:9999/calcul-service/default` renvoie déjà `"calcul.message": "Modification non commitee (question E.3)"`, **mais `version` reste inchangé** (`5942e9cb...`). Lors de `POST /actuator/refresh` sur 8081, la réponse retourne `["calcul.message"]` (sans `config.client.version`) et `/calcul/config` affiche la nouvelle chaîne.
> - **Après `git commit`** (nouveau commit `b49dade`) :
>   `GET http://localhost:9999/calcul-service/default` renvoie le nouvel identifiant `version` (`b49dade2...`), et `POST /actuator/refresh` retourne `["config.client.version"]`.
> - **Conclusion et cas d'un dépôt distant (`https://...`) :** le commit est indispensable pour la traçabilité, l'historique (`git log`), le retour arrière (`git revert`) et la mise à jour de `version` / `config.client.version`. Avec un dépôt distant (`https://...`), le Config Server clone/pull uniquement les **commits poussés** sur le dépôt distant : une modification locale non commitée (et non poussée) ne serait donc **jamais** vue par un serveur distant.

---

### Partie F — Questions F.1 et F.2

**Question F.1 — `calcul-service-prod.properties` ne contient que deux lignes. D'où viennent, pour l'instance `prod`, `calculatrice.equipe` et les réglages `eureka.instance.*` ? Fallait-il les recopier dans le fichier `-prod` ?**
> Ils viennent de **`application.properties`** du dépôt Git (source commune à tous les services et à tous les profils). Il ne fallait surtout **pas** les recopier dans `calcul-service-prod.properties`, car Spring Cloud Config fusionne toutes les sources applicables (`-prod.properties` → `{service}.properties` → `application.properties`) : seules les propriétés spécifiques ou à surcharger pour `prod` doivent figurer dans le fichier `-prod`.

**Question F.2 — Comment rétablir en production uniquement les battements de cœur Eureka par défaut (`30 s`) sans toucher aux autres profils ?**
> Il suffit de créer dans `calculatrice-config-repo` le fichier **`application-prod.properties`** (partagé par tous les services lancés avec le profil `prod`) contenant :
> ```properties
> eureka.instance.lease-renewal-interval-in-seconds=30
> ```
> (et éventuellement `eureka.instance.lease-expiration-duration-in-seconds=90` pour garder le ratio standard Eureka 3×30s), puis d'effectuer un `git add` / `git commit`.

---

## 3. Réponses aux Questions de synthèse

### Synthèse 1 — Tableau A.3 complété avec les étapes du TP où chaque différence a été observée

| Aspect | TP4 | TP5 (Spring Cloud Config) | Étape d'observation |
|---|---|---|---|
| **Nombre de programmes** | 5 programmes | 6 programmes (+ `config-service`) et dépôt `calculatrice-config-repo` | **B.1, C.1, D.6** |
| **Dépendances Maven** | Eureka, OpenFeign, Gateway, springdoc, Lombok | + `spring-cloud-config-server` ; + `spring-cloud-starter-config` et `spring-boot-starter-actuator` | **C.2, D.1, D.5** |
| **Emplacement des propriétés** | Embarquées dans chaque `.jar` | Centralisées dans le dépôt Git ; fichier local réduit à nom, port, Eureka URL, Config URL | **B.1, D.2, D.5** |
| **Réglages communs** | Recopiés dans 3 fichiers | Écrits une seule fois dans `application.properties` du dépôt | **B.1, D.4 (req. 6)** |
| **Changer une valeur** | Modifier, recompiler, redémarrer | Modifier le dépôt, `git commit`, `POST /actuator/refresh` | **E.1, E.2, E.3** |
| **Environnements** | Aucune distinction | Profils `dev` et `prod` (`{nom}-dev.properties`, `{nom}-prod.properties`) | **F.1, F.2, F.3** |
| **Historique des modifications** | Aucun | `git log` et champ `version` / `config.client.version` | **B.2, C.5, E.1, E.2** |
| **Lecture en Java** | `@Value("${server.port}")` | `@Value` dans `@RefreshScope` (`calcul-service`) et `@ConfigurationProperties` (`historique-service`) | **D.3, D.5, E.3** |
| **Points Actuator** | Passerelle uniquement | Aussi sur `calcul-service` et `historique-service` (`health`, `env`, `refresh`) | **D.4, D.5, E.2** |
| **Ordre de lancement** | Annuaire d'abord | Annuaire (`8761`) → `config-service` (`9999`) → métiers → passerelle (`8888`) | **C.5, D.4, D.5, D.6** |

### Synthèse 2 — Trajet complet du démarrage d'`historique-service` lancé avec `--spring.profiles.active=dev`

```mermaid
sequenceDiagram
    participant H as historique-service (8082, dev)
    participant C as config-service (9999)
    participant G as calculatrice-config-repo (Git)
    participant E as eureka-service (8761)

    Note over H: 1. Lecture de src/main/resources/application.properties<br/>(nom=historique-service, port=8082, spring.config.import, eureka URL)<br/>+ argument CLI --spring.profiles.active=dev
    H->>C: 2. GET /historique-service/default puis GET /historique-service/dev
    C->>G: 3. JGit lit historique-service-dev.properties,<br/>historique-service.properties, application.properties
    G-->>C: Propriétés + commit version b49dade...
    C-->>H: 4. JSON propertySources ordonné
    Note over H: 5. Insertion des sources configserver:* devant le fichier local.<br/>historique.max-operations résolu à 3 (depuis -dev, devant 2 de -service)<br/>Bind dans HistoriqueParams (maxOperations=3)
    H->>E: 6. Inscription Eureka (instance-id=historique-service:8082)<br/>avec les réglages Eureka reçus du dépôt
    Note over H: 7. Tomcat démarré sur le port 8082
```

> **Contenu de l'environnement pour `historique.max-operations` (par ordre décroissant de priorité) :**
> 1. `configserver:.../historique-service-dev.properties` → **`"3"`** *(retenue)*
> 2. `configserver:.../historique-service.properties` → `"2"` *(masquée par `-dev`)*

### Synthèse 3 — Les trois propriétés qui ne peuvent pas être placées dans le dépôt Git
1. **`spring.application.name`** : le microservice doit connaître son nom pour construire l'URL `GET /{nom}/{profil}` demandée au Config Server.
2. **`spring.config.import`** : contient l'adresse du serveur de configuration (`http://localhost:9999`), qu'il faut connaître avant de pouvoir le contacter.
3. **`server.port`** : plusieurs instances d'un même service partagent le même `spring.application.name` mais écoutent sur des ports différents (ex. `8081` et `8083` fournis localement ou par `--server.port=8083`).

### Synthèse 4 — Avantage et inconvénient de `optional:` et choix en production
- **Avantage :** tolère une indisponibilité temporaire du Config Server si toutes les propriétés nécessaires ont des valeurs locales par défaut.
- **Inconvénient :** en cas de propriétés obligatoires sans valeur par défaut (ou de panne réseau), le microservice continue un début d'initialisation puis échoue plus tard avec un message moins explicite (`PlaceholderResolutionException` au lieu de `ConfigClientFailFastException`), comme observé à la question D.2.
- **En production :** on **retire `optional:`** (mode *fail-fast*) tout en déployant le serveur de configuration en haute disponibilité (plusieurs instances derrière un équilibreur de charge ou découverte avec retry `spring.cloud.config.fail-fast=true` + `retry`), afin qu'aucune instance ne démarre avec une configuration incomplète ou erronée.

### Synthèse 5 — Spring Cloud Bus
- **Composant supplémentaire :** un **broker de messages** distribué (RabbitMQ ou Apache Kafka) auquel tous les microservices (et éventuellement le Config Server) sont abonnés via `spring-cloud-starter-bus-amqp` ou `spring-cloud-starter-bus-kafka`.
- **Point Actuator :** **`POST /actuator/busrefresh`** (remplace l'envoi individuel de `POST /actuator/refresh` sur chaque instance). Un seul appel à `/actuator/busrefresh` sur n'importe quel nœud diffuse l'événement de rafraîchissement à toutes les instances concernées via le bus.

### Synthèse 6 — Comparaison `@Value + @RefreshScope` vs `@ConfigurationProperties`

| Critère | `@Value` + `@RefreshScope` | `@ConfigurationProperties` |
|---|---|---|
| **Écriture du code** | Une annotation `@Value` par champ + `@RefreshScope` sur chaque classe utilisatrice | Une classe POJO regroupant tout un préfixe (`@ConfigurationProperties`), injectée par constructeur |
| **Conversion / validation** | Conversion basique, échoue au démarrage si clé absente sans `:défaut` | *Relaxed binding* (`max-operations` ↔ `maxOperations`), types riches (List, Map, Duration), valeurs par défaut Java (`0`, `null`) et `@Validated` possible |
| **Comportement au refresh** | Le bean proxifié est détruit puis recréé au prochain appel | Les setters sont rappelés automatiquement sur le même singleton, sans proxy ni `@RefreshScope` |
| **Cas préférable** | 1 ou 2 propriétés isolées dans un contrôleur/service simple | Groupe cohérent de propriétés structurées d'un module/domaine (recommandé en production) |

### Synthèse 7 — Chiffrement des valeurs dans Spring Cloud Config (`{cipher}`)
- **Qui détient la clé :** le **serveur de configuration (`config-service`)** détient la clé de chiffrement/déchiffrement (symétrique via `encrypt.key` ou asymétrique via un keystore JKS `encrypt.key-store.*`).
- **Points d'API :** `POST /encrypt` (chiffre une valeur en clair pour obtenir une chaîne à préfixer par `{cipher}` dans le fichier Git) et `POST /decrypt` (déchiffre une valeur sur le serveur).
- **Quand la valeur est déchiffrée :** par défaut, **côté serveur** au moment où `config-service` sert la réponse JSON/properties au microservice client (les fichiers dans Git restent donc chiffrés en `{cipher}...`, et le client reçoit la valeur déchiffrée ; ce transport doit donc se faire en HTTPS/TLS).

### Synthèse 8 — Transformer `gateway-service` (et `eureka-service`) en client de configuration
- **Pour `gateway-service` :**
  1. Ajouter dans `gateway-service/pom.xml` : `spring-cloud-starter-config` (et `spring-boot-starter-actuator` déjà présent, en vérifiant `refresh` dans `management.endpoints.web.exposure.include`).
  2. Dans `gateway-service/src/main/resources/application.yml` : ne garder que `server.port: 8888`, `spring.application.name: gateway-service`, `spring.config.import: optional:configserver:http://localhost:9999`, `eureka.client.service-url.defaultZone` et `management.endpoints.web.exposure.include`.
  3. Dans `calculatrice-config-repo`, créer `gateway-service.yml` (ou `.properties`) contenant la configuration `spring.cloud.gateway.*` et `springdoc.swagger-ui.urls`. Les réglages Eureka communs viendraient déjà de `application.properties`.
  4. **Gain :** centraliser les routes statiques, timeouts, filtres et la configuration Swagger de la passerelle dans Git, avec rechargement à chaud possible via `/actuator/refresh` sans reconstruire le `.jar`.
- **Et `eureka-service` ?** Techniquement il pourrait devenir client de configuration **si** `config-service` est joint directement par URL fixe (`spring.config.import`) et démarre **avant** `eureka-service` (sans que `config-service` ne dépende d'Eureka pour démarrer). Toutefois, dans l'architecture du TP où `eureka-service` démarre en **premier** et où `config-service` s'enregistre dans Eureka, `eureka-service` ne peut pas dépendre d'un serveur qui démarre après lui : il reste donc autonome avec sa configuration locale.

### Synthèse 9 — Revenir à une configuration précédente avec `git revert`
Dans `calculatrice-config-repo`, on identifie le commit fautif dans `git log --oneline`, puis on exécute :
```bash
git revert <id_commit>
```
Cette commande crée un **nouveau commit** qui annule proprement les modifications du commit fautif tout en conservant l'historique complet. Côté microservices, cela ne demande qu'**une seule opération par instance en marche** : envoyer `POST /actuator/refresh` à chaque instance concernée (ou `POST /actuator/busrefresh` une seule fois si Spring Cloud Bus est utilisé). Le champ `config.client.version` passe à l'identifiant du commit de revert.

### Synthèse 10 — Mode `native` de Spring Cloud Config Server
- **Ce qu'on y perd par rapport à Git :** plus d'historique des modifications (qui, quand, quoi), plus de `git log` / `git diff`, plus de retour arrière en une commande (`git revert`), plus d'identifiant de commit (`version`) dans les réponses, et pas de support des branches/tags comme *labels* ni de synchronisation avec un dépôt distant GitHub/GitLab.
- **Quand ce mode est-il suffisant :** pour du développement local rapide, des tests isolés ou un déploiement où le versioning de configuration est géré autrement (ex. ConfigMaps Kubernetes montées en volume).

### Synthèse 11 — Commandes pour construire et lancer les 6 programmes sans IntelliJ
1. **Construction des 5 modules en une seule commande à la racine `calculatrice-spring-cloud` :**
   ```bash
   mvn clean package -DskipTests
   ```
2. **Lancement dans l'ordre exact (dans 6 terminaux distincts) :**
   ```bash
   # 1. Annuaire Eureka (port 8761)
   java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar

   # 2. Serveur de configuration (port 9999)
   java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar

   # 3. calcul-service instance 1 en profil dev (port 8081)
   java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev

   # 4. calcul-service instance 2 en profil prod (port 8083)
   java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod

   # 5. historique-service en profil dev (port 8082)
   java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev

   # 6. Passerelle Gateway (port 8888)
   java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
   ```

---

## 4. Résultats réels des tests et vérifications (Étapes C à F)

### Étape C.5 — API REST du serveur de configuration (`http://localhost:9999`)

| N° | Requête | Statut | Réponse obtenue (résumé / corps réel) |
|:--:|---|:--:|---|
| 1 | `GET /calcul-service/default` | `200` | `"name":"calcul-service","profiles":["default"],"version":"5fd53881...","propertySources":[calcul-service.properties (1000), application.properties]` |
| 2 | `GET /calcul-service/dev` | `200` | `"profiles":["dev"],"propertySources":[calcul-service-dev.properties (100), calcul-service.properties (1000), application.properties]` |
| 3 | `GET /calcul-service/prod` | `200` | `"profiles":["prod"],"propertySources":[calcul-service-prod.properties (1000000), calcul-service.properties (1000), application.properties]` |
| 4 | `GET /historique-service/dev` | `200` | `"profiles":["dev"],"propertySources":[historique-service-dev.properties (3), historique-service.properties (50), application.properties]` |
| 5 | `GET /application/default` | `200` | `"name":"application","propertySources":[application.properties]` |
| 6 | `GET /inconnu-service/default` | `200` | `"name":"inconnu-service","propertySources":[application.properties]` (aucune erreur 404) |
| 7 | `GET /calcul-service-dev.properties` | `200` | Texte brut `.properties` fusionné : `calcul.max-operande: 100`, `calcul.message: Profil dev : operandes limites a 100`, + propriétés communes |
| 8 | `GET /calcul-service/default/main` | `200` | Identique à la requête 1 avec `"label":"main"` et `"version":"5fd53881..."` |

### Étape D.4 — `calcul-service` (ports 8081 et 8083)

| N° | Requête | Statut | Réponse obtenue |
|:--:|---|:--:|---|
| 1 | `GET http://localhost:8081/calcul/config` | `200` | `{"service":"calcul-service","port":8081,"profil":"default","maxOperande":1000,"message":"Configuration par defaut (profil default)","equipe":"Equipe Calculatrice - FSS"}` |
| 2 | `GET http://localhost:8081/calcul/somme?a=2&b=3` | `200` | `5` |
| 3 | `GET http://localhost:8081/calcul/somme?a=5000&b=1` | `400` | `Erreur : operande hors limite (max 1000)` |
| 4 | `GET http://localhost:8081/calcul/produit?a=1000&b=1000` | `200` | `1000000` |
| 5 | `GET http://localhost:8081/actuator/env/calcul.max-operande` | `200` | `"property":{"source":"configserver:file:///.../calcul-service.properties","value":"1000"}` |
| 6 | `GET http://localhost:8081/actuator/env/eureka.instance.prefer-ip-address` | `200` | `"property":{"source":"configserver:file:///.../application.properties","value":"true"}` |
| 7 | `GET http://localhost:8083/calcul/config` | `200` | `{"service":"calcul-service","port":8083,"profil":"default","maxOperande":1000,"message":"Configuration par defaut (profil default)","equipe":"Equipe Calculatrice - FSS"}` |

### Étape D.5 — `historique-service` (port 8082)

| N° | Requête | Corps envoyé | Statut | Réponse obtenue |
|:--:|---|---|:--:|---|
| 1 | `GET /operations/config` | *(aucun)* | `200` | `{"service":"historique-service","port":8082,"profil":"default","maxOperations":50,"message":"Configuration par defaut (profil default)","equipe":"Equipe Calculatrice - FSS"}` |
| 2 | `POST /operations` | `{"operateur":"somme","a":8,"b":2}` | `201` | `{"id":1,"operateur":"somme","a":8,"b":2,"resultat":10.0}` |
| 3 | `POST /operations` | `{"operateur":"produit","a":5000,"b":2}` | `400` | `{"erreur":"Erreur : operande hors limite (max 1000)"}` |
| 4 | `POST /operations` | `{"operateur":"division","a":7,"b":0}` | `400` | `{"erreur":"Erreur : division par 0 impossible"}` |
| 5 | `GET /operations` | *(aucun)* | `200` | `[{"id":1,"operateur":"somme","a":8,"b":2,"resultat":10.0}]` |

### Étape D.6 — Vérification à travers la passerelle (`http://localhost:8888`) et tableau de bord Eureka

**Services enregistrés dans Eureka (`GET http://localhost:8761/eureka/apps`) :**
- `CALCUL-SERVICE` : 2 instances `UP` (`calcul-service:8081`, `calcul-service:8083`)
- `CONFIG-SERVICE` : 1 instance `UP` (`config-service:9999`)
- `GATEWAY-SERVICE` : 1 instance `UP` (`gateway-service:8888`)
- `HISTORIQUE-SERVICE` : 1 instance `UP` (`historique-service:8082`)

| N° | Requête (`http://localhost:8888`) | Statut | Réponse obtenue |
|:--:|---|:--:|---|
| 1 | `GET /calcul-service/calcul/config` (×4) | `200` | `port` alterne : `8083`, `8081`, `8083`, `8081` ; `maxOperande` vaut `1000` dans les deux cas |
| 2 | `GET /historique-service/operations/config` | `200` | `{"service":"historique-service","port":8082,"profil":"default","maxOperations":50,"message":"Configuration par defaut (profil default)","equipe":"Equipe Calculatrice - FSS"}` |
| 3 | `GET /config-service/calcul-service/default` | `200` | Réponse JSON identique à `GET http://localhost:9999/calcul-service/default` (`version`: `5fd53881...`) |
| 4 | `GET /actuator/gateway/routes` | `200` | 4 routes dynamiques : `ReactiveCompositeDiscoveryClient_CALCUL-SERVICE`, `_GATEWAY-SERVICE`, `_HISTORIQUE-SERVICE`, `_CONFIG-SERVICE` |

### Étapes E.1 et E.2 — Rechargement à chaud de `calcul-service` (`max-operande=2000`)

**Avant `POST /actuator/refresh` (Étape E.1, commit `24b18bb`) :**

| N° | Requête | Statut | Réponse obtenue |
|:--:|---|:--:|---|
| 1 | `GET http://localhost:9999/calcul-service/default` | `200` | `"calcul.max-operande":"2000"`, `"version":"24b18bb31a784f1c153cec0ee4e2fc7f61d6b492"` |
| 2 | `GET http://localhost:8081/calcul/config` | `200` | `{"service":"calcul-service","port":8081,"profil":"default","maxOperande":1000,"message":"Configuration par defaut (profil default)","equipe":"Equipe Calculatrice - FSS"}` |
| 3 | `GET http://localhost:8081/calcul/somme?a=1500&b=1` | `400` | `Erreur : operande hors limite (max 1000)` |

**Rechargement (Étape E.2) :**
- `POST http://localhost:8081/actuator/refresh` → `200` :
  ```json
  ["config.client.version", "calcul.message", "calcul.max-operande"]
  ```
- `GET http://localhost:8081/calcul/config` (après refresh) → `200` :
  ```json
  {"service":"calcul-service","port":8081,"profil":"default","maxOperande":2000,"message":"Limite relevee a 2000 (modification E.1)","equipe":"Equipe Calculatrice - FSS"}
  ```
- `GET http://localhost:8081/calcul/somme?a=1500&b=1` (après refresh) → `200` : `1501`
- `GET http://localhost:8083/calcul/somme?a=1500&b=1` (avant refresh sur 8083) → `400` : `Erreur : operande hors limite (max 1000)`
- `POST http://localhost:8083/actuator/refresh` → `200` : `["config.client.version", "calcul.message", "calcul.max-operande"]`
- `GET http://localhost:8083/calcul/somme?a=1500&b=1` (après refresh sur 8083) → `200` : `1501`

### Étape E.3 — `@ConfigurationProperties` contre `@Value` (`historique-service`, commit `5942e9c`)

- `POST http://localhost:8082/actuator/refresh` → `200` : `["config.client.version", "historique.max-operations", "historique.message", "calculatrice.equipe"]`

| N° | Requête (`http://localhost:8082`) | Corps envoyé | Statut | Réponse obtenue |
|:--:|---|---|:--:|---|
| 1 | `GET /operations/config` | *(aucun)* | `200` | `{"service":"historique-service","port":8082,"profil":"default","maxOperations":2,"message":"Limite abaissee a 2 (modification E.3)","equipe":"Equipe Calculatrice - FSS"}` *(note : `equipe` non mise à jour car pas de `@RefreshScope`)* |
| 2 | `POST /operations` | `{"operateur":"somme","a":1,"b":1}` | `201` | `{"id":2,"operateur":"somme","a":1,"b":1,"resultat":2.0}` |
| 3 | `POST /operations` | `{"operateur":"somme","a":2,"b":2}` | `409` | `{"erreur":"Historique plein : 2 operations au maximum"}` |
| 4 | `DELETE /operations/1` | *(aucun)* | `204` | *(corps vide)* |
| 5 | `POST /operations` | `{"operateur":"somme","a":2,"b":2}` | `201` | `{"id":3,"operateur":"somme","a":2,"b":2,"resultat":4.0}` |

*(Vérification sur `calcul-service` 8081 et 8083 après `POST /actuator/refresh` : `GET /calcul/config` affiche bien `"equipe":"Equipe Calculatrice - FSS (modification E.3)"`, car `ConfigController` porte `@RefreshScope`.)*

### Étape F.1 — `calcul-service` (8081) en profil `dev`

| N° | Requête (`http://localhost:8081`) | Statut | Réponse obtenue |
|:--:|---|:--:|---|
| 1 | `GET /calcul/config` | `200` | `{"service":"calcul-service","port":8081,"profil":"dev","maxOperande":100,"message":"Profil dev : operandes limites a 100","equipe":"Equipe Calculatrice - FSS (modification E.3)"}` |
| 2 | `GET /calcul/somme?a=150&b=1` | `400` | `Erreur : operande hors limite (max 100)` |
| 3 | `GET /calcul/somme?a=99&b=1` | `200` | `100` |
| 4 | `GET /actuator/env/calcul.max-operande` | `200` | `"property":{"source":"configserver:file:///.../calcul-service-dev.properties","value":"100"}` (`calcul-service.properties` contient `2000`, mais `-dev` l'emporte) |

### Étape F.2 — `calcul-service` (8083) en profil `prod` et observation via la passerelle (`http://localhost:8888`)

*(Vérification directe `GET http://localhost:8083/calcul/config` → `{"service":"calcul-service","port":8083,"profil":"prod","maxOperande":1000000,"message":"Profil prod : operandes limites a 1 000 000","equipe":"Equipe Calculatrice - FSS (modification E.3)"}`)*

| N° | Requête (`http://localhost:8888/calcul-service`, 6 appels) | Réponses obtenues (en alternance) |
|:--:|---|---|
| 1 | `GET /calcul/config` | **Appels 1, 3, 5 :** `200` `{"port":8083,"profil":"prod","maxOperande":1000000,...}`<br>**Appels 2, 4, 6 :** `200` `{"port":8081,"profil":"dev","maxOperande":100,...}` |
| 2 | `GET /calcul/somme?a=500&b=1` | **Appels 1, 3, 5 :** `200` `501`<br>**Appels 2, 4, 6 :** `400` `Erreur : operande hors limite (max 100)` |

### Étape F.3 — `historique-service` (8082) en profil `dev`

| N° | Requête | Corps envoyé | Statut | Réponse obtenue |
|:--:|---|---|:--:|---|
| 1 | `GET http://localhost:8082/operations/config` | *(aucun)* | `200` | `{"service":"historique-service","port":8082,"profil":"dev","maxOperations":3,"message":"Profil dev : 3 operations au maximum","equipe":"Equipe Calculatrice - FSS (modification E.3)"}` |
| 2–4 | `POST http://localhost:8082/operations` (×3) | `{"operateur":"somme","a":1,"b":1}` | `201` | Opérations `id:1`, `id:2`, `id:3` créées (`resultat: 2.0`) |
| 5 | `POST http://localhost:8082/operations` | `{"operateur":"somme","a":1,"b":1}` | `409` | `{"erreur":"Historique plein : 3 operations au maximum"}` |
| 6 | `GET http://localhost:9999/historique-service/dev` | *(aucun)* | `200` | `historique-service-dev.properties` (`3`) puis `historique-service.properties` (`2`) puis `application.properties` |

---

## 5. Extraits des 6 consoles finales (état de la partie F)

```text
# 1. eureka-service (port 8761)
Tomcat started on port 8761 (http) with context path '/'
Started EurekaServiceApplication in 3.538 seconds (process running for 4.007)

# 2. config-service (port 9999)
DiscoveryClient_CONFIG-SERVICE/config-service:9999: registering service...
Tomcat started on port 9999 (http) with context path '/'
Started ConfigServiceApplication in 3.167 seconds (process running for 3.578)

# 3. calcul-service instance 1 (port 8081, profil dev)
The following 1 profile is active: "dev"
Fetching config from server at : http://localhost:9999
Located environment: name=calcul-service, profiles=[dev], label=null, version=b49dade2cdefc2ab5743c96bf348bcd98186f41f, state=
Tomcat started on port 8081 (http) with context path '/'
Started CalculServiceApplication in 3.531 seconds (process running for 3.92)

# 4. calcul-service instance 2 (port 8083, profil prod)
The following 1 profile is active: "prod"
Fetching config from server at : http://localhost:9999
Located environment: name=calcul-service, profiles=[prod], label=null, version=b49dade2cdefc2ab5743c96bf348bcd98186f41f, state=
Tomcat started on port 8083 (http) with context path '/'
Started CalculServiceApplication in 3.6 seconds (process running for 4.015)

# 5. historique-service (port 8082, profil dev)
The following 1 profile is active: "dev"
Fetching config from server at : http://localhost:9999
Located environment: name=historique-service, profiles=[dev], label=null, version=b49dade2cdefc2ab5743c96bf348bcd98186f41f, state=
Tomcat started on port 8082 (http) with context path '/'
Started HistoriqueServiceApplication in 4.31 seconds (process running for 4.802)

# 6. gateway-service (port 8888)
DiscoveryClient_GATEWAY-SERVICE/gateway-service:8888: registering service...
Netty started on port 8888 (http)
Started GatewayServiceApplication in 3.46 seconds (process running for 3.873)
```
