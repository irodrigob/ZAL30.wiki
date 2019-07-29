# Programa de mantenimiento / Maintenance program

El programa de mantenimiento es el ZAL30_MAIN_VIEW que tiene asociada la transacción ZAL30_MAIN_VIEW / The maintenance program is the ZAL30_MAIN_VIEW associated with the transaction ZAL30_MAIN_VIEW.

La pantalla principal es simple / The main screen is simple:

![Maintenance main Screen ](https://github.com/irodrigob/ZAL30/blob/master/docs/maintenance_main_screen.png)

Se introduce el nombre de la vista configurada y se ejecuta(F8) / The name of the configured view is entered and executed (F8)

## Listado / List

El listado que se muestra será de tipo ALV como el que se muestra: / The list shown will be of type ALV like the one shown

![Maintenance main Screen ](https://github.com/irodrigob/ZAL30/blob/master/docs/list_maintenance_program.png)

El funcionamiento es muy simple: / The operation is very simple:

* Los campos claves de los registros que provienen de la tabla de diccionario no son editables. Si se añade un nuevo registro si que serán editables hasta que se grabe. / The key fields of the records that come from the dictionary table are not editable. If a new record is added, it will be editable until it is saved.
* Para grabar hay que pulsar sobre el botón ![Maintenance main Screen](https://github.com/irodrigob/ZAL30/blob/master/docs/icon_save_data.png)  / To saved, click on the button: ![Maintenance main Screen ](https://github.com/irodrigob/ZAL30/blob/master/docs/icon_save_data.png)
* Si a nivel de configuración se ha indicado que se puede transportar las entradas y a nivel de sistema se permite aparecerá el siguiente botón ![Transport Entries](https://github.com/irodrigob/ZAL30/blob/master/docs/icon_transport_entries.png), para transportar las entradas seleccionadas / If at the configuration level it has been indicated that the inputs can be transported and at the system level it is allowed the following button will appear ![Transport Entries](https://github.com/irodrigob/ZAL30/blob/master/docs/icon_transport_entries.png), to transport the selected entries
* Si el botón de transportar aparece, cuando se grabe los datos se pedirá en que orden se quiere guardar los cambios. / If the transport button appears, when the data is recorded, it will be requested in which order you want to save the changes.

## Crear transacciones para mantener las vistas / Create transactions to maintain views

Si se quiere que una transacción permita mantener directamente una tabla sin necesidad de pasar el programa es tan sencillo como crear una transacción de parámetros e informar lo siguiente: / If you want a transaction to directly maintain a table without having to pass the program, it is as simple as creating a parameter transaction and reporting the following:

![Launcher transaction](https://github.com/irodrigob/ZAL30/blob/master/docs/launcher_transaction.png)  

Donde `<table name>` habrá que informar la tabla a la que se quiere llamar. / Where `<table name>` you must inform the table you want to call.