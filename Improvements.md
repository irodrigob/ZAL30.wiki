* 07/05/2020. Nuevo selector para seleccionar el texto que se mostrará en la cabecera de la columna en los listados. Los valores posibles son: / New selector to select the text to be displayed in the column header in the listings. Possible values are:
  * Short: Texto corto / Short text
  * Medium: Texto mediano / Medium text
  * Long: Texto largo / Long text
  * Header: Texto cabecera / Header Text
  * Auto: Al listado ALV se le pasa todos los campos anteriores y será el ALV que determine cual utilizar. Salvo el campo de cabecera(REPTEXT) que se informará el texto más largo de todos ellos. En el caso de al aplicación en UI5 se mostrará el texto de cabecera. / The ALV list is passed all the previous fields and it will be the ALV that determines which one to use. Except for the header field (REPTEXT), the longest text of all of them will be reported. In the case of the application in UI5, the header text will be displayed.

* 10/06/2020. Cuando se produce un error en la línea el ALV muestra un error, pero ahora esa línea se marca como errónea: / When an error occurs on the line the ALV shows an error, but now that line is marked as wrong

![Actions - Row error](https://github.com/irodrigob/ZAL30/blob/master/docs/actions_row_error.png)

De esta manera siempre sabremos que línea es errónea en todo momento. / In this way we will always know which line is wrong at all times.

Si se pulsa sobre el icono del semáforo en rojo vemos los mensajes de errores de la línea: / If you click on the red traffic light icon we see the error messages of the line:

![Action - Row messages](https://github.com/irodrigob/ZAL30/blob/master/docs/![Toolbar View](https://github.com/irodrigob/ZAL30/blob/master/docs/toolbar_view.png))

Esto permite simplificar el control de errores en el proceso de grabación. / This simplifies error control in the recording process.