linkLightSwitch(source, target, options , callback)

Es wird ein Link zwischen dem Source und Target Datenpunkt erstellt. In der einfachsten Ausführung ist dies ein Taster und ein Schaltaktor. Der Schaltmodus ist ein Toggle. Bei jedem Auslösen des Source Datenpunktes wird der Target Datenpunkt umgedreht. 
Ist der Target vom Typ Level (also ein Dimmer) dann wird zwischen 0 und 100% gewechselt.

Es gibt jedoch auch die Möglichkeit, den Level über diese Funktion auf und ab zu ändern.
Dazu muss im Parameter options der mode gesetzt werden. 

options = {'mode':...}

Modi: toggle, level_both (es wird in 10% hoch und wieder runter gedimmt), level_up, level_down


Wird im callback Parameter eine Funktion mitgeliefert, wird diese am Ende des Events ausgeführt