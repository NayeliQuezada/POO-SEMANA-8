# Sistema de Restaurante

## Autor

Nayeli Quezada

## Descripción

Este proyecto consiste en un sistema de gestión de restaurante desarrollado en Python utilizando Programación Orientada a Objetos (POO). Permite registrar productos, bebidas y clientes mediante un menú interactivo en consola, aplicando validaciones para garantizar la integridad de los datos.

## Objetivos

- Aplicar los principios de Programación Orientada a Objetos.
- Gestionar productos, bebidas y clientes.
- Implementar validaciones de datos.
- Utilizar herencia y polimorfismo.
- Organizar el código en módulos y paquetes.

## Estructura del Proyecto

```
restaurante_app/
│
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   ├── bebida.py
│   └── cliente.py
│
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
│
├── main.py
└── README.md
```

## Clases Implementadas

### Producto
Representa un producto del restaurante.

**Atributos:**
- codigo
- nombre
- categoria
- precio

**Métodos:**
- mostrar_informacion()

### Bebida
Hereda de la clase Producto.

**Atributos adicionales:**
- tamano

**Métodos:**
- mostrar_informacion()

### Cliente
Representa un cliente del sistema.

**Atributos:**
- identificacion
- nombre
- correo

**Métodos:**
- mostrar_informacion()

### Restaurante
Administra el registro de productos y clientes.

**Métodos:**
- registrar_producto()
- registrar_cliente()
- obtener_productos()
- obtener_clientes()

## Principios POO Aplicados

### Encapsulamiento
Los datos se gestionan mediante atributos y métodos propios de cada clase.

### Herencia
La clase `Bebida` hereda de la clase `Producto`.

### Polimorfismo
Los objetos de tipo `Bebida` pueden utilizar los métodos heredados de `Producto`.

### Abstracción
Cada clase representa una entidad específica dentro del sistema.

## Funcionalidades

- Registrar productos.
- Registrar bebidas.
- Registrar clientes.
- Listar productos registrados.
- Listar clientes registrados.
- Validación de datos de entrada.
- Menú interactivo en consola.

## Estructura del Proyecto

```text
SISTEMA DE RESTAURANTE

1. Registrar producto
2. Registrar bebida
3. Registrar cliente
4. Listar productos
5. Listar clientes
6. Salir
```

## Reflexión

El desarrollo de este proyecto permitió fortalecer los conocimientos sobre Programación Orientada a Objetos en Python, aplicando conceptos como encapsulamiento, herencia, polimorfismo y validación de datos. Además, se comprendió la importancia de estructurar adecuadamente el código en módulos para facilitar su mantenimiento y reutilización.