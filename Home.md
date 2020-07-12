## Welcome to the org.javacream.training.spring.security wiki!

### Setup

* see [Keycloak Docker Documentation](https://www.keycloak.org/getting-started/getting-started-docker)
* docker run -p 8080:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin quay.io/keycloak/keycloak:10.0.2
* create realm, user, client
* Create a token using  `curl -verbose -X POST -d "grant_type=password" -d "client_id=javacream_client" -d "client_secret=5fa83523-72ac-42a0-950d-8d61a27a978c" -d "username=rainersawitzki" -d "password=javacream" -H 'Content-Type: application/x-www-form-urlencoded' http://localhost:8080/auth/realms/Javacream/protocol/openid-connect/token`
