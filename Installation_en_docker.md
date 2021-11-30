# (EXPERIMENTAL/UNSUPPORTED) Installation instructions for Linux w/ Docker

Because installing a specific version of python in Linux can be tricky, and
conda can pollute your environment, this method uses Docker to build a container
for ALAS.

Because Docker also runs on Mac OS and Windows, this method may also work in those
platforms, although your mileage may vary (see Detailed usage).

## Disclaimer

This method doesn't provide a one-click solution as the EasyInstaller with 1:1
feature parity, as this would require a larger codebase for a close-to-zero userbase. If you encounter any problems, file a GitHub issue and ping me @viperML



## Prerequisites

- Some basic knowledge of the terminal and docker

- Android emulator, such as:
  - Android's studio AVD **(recommended)**
    <details>
    <summary>Installation guide</summary>

    * Install Android Studio (through your distribution's package manager)
    * After the first launch and setup, select the "SDK Manager"
    ![](Installation_en_docker.assets/avd01.png)
    * Now, to download an emulator for Android 11, you have to select "Show Package Details", and then select the "System Image Atom_64", "Google APIs Atom_64" and "Google Play Atom_64" packages, as shown in the image. Only Android >= 11 supports ARM translation layer ([source](https://android-developers.googleblog.com/2020/03/run-arm-apps-on-android-emulator.html)), and Android 12 was recently released (may have bugs). Coming from the future, feel free to experiment with newer Android versions.
    ![](Installation_en_docker.assets/avd02.png)
    * After that installation is done, go back to the AVD manager
    ![](Installation_en_docker.assets/avd03.png)
    * Start creating a new  Virtual Device, first by creating a Hardware Profile with `1280x720` screen resolution and enough RAM.
    ![](Installation_en_docker.assets/avd04.png)
    * In the next section, select the system image that we downloaded earlier, under the tab `x86 Images`. Make sure to pick the one with "Google APIs'.
    ![](Installation_en_docker.assets/avd05.png)
    * In the last configuration panel, make sure to enable enough storage to install Azur Lane, select the RAM and CPU cores and the device orientation to landscape.
    ![](Installation_en_docker.assets/avd06.png)
    * Finally, before launching the emulator, we have to enable the Play Store to install the game. Edit the file under `/home/<your user>/.android/avd/<AVD name>.avd/config.ini` and change the values:
      - `PlayStore.enable=false` > `PlayStore.enable=true`
      - `image.sysdir.1=system-images/android-<your version>/google_apis/x86_64/` > `image.sysdir.1=system-images/android-<your version>/google_apis_playstore/x86/`
    ![](Installation_en_docker.assets/avd07.png)
    * Close Android Studio, start it again and launch your emulator.
    * To know the emulator name for alas, type in a terminal `adb devices`, and the name show pup up in the list.

    </details>

  - [Genymotion](https://www.genymotion.com/)

- [Docker](https://docs.docker.com/engine/install/). You also have to be able to run docker without sudo, by being part of the `docker` group (see [Docker postinstall](https://docs.docker.com/engine/install/linux-postinstall/)).

- Git

- Bash

## Installation and usage

First, clone this repository into any folder (e.g. at your home directory):

```
~ $ git clone https://github.com/LmeSzinc/AzurLaneAutoScript
~ $ cd AzurLaneAutoScript
~/AzurLaneAutoScript $
```

Along the Dockerfile, an initscript is provided to help build and launching the container. To run it:

```
~/AzurLaneAutoScript $ bash dev_tools/Docker-run.sh
```

Shortly after, you should see the IP address to access the GUI in your web browser. Continue to the [standard installation guide](./Installation_en.md#enter-alas).



## Detailed usage

The Dockerfile included in `dev_tools` pulls a base image with conda, and installs the required dependencies into the image. Then, the ALAS folder is mounted into the container and the python entrypoint is run inside.

To manually perform these operations, you can use:

```
~/AzurLaneAutoScript $ docker build -t azurlaneautoscrit -f dev_tools/Dockerfile .
~/AzurLaneAutoScript $ docker run --net=host -it --volume=.:/app/AzurLaneAutoScript:rw --name azurlaneautoscript azurlaneautoscript
```

> The `--net=host` flag is important, it allows the bundled ADB in the container can access the emulator directly. Otherwise you would have to manually set up the port forwarding. It is also important to kill any adb servers running on the host machine (`adb kill-server`)


## Uninstall

```
$ docker rm azurlaneautoscript
$ docker rmi azurlaneautoscript
```

And remove the `AzurLaneAutoScript` folder.
