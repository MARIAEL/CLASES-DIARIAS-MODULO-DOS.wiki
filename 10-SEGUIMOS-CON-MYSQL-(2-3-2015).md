![](http://grabilla.com/05304-2211342a-2e48-492b-bbd0-2c246d07ef7d.png)


Cuando volvamos a entrar a la base de datos hay que poner directamente este comando, pues la base de datos ya la importamos el día anterior (y no es necesario volver a poner **mysql -u root -p -t <employees.sql**)  

![](http://grabilla.com/05302-2882a09d-0274-4575-aa9e-279d0181e055.png)


Siempre hay que decirle qué base de datos vamos a usar porque sino nos dará error:  


![](http://grabilla.com/05302-b8703091-1a11-4fac-8014-c383e0b83b98.png)


![](http://grabilla.com/05302-0fa6bb7d-a88e-4d76-965d-f8e59921572d.png)

![](http://grabilla.com/05302-8f0cac7f-9823-434e-968f-4bfb689ec2df.png)

#Ahora vamos a hacer una tabla relacionando la base de datos y los campos de cada una de ellas:  

Primero pedimos que nos muestre las tablas de la bases de datos:  

![](http://grabilla.com/05302-a978d8e9-e32a-4bf9-ad9c-0e2a6f1439a3.png)

Después pedimos que nos muestre los campos de cada tabla de la base de datos que estamos utilizando  

![](http://grabilla.com/05302-0873212f-3e76-4133-8879-2268dccee19f.png)

![](http://grabilla.com/05302-71499277-0aca-47b4-bce2-162d2985d4d6.png)

![](http://grabilla.com/05302-deeb7b28-d9d7-40c8-9b85-19af2ead9bc8.png)

![](http://grabilla.com/05302-6bacd7c0-e268-4daf-a5b1-f08b1439f473.png)

![](http://grabilla.com/05302-a0951457-602b-4ba1-adb3-4fa58a29ede3.png)

![](http://grabilla.com/05302-7e3cf4bc-b9bf-4970-b55e-3ed0d1baa347.png)

El siguiente paso será buscar en el navegador un programa que nos ayudará a hacerla:  

![](http://grabilla.com/05302-a978d75b-8dc2-4150-9057-4f7621c0de07.png)

Ahora clicamos en LOGIN AS A GUESS  

Y dentro creamos las distintas tablas:  

![](http://grabilla.com/05302-09f8dfd0-5ea0-4236-8a0a-de1173d6b368.png)

Ahora entraremos dentro de cada una de ellas para informarlas con los campos de cada uno.  

![](http://grabilla.com/05302-f8000229-fa9b-4d8d-a7bc-1deef9d5cb97.png)

Cuando los tengamos:  

![](http://grabilla.com/05302-f026b682-1baf-49cf-8aec-89c54b2a5ce7.png)


![](http://grabilla.com/05302-e7bee747-6140-4761-8618-9c8cdda40b25.png)

Y lo guardamos como .jpg en nuestro escritorio o donde queramos.  



#EJERCICIOS

De la tabla employees coger a todos los que se llamen Facello  

![](http://grabilla.com/05302-86617736-bc72-4346-a885-9d1ed9574a65.png)

De la tabla employees coger a todos los que se llamen Facello y sean hombres.

![](http://grabilla.com/05302-9df2e407-0ec2-4bc5-a8cd-86fd1e63412c.png)

De la tabla employees coger a todos los hombres que se llamen Facello y Simmel.

![](http://grabilla.com/05302-f0928578-e4bb-4a21-a7d9-b68526bd842a.png)

Nombre y fecha de nacimiento de todos los que se llamen Rosen  

![](http://grabilla.com/05302-123524d5-f619-4419-b32f-6e98f736df0f.png)

Nombre y apellido de las 10 primeras mujeres  Sullins o Rosen  

![](http://grabilla.com/05302-5840d7b4-11b1-4f11-a338-8af42bd53c22.png)

También es válido y más corto ponerlo de este modo:  
SELECT (last_name='Sullins' OR last_name='Rosen') AND gender='F'  


Nombre y fecha de nacimiento de los hombres nacidos después de 1960   

![](http://grabilla.com/05302-83919af5-bf2e-428d-8cdb-107ac2fd72d0.png)


Mujeres nacidas en diciembre de 1964  

![](http://grabilla.com/05302-d5d186fb-e4e4-4487-afa6-ac816e6d8059.png)