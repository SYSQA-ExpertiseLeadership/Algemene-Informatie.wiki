# Appium

## Algemeen

## Vooraf installeren
||verplicht||
|-|-|-|
|[Appium desktop](https://github.com/appium/appium-desktop)|✅||
|[Android SDK](https://developer.android.com/studio/releases/platform-tools)|✅||
|[Android Studio](https://developer.android.com/studio)|❌|Als je deze download is de Android SDK inbegrepen|

## Set-up

__1. Controller of de Android SDK folder in je `Path` staat__

Open een (power)shell window met het volgende commando

``` powershell
adb
```

Als dit een fout geeft voeg de gedownloade folder dan permanent toe aan je `Path` of met:

``` powershell
# Alleen voor deze shell window
[System.Environment]::SetEnvironmentVariable('Path',$Value,[System.EnvironmentVariableTarget]::Process);
```
__2. Zet developer modes aan op je device__

Voor dat een device door Appium gebruikt kan worden moet het eerst in de developer modus staan.

Hoe je dit doet kan per device verschillen. Normaalgesproken ga je op je device naar `About` en tap je daar op het build nummer van je device tot er een notificatie verschijnt. 

<img style="display: block;
  margin-left: auto;
  margin-right: auto;" width=150 src="./developermodus.gif">

__3. Verbind de telefoon met de PC__

Als je de telefoon nu met de computer verbint heb je naast `file transfer` en `USB Tethering` ook de mogelijkheid `PTP`. Die moet actief zijn als je verbinding wil maken

Nu zou het commando

``` powershell
adb devices -l
```

een vergelijkbare output moeten geven
``` 
List of devices attached
b20d1c82               device product:OnePlus5 model:ONEPLUS_A5000 device:OnePlus5 transport_id:3
```



## 📜 Bronnen

* [Appium Desktop](https://youtu.be/IOSUBda2-g4?t=449)

Dit filmpje gaat in op het gebruik van appium desktop.

## 🛠️ Voorbeelden

* [Appium Demo](https://github.com/SYSQA-ExpertiseLeadership/TestautomatiseringDemo-Appium)