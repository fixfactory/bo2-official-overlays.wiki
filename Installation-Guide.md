# How to Install

## 1) Install SimHub if you don't have it already

[Download SimHub](https://www.simhubdash.com/download-2/) and install it if you don't have it already. It is needed to run the overlays.

## 2) Install benofficial2's Official Overlays

[Download benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases) from the releases page and run the installer. You will be able to choose which overlays you wish to install. Comes with an uninstaller. If you are updating from an older version, simply run the installer to install over. Your layouts and configuration options will persist.

## 3) Launch SimHub and enable benofficial2 plugin

When launching SimHub for the first time after installing the overlays, SimHub will ask if you want to enable the benofficial2 plugin. **Enable** it and toggle **Show in left main menu** to be able to configure the overlay options.

<p align="center">
  <img width="500" alt="benofficial2-Plugin" src="https://github.com/user-attachments/assets/4524ec65-0544-4b84-b269-d5a6500a9610" />
</p>

Also make sure you have not disabled the Dash Studio and Statistics plugins as they are needed to run the overlays. You can see which plugins are enabled by clicking **Add/remove features** in SimHub's left main menu.

<p align="center">
  <img width="500" alt="DashStudio-Plugin" src="https://github.com/user-attachments/assets/51472d1b-6964-4f4e-bd27-ae3d664ca0dd" />
</p>

<p align="center">
  <img width="500" alt="Statistics-Plugin" src="https://github.com/user-attachments/assets/ecc96df0-706a-4fc8-a022-219ca87402c5" />  
</p>

*Note: since version 2.0 the RSC plugins are no longer needed to run the overlays. They can be disabled to reduce CPU usage if you don't need them for anything else.*

*Note: for the security-minded power-user, you can also install without running the installer by cloning this repo and copying all the folders from `\Overlays` and pasting them in this SimHub directory: `C:\Program Files (x86)\SimHub\DashTemplates`. Then compile the plugin in `\Plugin` with Visual Studio and copy `benofficial2.Plugin.dll` to `C:\Program Files (x86)\SimHub`.*

# How to Use

## 1) Create an overlay layout in SimHub

Once installed, the overlays will show up in **SimHub** in the **Dash Studio** menu under the **Overlays** tab. From there, create a **New overlay layout** and add the overlays you want to use. You'll be able to adjust the screen position and size for each overlay. Then **Save layout**.

<p align="center">
  <img width="400" alt="Overlay-Layout" src="https://github.com/user-attachments/assets/924d8737-e39c-4bc4-9728-3835e73bc4e9" />
</p>

Make sure to toggle **Visible** **ON** and **Hidden** **OFF**. Also toggle the **AUTO** load button so they conveniently load everytime you run SimHub. Now overlays will become visible on their own when in-car.

<p align="center"> 
  <img width="506" height="269" alt="SimHub-Layout" src="https://github.com/user-attachments/assets/423928e2-7903-47ce-a01d-7d6fec5c0821" />
</p>

## 2) Important iRacing Configuration

1) Select the highest **Connection Speed** in the iRacing UI (the launcher). Go to **Settings** (bottom left corner) and navigate to **Options** > **Network**.

2) Set the **Max Cars** setting to **63** in iRacing in-game **Graphic Settings** and restart the game.

This is to ensure that iRacing sends the complete telemetry data for every car in the session so the overlays work properly.

## 3) Configure overlay options

From SimHub's **Left main menu**, select **benofficial2** to access the overlay configuration options. Various options can be changed there to change the look and behavior of the overlays.

<p align="center">
  <img width="600" alt="Standings-Options" src="https://github.com/user-attachments/assets/d514f957-57a2-4900-b75d-270c688db34b" />
</p>

## 4) Optional setup in OBS

For streaming, get the web source url by selecting **Copy OBS browser address to clipboard** from the **More** menu on an overlay in the overlay list.

For a two-PC streaming setup, replace **127.0.0.1** by the **IP Address** of your **Gaming PC**.