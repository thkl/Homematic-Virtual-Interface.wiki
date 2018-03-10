[en]
Create a new device via the HVL web console. You have to setup the mqtt topic name from that device an a type.
After that the device will appear at your ccu.

Hint: If you want to use the Sonoff Touch Button separately, you have to setup a topic which will send by the button on a touch. Use the mqtt command cmnd/%name%/ButtonTopic %name%_Button once. %name% is the topic name of that device.


[de]
Erstelle ein neues Gerät über die HVL WebConsole. Du musst das MQTT Topic, welches das Gerät benutzt und den Typ angeben. Anschließend erscheint das Gerät im CCU Posteingang.

Hinweis zum SonoffTouch. Wenn der Button einzeln ausgewertet werden soll muss einmalig das MQTT Topic festgelegt werden welches beim Touch auf den Button versendet wird. Das geht via Publish von cmnd/%name%/ButtonTopic %name%_Button . Wobei %name% das Topic des Touchdevices ist.