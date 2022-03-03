## ¿Cómo resolví el problema?

Para la función getArray tuve varias complicaciones en su lógica en principio, estaba mal interpretando el hecho de que ya me daban una estructura pero luego comprendí y corregí con éxito, pensé en una estructura para en un principio obtener el tamaño del arreglo y esto era con un fgets. y luego de un for para cada uno de los elementos que irían en el array.

Después de esto tuve un error y era que parr->pdata era inicializado como NULL por lo que tuve que regresar a los ejercicios de memoria y aprender a usar malloc para darle el espacio a pdata.

En un momento intente hacer uso de scanf para reemplazar a fgets.

Luego poder hacer el ingreso del array pasé a common, pasó un momento en que ingresé la lógica teniendo en cuenta que no se iba a buscar si había dato repetido en arr3.

Estuve haciendo intentos de cómo encontrar el tamaño del arr3, sin saber los elementos de arr3 pero... No fue posible, por lo que pasé entonces a definir el arr3 para luego saber el tamaño, definir el tamaño de memoria para arr3->pdata y poder enviar los datos, a lo que tuve que crear un array donde guardar los datos que ingresarían a arr3, luego de esto y con una lógica un tanto simple, agregué un 3er for que me comió un poco la cabeza, pero luego pude identificar un condicionante o bool para poder saber si había repetición o no dentro del arr3 en comparación con los demás, luego de esto ingresé un for luego de todos los ciclos comparativos para agregar los elementos similares al arr3.

Me faltó aclarar que en un final... Me enteré que una variable que se deja definir por C, queda definida con valores muy extraños, por lo que tuve que llenar el arreglo donde iban los elementos similares con -1.