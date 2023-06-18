Welcome to the twQ103_2223-ph-fuentealbilla wiki!

Primero hicimos los ficheros de los 12 meses de 2023 con todos los datos, de forma aleatoria pero con coherencia de los valores.

En cuanto al codigo empezamos declarando las bibliotecas y el struct TDistrito donde declarariamos las variables parametros[200] (fuentes), ph, conductividad, turbidez y coliformes.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/737d0997-2737-479c-8179-5813d2f53ae3)

A continuación, solicitamos al usuario que ingrese el nombre del archivo que contiene los datos del proyecto. Utilizamos la función `scanf` para leer el nombre proporcionado y almacenarlo en una variable llamada `nombrefichero`. Este fichero tendrá que ser de la forma “2023XX_Lavapies.txt”, siendo XX el número de mes del que se quiera consultar los datos.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/f9001101-b820-4ee7-b645-5f3992d465fa)

Abrimos el archivo de entrada utilizando la función `fopen` y verificamos si la apertura fue correcta mediante una comprobación if(fentrada==NULL). En caso contrario, mostramos un mensaje de error utilizando `printf` y finalizamos el programa.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/7f7d047f-3248-45e0-b9e7-9b22a71de19e)

Luego, preguntamos al usuario si desea guardar los datos en un archivo de texto al finalizar el programa. Si el usuario selecciona la opción de guardar, solicitamos el nombre del archivo de salida y abrimos el archivo en modo escritura utilizando `fopen`. Al igual que antes, verificamos si la apertura fue correcto y mostramos un mensaje de error si no se puede abrir el archivo de salida.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/6d28cfca-1af9-4adc-896c-17b78dcde654)
![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/8f830964-b454-4af0-ad89-c69f27bd36df)

Hacemos la funcion fopen para poder leer el documento para más tarde crear la función void imprimirMes la cual lee todo el documento .txt y lo imprime por pantalla mediante varios bucles for utilizados tanto para leer el documento como para imprimirlo por pantalla en cuanto el usuario escriba el nombre del fichero. Después de leer los datos del archivo, mostramos por pantalla y, si es necesario, escribimos en el archivo de salida, los encabezados de las columnas utilizando `printf` y `fprintf`, respectivamente.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/10db576b-10f1-40cf-b517-1767695e5419)

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/639c5393-8387-400c-a1f3-d9cd1860c445)

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/f2d344b8-cc7a-4e23-b4c5-b37709c6eebc)


Después de invocar a la función anteriormente dicha en el main procedemos a hacer un switch case para darle al usuario 4 opciones: hacer la media de alguno de los valores, el máximo, el mínimo, o salir del programa. Para este switch case declaramos una variable llamada `estadísticas` para almacenar la opción seleccionada por el usuario. Utilizamos el tipo `int` para representar las diferentes opciones de estadísticas que el usuario puede elegir.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/b61d197d-4f00-4be7-a446-c347dabc6735)
![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/52f6cb9f-3eb6-45bd-a66c-6d93aeeb461d)
![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/3be0fd9e-f1f7-4ea0-bcc5-c2b839bbf2d5)

Las estadísticas son funciones simples con bucles for creadas aparte para invocarlas dependiendo de la opción elegida por el usuario.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/81195db9-003c-47b0-8d80-d693c5be96e8)
![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/61902a1f-66eb-470d-9cf0-d177b46ebc67)
![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/6a281cf0-0073-43f6-a2ab-fb3b571c095f)

Si el usuario finalmente decide cerrar el programa utilizamos un fclose(fsalida) si eligió al principio la opción de guardar en el archivo y un return 0.

![image](https://github.com/aigora/twQ103_2223-ph-fuentealbilla/assets/130644121/a10b3233-7abe-4282-9b77-d6bfa7acdab6)

