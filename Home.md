Welcome to the keycloack wiki!
https://nikiforovall.github.io/aspnetcore/dotnet/2022/08/24/dotnet-keycloak-auth.html
* https://www.keycloak.org/getting-started/getting-started-docker

docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:20.0.1 start-dev

https://stackoverflow.com/questions/42524153/keycloak-not-returning-access-token-if-update-password-action-selected

curl --data "grant_type=password&client_id=test-client&username=test@test.com&password=test&client_secret=Tgx4lvbyhho7oNFmiIupDRVA8ioQY7PW" localhost:8080/realms/Test/protocol/openid-connect/token