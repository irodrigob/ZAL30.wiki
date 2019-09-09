# Programa de mantenimiento / Maintenance program

El programa de mantenimiento es el ZAL30_MAIN_VIEW que tiene asociada la transacción ZAL30_MAIN_VIEW / The maintenance program is the ZAL30_MAIN_VIEW associated with the transaction ZAL30_MAIN_VIEW.

La pantalla principal es la siguiente / The main screen is the next:

![Maintenance main Screen ](https://github.com/irodrigob/ZAL30/blob/master/docs/maintenance_main_screen.png)

Se introduce el nombre de la vista configurada y se ejecuta(F8) / The name of the configured view is entered and executed (F8).

Si la pantalla tiene definido campos de selección se mostrará al pulsar Enter una vez seleccionada la vista. / If the screen has defined selection fields, it will be displayed when you press Enter once the view is selected.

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

## Exits del programa

El programa ZAL30_MAIN_VIEW tiene una serie de exit configuradas que permiten alterar el comportamiento del proceso en determinados sitios. Las exit están definidas en la interface ZIF_AL30_EXIT_CLASS y son las siguientes: / The ZAL30_MAIN_VIEW program has a series of configured exits that allow altering the behavior of the process in certain sites. The exits are defined in the ZIF_AL30_EXIT_CLASS interface and are as follows:

* EXIT_BEFORE_READ_DATA -> Entra una vez leídos los datos de la tabla. Los datos pueden ser modificados / Enter once the data in the table is read. The data can be modified.
* EXIT_AFTER_SAVE_DATA -> Entra después de grabar e informa los registros modificados, borrados y si la grabación ha ido bien. Los datos no pueden ser modificados. / Enter after recording and report the modified, deleted records and if the recording went well. The data cannot be modified.
* EXIT_BEFORE_SAVE_DATA -> Entra antes del proceso de grabación e informa de los datos modificados y borrados. Los datos pueden ser modificados. / Enter before the recording process and report the modified and deleted data. The data can be modified.
* EXIT_CHECK_AUTH_DATA_READ -> Entra mientras se leen los datos leídos y sirve para verificar si se tiene autorización para ello. El método tiene una excepción para indicar que no se tiene autorización. / It enters while reading the data read and serves to verify if you have authorization to do so. The method has an exception to indicate that there is no authorization.
* EXIT_IN_PROCESS_DATA_READ -> Entra después de la exit EXIT_CHECK_AUTH_DATA_READ y permite modificar los datos. / Enter after the EXIT_CHECK_AUTH_DATA_RECORD exit and modify the data.
* EXIT_VERIFY_CHANGE_ROW_DATA -> Entra después de todas las validaciones cuando se añade o modifica un registro nuevo en el ALV. Permite modificar los datos de entrada y devolver una estructura de error(BAPIRET2) con posibles mensajes que se mostrarán. / Enter after all validations when a new record is added or modified in the ALV. It allows you to modify the input data and return an error structure (BAPIRET2) with possible messages to be displayed.
* EXIT_VERIFY_FIELD_DATA -> Funciona como la exit EXIT_VERIFY_CHANGE_ROW_DATA pero a nivel de campo. / It works like the EXIT_VERIFY_CHANGE_ROW_DATA exit but at the field level.
* EXIT_PROCESS_CATALOG_OF_FIELD -> Entra mientras se esta procesando el catalogo de campos. El catalogo puede ser modificado. / Enter while the field catalog is being processed. The catalog can be modified.