# How to Install

## 1) Install SimHub if you don't have it already

[Download SimHub](https://www.simhubdash.com/download-2/) and install it if you don't have it already. It is needed to run the overlays.

## 2) Install benofficial2's Official Overlays

[Download benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases) from the releases page and run the installer. You will be able to choose which overlays you wish to install. Comes with an uninstaller.

If you are updating from an older version, simply run the new installer to install over. Your layouts and configuration options will persist.

> [!NOTE]
> Anti-virus programs often wrongly report the installer as malware because it is made with the open-source NSIS application. This is a false positive and can be safely ignored. You can also install without running the installer. See the [Manual Installation Guide](Manual-Installation-Guide).

## 3) Launch SimHub and enable benofficial2 plugin

When launching SimHub for the first time after installing the overlays, SimHub will ask if you want to enable the benofficial2 plugin. **Enable** it and toggle **Show in left main menu** to be able to configure the overlay options.

<p align="center">
  <img src="Images/Screenshots/benofficial2-Plugin.png" width="500" />
</p>

Also make sure you have not disabled the Dash Studio and Statistics plugins as they are needed to run the overlays. You can see which plugins are enabled by clicking **Add/remove features** in SimHub's left main menu.

<p align="center">
  <img src="Images/Screenshots/DashStudio-Plugin.png" width="500" />
</p>

<p align="center">
  <img src="Images/Screenshots/Statistics-Plugin.png" width="500" />
</p>

> [!NOTE]
> Since version 2.0 the RSC plugins are no longer needed to run the overlays. They can be disabled to reduce CPU usage if you don't need them for anything else.

# How to Use

## 1) Create an overlay layout in SimHub

Once installed, the overlays will show up in **SimHub** in the **Dash Studio** menu under the **Overlays** tab. From there, create a **New overlay layout** and add the overlays you want to use. You'll be able to adjust the screen position and size for each overlay. Then **Save layout**.

<p align="center">
  <img src="Images/Screenshots/DashStudio-New-Layout.png" width="600"/>
</p>

<p align="center">
  <img src="Images/Screenshots/Overlay-Layout.png" width="400"/>
</p>

Now you can start your overlay layout manually by clicking its **Load** button.

> [!TIP]
> You can also choose a layout to **auto start** so it is conveniently loaded everytime you run SimHub or a specific game.

> [!IMPORTANT]
> Make sure to toggle **Manual** and the green **Forced hidden** in the layout settings when loaded. The overlays are designed to become visible on their own when they should be. For example, Twitch Chat needs to be visible even when the game is closed.

<p align="center">
  <img src="Images/Screenshots/SimHub-Layout.png" width="400" />
</p>

> [!TIP]
> Some overlays have an option **Hide in replay** that you can turn off if you want that specific overlay to be visible during replays when out of the car.

## 2) Important iRacing Configuration

> [!IMPORTANT]
> These steps are needed to ensure iRacing sends the complete telemetry data for every car in the session so that the overlays can work properly.

1) Select the highest **Connection Speed** in the iRacing UI (the launcher). Go to **Settings** (bottom left corner) and navigate to **Options** > **Network**.

<p align="center">
  <img src="Images/Screenshots/Options-Network.png" width="700" />
</p>

2) Set the **Max Cars** setting to **63** in the iRacing in-game **Graphics Settings** and restart the game.

<p align="center">
  <img src="Images/Screenshots/Options-Max-Cars.png" width="700" />
</p>

## 3) Configure overlay options

From SimHub's **Left main menu**, select **benofficial2** to access the overlay configuration options. Various options can be changed there to change the look and behavior of the overlays.

<p align="center">
  <img src="Images/Screenshots/Overlay-Options.png" width="700"/>
</p>

> [!TIP]
> To see the effect for the options in real-time as you change them, launch iRacing in a Practice Session and go in-car so that the overlays become visible. Then ALT-TAB to Sim Hub and tweak options.

## 4) Optional setup in OBS

For streaming, get the web source url by selecting **Copy OBS browser address to clipboard** from the **More** menu on an overlay in the overlay list.

For a two-PC streaming setup, replace **127.0.0.1** by the **IP Address** of your **Gaming PC**.

# Help

For general help with using SimHub, don't hesitate to get help on the [official SimHub Discord server](https://discord.com/invite/nBBMuX7).

For help with the benofficial2 plugin and overlays, join [Ben's Official Discord Server](https://discord.gg/s2834nmdYx).
