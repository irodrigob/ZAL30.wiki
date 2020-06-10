* 07/05/2020. Nuevo selector para seleccionar el texto que se mostrará en la cabecera de la columna en los listados. Los valores posibles son: / New selector to select the text to be displayed in the column header in the listings. Possible values are:
  * Short: Texto corto / Short text
  * Medium: Texto mediano / Medium text
  * Long: Texto largo / Long text
  * Header: Texto cabecera / Header Text
  * Auto: Al listado ALV se le pasa todos los campos anteriores y será el ALV que determine cual utilizar. Salvo el campo de cabecera(REPTEXT) que se informará el texto más largo de todos ellos. En el caso de al aplicación en UI5 se mostrará el texto de cabecera. / The ALV list is passed all the previous fields and it will be the ALV that determines which one to use. Except for the header field (REPTEXT), the longest text of all of them will be reported. In the case of the application in UI5, the header text will be displayed.