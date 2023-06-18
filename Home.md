Welcome to the twQ103_2223-ph-fuentealbilla wiki!

Primero hicimos los ficheros de los 12 meses de 2023 con todos los datos, de forma aleatoria pero con coherencia de los valores.

En cuanto al codigo empezamos declarando el struct TDistrito donde declarariamos las variables parametros[200] (fuentes), ph, conductividad, turbidez y coliformes.

A continuación, solicitamos al usuario que ingrese el nombre del archivo que contiene los datos del proyecto. Utilizamos la función `scanf` para leer el nombre proporcionado y almacenarlo en una variable llamada `nombrefichero`. Este fichero tendrá que ser de la forma “2023XX_Lavapies.txt”, siendo XX el número de mes del que se quiera consultar los datos. Abrimos el archivo de entrada utilizando la función `fopen` y verificamos si la apertura fue correcta mediante una comprobación if(fentrada==NULL). En caso contrario, mostramos un mensaje de error utilizando `printf` y finalizamos el programa.

Luego, preguntamos al usuario si desea guardar los datos en un archivo de texto al finalizar el programa. Si el usuario selecciona la opción de guardar, solicitamos el nombre del archivo de salida y abrimos el archivo en modo escritura utilizando `fopen`. Al igual que antes, verificamos si la apertura fue exitosa y mostramos un mensaje de error si no se puede abrir el archivo de salida.

Hacemos la funcion fopen para poder leer el documento para más tarde crear la función void imprimirMes la cual lee todo el documento .txt y lo imprime por pantalla mediante varios bucles for utilizados tanto para leer el documento como para imprimirlo por pantalla al iniciar el programa. Después de leer los datos del archivo, mostramos por pantalla y, si es necesario, escribimos en el archivo de salida, los encabezados de las columnas utilizando `printf` y `fprintf`, respectivamente.

Después de invocar a la función anteriormente dicha en el main procedemos a hacer un switch case para darle al usuario 4 opciones: hacer la media de alguno de los valores, el máximo, el mínimo, o salir del programa. Para este switch case declaramos una variable llamada `estadísticas` para almacenar la opción seleccionada por el usuario. Utilizamos el tipo `int` para representar las diferentes opciones de estadísticas que el usuario puede elegir.

Las estadísticas son funciones simples con bucles for creadas aparte para invocarlas dependiendo de la opción elegida por el usuario.

Si el usuario finalmente decide cerrar el programa utilizamos un fclose(fsalida) si eligió al principio la opción de guardar en el archivo y un return 0.


