# Connect with Open Weather Map

Connecting with the Open Weather Map is optional but recommended as the Altair can stream weather and pollution information to Azure IoT Central. The Weather information is then used to learn about Azure Stream Analytics, Azure Storage, and the [Azure Anomaly Detector API](https://azure.microsoft.com/services/cognitive-services/anomaly-detector/#overview).

## Create an Open Weather Map API Key

1. From your web browser navigate to [https://openweathermap.org/api](https://openweathermap.org/api)
1. Sign into Open Weather Map
1. Select **API** from the Open Weather Map main menu.
1. Subscribe to the Current Weather Data. Select the **Free** option, and select **Get API key**.
1. Repeat and subscribe to the Air Pollution API. Select the **Free** option, and select **Get API key**.
1. Select **API Keys** from the Open Weather Map site.
1. Copy the Open Weather Map API key somewhere safe as you will need this data when you start the Climate monitor.

## Understand how Open Weather Map calculate air quality

Open Weather Map air quality calculation is based on the Common Air Quality Index (CAQI). The Common Air Quality Index (CAQI) is an air quality index used in Europe since 2006.

![The image shows how Open Weather Map calculate air quality index](./media/open_weather_map_air_quality_index.png)

### Learn more about air quality indexes

For more information, refer to [calculation of Air Quality index](https://en.wikipedia.org/wiki/Air_quality_index#CAQI).
