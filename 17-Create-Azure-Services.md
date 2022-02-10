# Create an Event Hub

We need to create an event hub that will receive data from Azure IoT Central.

## Create the Event hub service

From the Azure management portal

1. Select **create a resource**.
1. Search **event hubs**.
1. Select **event hubs**.
1. Select **Create**.
1. Select **Create new** Resource group.
1. Name **Altair**
1. Set **Namespace name**. Must be globally unique**.
1. Select a local **Location**.
1. Select **Standard** tier.
1. Select **Review + create**
1. Select **Create**

## Create a weather hub

1. **Go to resource** of your newly created Event hub.
1. Select **Event Hubs** from the Event Hubs sidebar menu.
1. Select **+ Event Hub**.
1. Name the hub **weather-eh**.

## Copy Event hub connection string

1. Select **Shared access policy** from the Event Hubs sidebar menu.
1. Select **RootManagedAccessKey**
1. Copy the **Connection string-primary key**.

## Enable data export

Switch to the Azure IoT Central portal:

1. Select **Data export** from the sidebar menu.
1. Select **Add an export**.
1. Name the export **Weather**.
1. From the **Destinations** section, select **create a new one**.
1. Name the destination **Weather**.
1. Paste the Event hub connection string into the **Connection string** textbox.
1. Type **weather** into the **Event hub** textbox.
1. Select **Save**.
1. Confirm the **Export status** updates to **Healthy**.
