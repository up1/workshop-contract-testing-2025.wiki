# Manage [pact broker](https://docs.pact.io/pact_broker) with docker

## 1. Install
```
$docker compose up -d postgres
$docker compose up -d pact_broker
$docker compose ps
```

Access to pact broker UI
* http://localhost:9292/
  * username=pact_workshop
  * password=pact_workshop

## 2. Publish pact contract to broker
```
docker compose up pact_broker_publish
```

## 3. Verify contract
```
docker compose up pact_broker_verify
```