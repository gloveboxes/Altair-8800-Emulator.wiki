# Create an Azure Streaming Analytics Service

From the Azure management portal

1. Select **create a resource**.
1. Search **Stream Analytics job**.
1. Select **Stream Analytics job**.
1. Select **Create**.
1. Name the job **Weather**.
1. Select the same resource group you created for the Event hub.
1. Set the location to be the same as the Event hub you created.
1. Select Create.
1. Select **Go to resource**.

## Create an input stream

1. Select **Inputs** from the Stream analytics job sidebar menu.
1. Select **+Add stream input**.
1. Select **Event hub**.
1. Name the input **weather-eh**.
1. Select existing hub named **weather**.
1. Select **Save**.

## Create an output stream

1. Select **Outputs** from the Stream analytics job sidebar menu.
1. Select **+ Add**.
1. Select **SQL database**.
1. Name the output **weather-sql**.
1. Select the **Weather** database you just created.
1. Name the Table **Telemetry**.
1. Select **Save**


## Define the query

```sql
-- https://docs.microsoft.com/en-us/azure/stream-analytics/stream-analytics-parsing-json

WITH Telemetry AS (
    SELECT
        deviceId as DeviceId,
        enrichments.deviceName as DeviceName,
        telemetry.latitude as Latitude,
        telemetry.longitude as Longitude,
        AVG(telemetry.temperature) AS Temperature,
        AVG(telemetry.humidity) AS Humidity,
        AVG(telemetry.pressure) AS Pressure,
        MAX(enqueuedTime) AS TimeStamp,
        Count(*) as Count
    FROM [weather-eh] TIMESTAMP BY enqueuedTime
    GROUP BY
        deviceId,
        enrichments.deviceName,
        telemetry.latitude,
        telemetry.longitude,
        TumblingWindow(minute, 5)
)

SELECT * INTO [weather-storage] FROM Telemetry
SELECT * INTO [weather-cosmosdb] FROM Telemetry
```