Generador de Archivos de Información para Ventas

Este proyecto en Java tiene como objetivo generar archivos de prueba que simulan información de vendedores, productos y ventas. Es útil para proyectos académicos o simulaciones de sistemas de ventas.

 Archivos Generados
 
El programa crea los siguientes archivos de texto:

salesmen_info.txt: Información de vendedores (tipo de documento, ID, nombre, apellido).
products.txt: Información de productos (ID, nombre, precio).
ventas_<nombre_vendedor>.txt: Archivos individuales de ventas por vendedor.

Funcionamiento
El programa genera datos aleatorios a partir de listas predefinidas de nombres, apellidos y productos. Se asegura de evitar duplicados en IDs y productos.

Ejecución principal

public static void main(String[] args)

Genera 5 vendedores.
Genera 5 productos.
Genera 3 ventas para cada uno de los 5 vendedores.

 Estructura de los archivos
 
salesmen_info.txt
CC;12345678;Camila;Gómez
CC;23456789;Juan;López
...
products.txt
P100;Café;4500.0
P101;Donas;3200.0
...
ventas_Camila_Gómez.txt
CC;12345678
P100;2;
P102;5;
...


Requisitos
Java 8 o superior
NetBeans IDE (opcional, pero recomendado para desarrollo)

