# Sistema de Gestión para Tienda de Videojuegos Retro “RetroZ”

## Introducción

En la actualidad, los videojuegos retro han vuelto a ganar popularidad entre muchas personas debido a la nostalgia y al interés por las consolas clásicas. Muchas tiendas pequeñas se dedican a vender videojuegos antiguos, consolas retro y accesorios relacionados con el mundo gamer. Sin embargo, varios de estos negocios todavía manejan sus ventas y alquileres de forma manual, utilizando cuadernos o archivos simples, lo que puede generar errores y pérdida de información.

Debido a esta problemática, se propone el desarrollo de un sistema web llamado “RetroZ”, el cual permitirá administrar de manera más organizada los productos, las ventas, los alquileres y la información de los clientes. Este proyecto busca aplicar conceptos básicos de levantamiento de requerimientos y análisis de sistemas, identificando las necesidades principales del negocio para ofrecer una solución tecnológica adecuada.

---

# Descripción del Negocio

RetroZone es una tienda enfocada en la venta y alquiler de videojuegos retro, consolas clásicas y accesorios gamer. El negocio está dirigido principalmente a personas fanáticas de videojuegos antiguos como PlayStation 1, Nintendo 64, Game Boy, Super Nintendo y otras consolas clásicas.

La tienda ofrece servicios como:

- Venta de videojuegos retro
- Venta de consolas usadas
- Alquiler de videojuegos por días
- Venta de accesorios gamer
- Preventa de productos coleccionables

El negocio necesita un sistema que permita controlar de manera organizada todos estos procesos para evitar problemas administrativos y mejorar la atención al cliente.

---

# Alcance del Sistema

El sistema permitirá realizar las siguientes funciones:

- Inicio de sesión de empleados y administradores.
- Registro de productos.
- Registro de clientes.
- Realización de ventas.
- Gestión de alquileres.
- Generación de facturas.
- Consulta de historial de ventas.
- Actualización automática del inventario.

El sistema no incluirá pagos en línea ni envíos a domicilio en esta primera versión.

---

# Actores del Sistema

## Administrador

Es la persona encargada de controlar toda la información del sistema.

Funciones:
- Registrar productos
- Modificar precios
- Consultar ventas
- Administrar empleados
- Revisar inventario

---

## Empleado

Es quien atiende a los clientes dentro de la tienda.

Funciones:
- Registrar ventas
- Gestionar alquileres
- Generar facturas
- Consultar disponibilidad de productos

---

## Cliente

Es la persona que compra o alquila videojuegos o consolas.

Funciones:
- Comprar productos
- Alquilar videojuegos
- Consultar disponibilidad

---

# Requerimientos Funcionales

Los requerimientos funcionales representan las acciones y procesos que el sistema debe realizar.

## RF01
El sistema debe permitir el inicio de sesión mediante usuario y contraseña.

## RF02
El administrador debe poder registrar videojuegos, consolas y accesorios.

## RF03
El sistema debe permitir editar la información de los productos.

## RF04
El empleado debe poder registrar ventas de productos.

## RF05
El sistema debe permitir registrar alquileres de videojuegos.

## RF06
El sistema debe calcular automáticamente el valor total de una compra o alquiler.

## RF07
El sistema debe generar facturas automáticamente.

## RF08
El sistema debe actualizar el inventario después de cada venta o alquiler.

## RF09
El sistema debe permitir consultar el historial de ventas.

## RF10
El sistema debe mostrar alertas cuando un videojuego alquilado no haya sido devuelto.

---

# Requerimientos No Funcionales

Los requerimientos no funcionales describen características de calidad del sistema.

## RNF01
El sistema debe ser fácil de usar para cualquier empleado.

## RNF02
La respuesta del sistema no debe superar los 3 segundos.

## RNF03
La información debe almacenarse de forma segura.

## RNF04
El sistema debe funcionar en navegadores modernos.

## RNF05
La interfaz debe ser sencilla y organizada.

## RNF06
El sistema debe tener disponibilidad continua durante el horario laboral.

---

# Proceso Principal del Sistema

## Proceso de Alquiler de Videojuegos

1. El empleado inicia sesión en el sistema.
2. Busca el videojuego solicitado.
3. Verifica disponibilidad.
4. Registra la información del cliente.
5. Define la fecha de devolución.
6. El sistema calcula el valor del alquiler.
7. Se genera la factura automáticamente.
8. El inventario se actualiza.
