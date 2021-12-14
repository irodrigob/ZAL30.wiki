## 10/06/2020
* Cuando se produce un error en la línea el ALV muestra un error, pero ahora esa línea se marca como errónea: 

![Actions - Row error](https://github.com/irodrigob/ZAL30/blob/master/docs/actions_row_error.png)

De esta manera siempre sabremos que línea es errónea en todo momento.

Si se pulsa sobre el icono del semáforo en rojo vemos los mensajes de errores de la línea:

![Action - Row messages](https://github.com/irodrigob/ZAL30/blob/master/docs/actions_row_messages.png)

Esto permite simplificar el control de errores en el proceso de grabación.

## 07/05/2020
* Nuevo selector para seleccionar el texto que se mostrará en la cabecera de la columna en los listados. Los valores posibles son: 

  * Short: Texto corto.
  * Medium: Texto mediano.
  * Long: Texto largo.
  * Header: Texto cabecera.
  * Auto: Al listado ALV se le pasa todos los campos anteriores y será el ALV que determine cual utilizar. Salvo el campo de cabecera(REPTEXT) que se informará el texto más largo de todos ellos. En el caso de al aplicación en UI5 se mostrará el texto de cabecera. 