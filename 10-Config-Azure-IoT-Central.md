In this exercise, you'll follow detailed steps to customize your Azure IoT Central application.

## Open the Azure IoT Central device explorer

1. Go to [Azure IoT Central](https://azure.microsoft.com/services/iot-central?azure-portal=true).

1. On the left pane, select **Devices** select your device.

    It might take a minute or two for your device to be displayed in the devices section of Azure IoT Central.

## Customize the Altair emulator template

### Customize properties

1. On the left pane, select **Device**, select **Manage template**, then select **Edit template**.

1. Select **Customize**, and then expand the **LED brightness** property.

   Update the property by using the information from the following table:

   ![](media/iot-central-template-customize.png)

    <!-- :::image type="content" source="../media/iot-central-template-customize.png" alt-text="Screenshot of the Altair on Azure Sphere pane for customizing a device template."::: -->

    | Display&nbsp;name | Initial&nbsp;value | Min.&nbsp;value | Max.&nbsp;value | True&nbsp;name | False&nbsp;name |
    | --- |--- | --- |--- | --- |--- |
    | LED brightness | 2 | 0 | 15 | n/a | n/a |

1. Select **Save**.

### Add the Properties view

1. On the left pane, select **Views**, and then select the **Editing device and cloud data** tile.

    ![](media/iot-central-view-properties-create.png)

    <!-- :::image type="content" source="../media/iot-central-view-properties-create.png" alt-text="Screenshot that shows the tile for editing device and cloud data."::: -->

1. Name the form **Properties**.

1. Expand **Properties**.

    ![](media/iot-central-template-properties-select-properties.png)

    <!-- :::image type="content" source="../media/iot-central-template-properties-select-properties.png" alt-text="Screenshot that shows the controls for expanding and viewing the Properties list."::: -->

1. Select the following the properties:
    - Software version
    - Start time
1. Select **Add section**.
1. Select the following the properties:
    - Humidity
    - Pressure
    - Temperature
    - Weather
1. Select **Add section**.
1. Select the following the properties:
    - CountryCode
    - Location
1. Select **Add section**.
1. Select the following the properties:
    - LED brightness
1. Select **Add section**.
1. Select **Save**.
1. Select **Back**.

### Add an environment data visualization view

1. On the left pane, select **Views**, and then select the **Visualizing the device** tile.

    ![](media/iot-central-visualize-create.png)

    <!-- :::image type="content" source="../media/iot-central-visualize-create.png" alt-text="Screenshot that shows the tile for visualizing the device."::: -->

1. Name the view **Environment**.
1. In the **Start with a visual** list, select **Line chart**, and then select **Add tile**.
1. Select the **Edit** icon on the tile.
1. Name the chart **Weather**.
1. Select **Capability**.
1. In the capability list, select **temperature**.
1. Select **Capability**.
1. In the capability list, select **pressure**.
1. Select **Capability**.
1. In the capability list, select **humidity**.

    ![](media/iot-central-visualize-tile-capabilities.png)

    <!-- :::image type="content" source="../media/iot-central-visualize-tile-capabilities.png" alt-text="Screenshot that the Telemetry section for selecting capabilities."::: -->

1. Select **Update**.
1. Select **Save**.
1. Select **Back**.

### Publish the template

To publish the template to the Azure IoT Central application, select the **Publish** button.

![](media/iot-central-template-publish.png)

<!-- :::image type="content" source="../media/iot-central-template-publish.png" alt-text="Screenshot of the pane for customizing an interface, with the Publish button."::: -->

## View your Altair device

1. On the left pane, select **Devices**, select the **Altair Emulator** template, and then select your device.

1. To explore the device views, select the various tabs.

    ![](media/iot-central-device-tabs.png)

    <!-- :::image type="content" source="../media/iot-central-device-tabs.png" alt-text="Screenshot that highlights the available tabs for customizing your device properties."::: -->

## Update the device properties

1. Select the **Properties** tab.
1. If you ae running the emulator on a Raspberry Pi with the Pi Sense HAT then update the following value:

    * LED brightness: **2**
