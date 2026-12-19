# TP 26 : Microservice Observable & Résilient (Resilience4j)

Dépôt : `https://github.com/lahsainiyassine/tp26-micro`


## Captures d'écran d'exécution

### 1. Emprunt nominal (`POST /api/books/1/borrow`) avec `pricing-service` actif
![Emprunt nominal (`POST /api/books/1/borrow`) avec `pricing-service` actif](screenshots/01-borrow-pricing-up.png)

### 2. Mode dégradé : Fallback Resilience4j (`price: 0.0`) quand `pricing-service` est arrêté
![Mode dégradé : Fallback Resilience4j (`price: 0.0`) quand `pricing-service` est arrêté](screenshots/02-resilience4j-fallback.png)

### 3. Healthcheck & métriques `resilience4j.circuitbreaker.calls` (`/actuator`)
![Healthcheck & métriques `resilience4j.circuitbreaker.calls` (`/actuator`)](screenshots/03-actuator-resilience4j-metrics.png)

### 4. 04-tests-maven.png
![04-tests-maven.png](screenshots/04-tests-maven.png)
