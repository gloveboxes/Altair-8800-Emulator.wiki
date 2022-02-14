# Start for Docker users

## Update the Altair environment file

If you followed the [Software set up](./02-Software-set-up#Altair-and-Docker-users) docs you should have already built the Altair docker image.

### Create the Altair docker environment file

1. Go to the *Altair8800* folder that you cloned to your computer.
1. Using Visual Studio Code or a text edit of your choice, open the docker *altair.env* environment file.
1. Update the values with your data.

    ```text
    ID_SCOPE=REPLACE_WITH_YOUR_IOT_CENTRAL_SCOPE_ID
    DEVICE_ID=REPLACE_WITH_YOUR_DEVICE_ID
    DERIVED_KEY=REPLACE_WITH_YOUR_DERIVED_DEVICE_KEY
    OPEN_WEATHER_MAP_API_KEY=REPLACE_WITH_YOUR_OPEN_WEATHER_MAP_API_KEY
    ```

1. Save file.
1. Start the Altair docker image in interactive mode to test everything starts correctly.

    ```bash
    docker run -it -p 8081:8081 -p 8080:8080 --env-file altair.env --name altair8800 --rm altair8800:latest
    ```

    For example.

    ```bash
    docker run -it -p 8081:8081 -p 8080:8080 --env-file altair.env --name altair8800 --rm altair8800:latest
    ```

1. Check the Docker interactive terminal output for any error messages.

1. From a Terminal window, stop the docker image.

    ```bash
    docker stop altair8800
    ```

1. Start the Altair docker image as a background/daemon container.

    ```bash
    docker run -d -p 8081:8081 -p 8080:8080 --env-file --env-file altair.env --name altair8800  altair8800:latest
    ```
