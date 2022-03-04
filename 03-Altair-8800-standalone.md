# Running the Altair Emulator

The easiest way to run the Altair 8800 emulator is with Docker. You need to install Docker on your Linux, macOS, Windows or Raspberry Pi computer.

If you prefer, you can compile the Altair code from source and run it as a native application on your computer. For more information, refer to [Compiling and Running the Altair emulator]().

## Install Docker

Docker have [convenience scripts](https://docs.docker.com/engine/install/debian/) for installing Docker on Debian, Ubuntu, and Raspberry Pi OS.

```bash
 curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh
```

### Manage Docker as a non-root user

Review the [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) document.

1. Grant the current user Docker rights

    ```bash
    sudo usermod -aG docker $USER
    ```

1. Reboot the system.

## Start the Altair Emulator Docker container

The Docker Altair image will run on 64 bit Linux, macOS, Windows, and Raspberry Pi. Better still, if you have a Raspberry Pi plus a Pi Sense HAT, then the Altair 8800 front panel address and data bus LEDs can be displayed on the Pi Sense HAT 8x8 LED panel.

### Desktop Linux, macOS, Windows, and Raspberry Pi

Run the following command to start the Altair emulator.

```bash
docker run -d -p 8081:8081 -p 8080:8080 --name altair8800 --rm glovebox/altair8800:latest
```

### Raspberry Pi with Pi Sense HAT

```bash
docker run -d --privileged -p 8081:8081 -p 8080:8080 --name glovebox/altair8800 --rm altair8800-pisense:latest
```



## Stop the Altair emulator Docker container

Use the following command to stop the Altair emulator Docker container.

```bash
docker stop altair8800
```

## Start the Altair emulator Docker container

Use the following command to start the Altair emulator Docker container that you previously stopped.

```bash
docker stop altair8800
```

## Delete the Altair emulator Docker container

First stop the Altair emulator Docker container, then delete the Altair emulator container. Note, deleting the Altair emulator Docker container will also delete any data and programs you have stored on the Altair.

Use the following command to delete the Altair Docker container.

```bash
docker container rm altair8800
```

## Copying files to the Altair emulator Docker container

The Altair emulator includes the WordMaster text editor for editing documents and source code. WordMaster was advanced for its day, but by today's standards not the most user friendly.

It's easier to edit files including Assembler, C and BASIC code on your computer using programs like Visual Studio Code and then copy the file to the Altair emulator docker image using the CP/M CopyX program.

To enable CopyX support you need to map a local folder to a Docker volume. Follow these steps.

1. Create a CopyX folder on your computer
1. Stop the Altair Docker container
1. Start the Altair Docker container mapping the CopyX folder. The following command will map the CopyX folder that is a subfolder of the current directory at your command prompt.

    ```bash
    docker run -d -v $(pwd)/CopyX:/Altair8800/Altair8800/CopyX -p 8081:8081 -p 8080:8080 --name altair8800 --rm glovebox/altair8800:latest
    ```

1. Create a file in the CopyX folder and save the file. The file name **MUST** be in all **CAPITAL LETTERS**. The Altair CP/M file system uses all CAPITAL LETTERS for file names. If you don't name in the CopyX folder using capital letters the file will not be found or copied to the Altair emulator file system.

1. From the Altair web terminal command prompt run the following command.

    ```cpm
    a:copyx YOUR_FILE_NAME
    ```
