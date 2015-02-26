Abrimos el servidor virtual Guadalinex-11  

También abrimos SUBLIME TEXT:  

![](http://grabilla.com/05212-b5523172-d7d7-4461-8e83-8ffe09b7fbc1.png)

Según podemos ver en el archivo anterior el servidor donde está alojado es Guadalinex-11.  

Ahora creamos un archivo nuevo (bt. dr) que llamaremos _header  
Es importante que lo nombremos empezando por _ para que nos los ordene en el menú de la izquierda pues vamos a utilizarlos en numerosas ocasiones.  

![](http://grabilla.com/05212-a200d933-0eab-4af9-9fdd-1f228d0e42c2.png)

En él hemos de pegar el código de navegación, que obtendremos de otro proyecto que ya tengamos hecho de otro día. 

El código CDN lo hemos de buscar en la web de Bootstrap  


![](http://grabilla.com/05212-8882dc77-2a42-4113-9a77-3e81cc2e526a.png) 

Este código es el que hace que la web que estamos creando tenga esta cabecera:  

![](http://grabilla.com/05212-dbcfcfb3-11d7-45d1-aad4-76c9a843f61f.png)

Creamos otro archivo que llamaremos _footer que debe quedar así  

![](http://grabilla.com/05212-a03dd9d6-cb72-4b0b-b6d1-0f45d2ce4039.png)

De este modo tendremos ya preparados los dos archivos a los que habrá que acudir desde cada nuevo archivo con su contenido específico.  

![](http://grabilla.com/05212-9772202b-9dec-488e-8424-5f2429d49ad3.png)

Para comprobar que funciona nos vamos al navegador y ponemos  

http://192.168.1.85/IFCT0509 (Esto es la IP del servidor donde lo tenemos alojado y la carpeta donde esta guardado)   

Si está todo correcto nos debe aparecer lo siguiente:  


![](http://grabilla.com/05212-1adb0c7f-ede9-4dc3-acdb-0b07ea1eecbc.png)  


Ahora vamos a añadir un nuevo fichero con un desplegable.  

Para ello hemos de añadir este código al archivo _header 

![](http://grabilla.com/05212-c5136a94-1bf7-489b-ae22-a9dd96b1595c.png)

que debe quedar de este modo:  

![](http://grabilla.com/05212-538ef3bf-52eb-45e9-ac80-d41023688a16.png)

Si guardamos y refrescamos el navegador nos aparecerá lo siguiente  

![](http://grabilla.com/05212-c5aabbf9-77c9-4f4f-a1e8-f594e99dcae9.png)

Para que se despliegue el menú PHP hay que copiar <script src = "jquery.js"></script>   

en la fila anterior de <script src="js/bootstrap.min.js"></script>   

![](http://grabilla.com/05212-317614bc-5627-45fa-bf5d-3043fd4e7d3f.png)

Ahora creamos un nuevo archivo (sobre el proyecto ifct0509 bt. dr. y crear archivo nuevo)  

Lo nombramos tiposdedatos.php , guardamos y copiamos lo que tenemos en el archivo index.php  

También podemos hacer cadenas de texto:  

![](http://grabilla.com/05212-cf702789-9a77-4054-a1e4-40fc4f7792a9.png)

Y operaciones matemáticas  

![](http://grabilla.com/05212-aea44c5f-f2a5-4a8d-9f41-d437489a8457.png)

![](http://grabilla.com/05212-2eb887fe-70bb-436c-83ba-2509f34ab221.png)
