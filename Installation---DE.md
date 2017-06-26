Es gibt 2 Wege der Installation. Entweder kann HVL auf einem eigenen RaspberryPi installiert werden. Oder zusammen mit einer RaspberryMatic Software auf dem gleichen PI leben.

## Installation auf separatem PI

1. Installation Node.js auf dem PI
2. cd /home/pi
3. npm install homematic-virtual-interface
3. Anlegen des config Verzeichnis
```mkdir .hm_virtual_interface```
4. Anlegen der config.json ```touch config.json```
6. Eintrag der CCUIP in die config.json 
```
{
"ccu_ip":""
}

```
6. Kopie des Launchers nach /etc/init.d
```
    sudo cp /node_modules/homematic-virtual-interface/lib/hmvi_npm /etc/init.d
    sudo chmod +x /etc/init.d/hmvi_npm
    sudo update-rc.d hmvi_npm defaults
```

7. Start 
```
sudo /etc/init.d/hmvi_npm start
```

Zugriff und restliche Konfiguration über die WebOberfläche http://ip:8182/

8. Für die Anpassung der InterfaceDatei auf der CCU gibt es ein [AddOn](https://github.com/thkl/Homematic-Virtual-Interface/raw/master/hvl_addon.tar.gz) Nach der Installation kann die IP des HVL in der CCU über die WebOberfläche des Addon eingetragen werden ( http://ccuip/addons/hvl )


## Installation auf RaspberryMatic:

1. Dieses [CCU Addon](https://github.com/thkl/Homematic-Virtual-Interface/blob/master/raspberrymatic_installer/hvl-raspb-0.0.3.tar.gz) auf der RaspberryMatic über Zusatzsoftware installieren.

2. RaspberryMatic startet neu und installiert alle notwendigen Komponenten. Achtung ! Nach dem ersten Neustart läuft die Installation ca 5min. Die RaspberryMaticCCU ist in der Zeit nicht erreichbar.