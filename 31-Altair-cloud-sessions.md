# Altair cloud sessions

The Altair supports single user sessions. The session enabled version of the Altair holds a connection for at least 30 minutes. If after 30 minutes, if another user connects, your session will be closed and you will lose your changes. A new session resets the filesystem, memory, and the CPU.

## Creating Altair container instance

```bash
az container create \
    --resource-group YOUR_RESOURCE_GROUP \
    --name YOUR_CONTAINER_NAME \
    --image glovebox/altair8800-cloud:latest \
    --restart-policy Always \
    --dns-name-label YOUR_DNS_LABEL \
    --environment-variables 'COPYX_URL'='https://raw.githubusercontent.com/AzureSphereCloudEnabledAltair8800/RetroGames/main' 'OPEN_WEATHER_MAP_API_KEY'='YOUR_OPEN_WEATHER_MAP_API_KEY' 'ID_SCOPE'='YOUR_IOT_CENTRAL_ID_SCOPE' 'DEVICE_ID'='YOUR_DEVICE_ID' 'DERIVED_KEY'='YOUR_DEVICE_KEY' \
    --ports 8082 \
    --protocol TCP \
    --cpu 1 \
    --memory 1
```

## View container instance log

```bash
az container logs --resource-group YOUR_RESOURCE_GROUP --name YOUR_CONTAINER_NAME
```
