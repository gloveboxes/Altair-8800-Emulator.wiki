# In this exercise, you'll learn how to start programming with BASIC

Bill Gates and Paul Allen wrote [Altair BASIC](https://en.wikipedia.org/wiki/Altair_BASIC?azure-portal=true). It was Microsoft's first product. Later, Microsoft released Microsoft BASIC for CP/M, see the [Microsoft BASIC-80 reference manual](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/AA-P226A-TV_BASIC-80_Reference_Manual_VT180_V5.21_1981.pdf?azure-portal=true).

In the following exercise, you'll learn how to write your first Microsoft BASIC application.

## Get started with Microsoft BASIC-80

Microsoft BASIC-80 is included on drive A.

1. Switch back to the web terminal in your web browser.

1. From the CP/M command prompt, run the following command to start Microsoft BASIC.

    ```bash
    mbasic
    ```

1. Enter your first program:

    ```basic
    10 for i = 1 to 1000000
    20 print i
    30 next i
    ```

1. Run your program

    ```basic
    run
    ```

1. Stop the program by selecting **Ctrl+C**.

1. Save your program to disk:

    ```basic
    save "TEST.BAS"
    ```

    > Name all files using **CAPITAL LETTERS**.

1. Load your program from disk:

    ```basic
    load "TEST.BAS"
    ```

1. Quit BASIC:

    ```basic
    system
    ```

1. Run the following command to start your BASIC application from the CP/M command prompt.

    ```cpm
    mbasic test
    ```

You can learn more about BASIC from the following BASIC applications included with the Altair emulator:


- **COUNT.BAS** demonstrates how to use the Intel 8080 IO Port 30 to sleep or delay an application for a specific period.
- **DISKRW.BAS** is a test application that opens and repeatedly reads and writes a text file.
- **JSON.BAS** reads weather and pollution data and then publishes JSON data to Azure IoT Central.
- **LOOPY.BAS** is a test application that generates a lot of messages.
- **STARTREK.BAS** is a game.
- **TICTAK.BAS:** A simple game of naughts and crosses.
- **TIME.BAS** demonstrates how to use the time Intel 8080 IO ports including setting a sleep timer, access to the system tick counter, and local and UTC date and times.
- **WEATHER.BAS** reads weather and pollution data from Open Weather Map and adds random [jitter](https://en.wikipedia.org/wiki/Jitter) to the temperature data at random intervals. The jittered temperature is used for anomaly detection. The weather and pollution data is then streamed to Azure IoT Central at regular intervals.

## Setting text colors

Text color can be controlled using 4-bit VT220 control characters. For more information, refer to [List of ANSI color escape sequences](https://stackoverflow.com/questions/4842424/list-of-ansi-color-escape-sequences).

The standards implementing terminal colors began with limited (4-bit) options. The table below lists the RGB values of the background and foreground colors used for these by a variety of terminal emulators:

![The image shows 4-bit color chart](media/4-bit-color-chart.png)



## Use Intel 8080 input and output ports

The BASIC language has support for Intel 8080 CPU input and output ports instructions. The TIME.BAS application:

- gets the system tick count from port 41
- gets the UTC date and time from port 42
- gets the local date and time from port 43
- and sets a sleep period using output port 30, and then waits on input port 30 for the delay period to expire.

For more information about Intel 8080 IO port mappings, refer to [Intel 8080 input and output ports](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki#intel-8080-input-and-output-ports).

The following BASIC program is the listing of *TIME.BAS*:

```basic
10 WIDTH 100
20 PRINT "===================================================="
30 PRINT "TIME DEMOS"
40 SECONDS% = 1

50 WHILE 1
60 PRINT "==============================================="

70 PORT = 41 : GOSUB 160 : PRINT "System tick count: ";RSTRING$
80 PORT = 42 : GOSUB 160 : PRINT "UTC date and time: ";RSTRING$
90 PORT = 43 : GOSUB 160 : PRINT "Local date and time: ";RSTRING$

130 GOSUB 230

140 WEND
150 END

160 REM SUBROUTINE READS STRING DATA FROM PORT UNTIL NULL CHARACTER
170 RSTRING$ = ""
180 C=INP(PORT)
190 IF C = 0 THEN RETURN
200 RSTRING$ = RSTRING$ + CHR$(C)
210 GOTO 180

220 REM PAUSE FOR N NUMBER OF SECONDS
230 PRINT "" : PRINT "Pause";SECONDS%;"seconds."
240 OUT 30, SECONDS%
250 WAIT 30, 1, 1
260 RETURN
```

### Run the TIME.BAS application

1. To start Microsoft BASIC, from the CP/M command prompt, enter:

    ```cpm
    mbasic time
    ```

    Microsoft BASIC starts and runs the *TIME.BAS* application. The *TIME.BAS* application displays the system tick count, along with the local and UTC date and time.

1. Stop the program by selecting **Ctrl+C**.

### Run the WEATHER.BAS application

The WEATHER.BAS application reads weather and pollution data provided by Open Weather Map. Like the COUNT.BAS application, WEATHER.BAS uses Intel 8080 IO Ports to access the data. The weather app also adds some random jitter to the temperature on a random basis. The jitter is added to the temperature for use with the [Azure Anomaly Detection Cognitive Service](https://azure.microsoft.com/services/cognitive-services/anomaly-detector/).

![This image displays output from the BASIC WEATHER application](./media/weather_basic_app.png)

The following BASIC program is the listing of *WEATHER.BAS*:

```basic
10 WIDTH 150
100 PRINT "===================================================="
200 PRINT "OPEN WEATHER MAP IOT APP WITH JITTER"

300 SECONDS% = 20
400 PRINT "SEND WEATHER DATA TO IOT CENTRAL EVERY";SECONDS%;"SECONDS"
500 PRINT "TEMPERATURE JITTERED RANDOMLY FOR ANOMALY DETECTION"
600 REM GET RANDOM NUMBER SEED FROM PLATFORM

700 PORT = 44 : GOSUB 5900 : RANDOMIZE VAL(RSTRING$)
800 RJITKEY% = RND * 25: I = 0
900 RCOUNT% = 0

1000 WHILE 1
1100 PRINT "============================================================================================================================"
1200 PORT = 43 : GOSUB 5900 : TIME$ = RSTRING$

1210 PRINT "Reading", "Jitter", "Time"
1230 PRINT RCOUNT%, RJITKEY%, TIME$
1300 IF RCOUNT% MOD 51 = RJITKEY% THEN RJITKEY% = RND * 50 : RJITVAL% = (RND * 100) : RCOUNT% = 0 ELSE RJITVAL% = 0 : RCOUNT% = RCOUNT% + 1

1400 REM GET TIME AS STRING

1700 PRINT ""

1800 REM GET TEMPERATURE AS A STRING
1900 PORT = 45 : GOSUB 5900 : TEMPERATURE$ = STR$(VAL(RSTRING$) + RJITVAL%)
2000 IF RJITVAL% = 0 THEN TITLE$ = "Celisius" ELSE TITLE$ = "JITTER"

2200 PORT = 46 : GOSUB 5900 : PRESSURE$ = RSTRING$
2500 PORT = 47 : GOSUB 5900 : HUMIDITY$ = RSTRING$
2800 PORT = 48 : GOSUB 5900 : DESCRIPTION$ = RSTRING$
3100 PORT = 53 : GOSUB 5900 : WINDSPEED$ = RSTRING$
3400 PORT = 54 : GOSUB 5900 : WINDDIRECTION$ = RSTRING$

3530 PRINT TITLE$, "Millibar", "Humidity %", "Wind km/h", "Wind degrees", "Description"
3535 PRINT TEMPERATURE$, PRESSURE$, HUMIDITY$, WINDSPEED$, WINDDIRECTION$, DESCRIPTION$

3550 PRINT ""
3700 PORT = 60 : GOSUB 5900:  AQI$ = RSTRING$
3800 PORT = 61 : GOSUB 5900 : CO$ = RSTRING$
3810 PORT = 62 : GOSUB 5900 : NO$ = RSTRING$
3820 PORT = 63 : GOSUB 5900 : NO2$ = RSTRING$
3830 PORT = 64 : GOSUB 5900 : O3$ = RSTRING$
3840 PORT = 65 : GOSUB 5900 : SO2$ = RSTRING$
3850 PORT = 66 : GOSUB 5900 : NH3$ = RSTRING$
3860 PORT = 67 : GOSUB 5900 : PM25$ = RSTRING$
3870 PORT = 68 : GOSUB 5900 : PM10$ = RSTRING$

3880 PRINT "AQI", "CO", "NO", "NO2", "O3", "SO2", "NH3", "PM2.5", "PM1.0"
3885 PRINT AQI$, CO$, NO$, NO2$, O3$, SO2$, NH3$, PM25$, PM10$

4200 PRINT ""
4300 PORT = 57 : GOSUB 5900 : CITY$ = RSTRING$
4500 PORT = 55 : GOSUB 5900 : COUNTRY$ = RSTRING$
4800 PORT = 49 : GOSUB 5900 : LATITUDE$ = RSTRING$
5100 PORT = 50 : GOSUB 5900 : LONGITUDE$ = RSTRING$

5220 PRINT "Latitude", "Longitide", "Place"
5230 PRINT LATITUDE$, LONGITUDE$, CITY$ + ", " + COUNTRY$

5300 REM PUBLISH TO IOT CENTRAL WITH JITTER
5400 OUT 32, RJITVAL%

5600 GOSUB 6500

5700 WEND
5800 END

5900 REM SUBROUTINE READS STRING DATA FROM PORT UNTIL NULL CHARACTER
6000 RSTRING$ = ""
6100 C=INP(PORT)
6200 IF C = 0 THEN RETURN
6300 RSTRING$ = RSTRING$ + CHR$(C)
6400 GOTO 6100

6500 PRINT "" : PRINT "Pause";SECONDS%;"seconds."
6600 OUT 30, SECONDS%
6700 IF INP(30) = 1 THEN GOTO 6700
6800 RETURN
```

When you run this application, weather and pollution data are published to Azure IoT Central. You can view the data in the Azure IoT Central web portal, from the **Pollution** and **Weather** tabs for your device.

![This image shows an IoT Central chart.](media/iot-central-device-tabs.png)
