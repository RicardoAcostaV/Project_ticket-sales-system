# Sistema de Reservación y Venta de Boletos de Cine

Proyecto de acreditación de Tecnología Orientada a Objetos.

Universidad Autónoma de San Luis Potosí — Facultad de Ingeniería.

## Descripción

Sistema desarrollado en Java orientado a la administración de funciones cinematográficas, reservación de asientos y venta de boletos, aplicando los fundamentos de la programación orientada a objetos y los principios de diseño de software.

## Funcionalidades previstas

### Cliente

- Consultar la cartelera.
- Buscar y filtrar películas.
- Consultar funciones y disponibilidad de asientos.
- Reservar asientos.
- Cancelar reservaciones.
- Realizar pagos mediante diferentes métodos.
- Consultar boletos y reservaciones.

### Administrador

Se creo una consola para admin y donde solo el accede a la gestion de cines que a su vez esta accede a los metodos de la clase Cadena (cadena de cines) donde puede gestionar
las otras diferentes clases y cumplir con sus responsabilidades.

## Diseño del sistema

El sistema utiliza un modelo orientado a objetos que distribuye las responsabilidades entre las diferentes entidades del dominio.

Entre los conceptos aplicados se encuentran:

- Abstracción.
- Encapsulación.
- Herencia.
- Polimorfismo.
- Principios SOLID.
- Manejo de colecciones.
- Gestión de estados.

### Gestión de asientos

La disponibilidad de los asientos se administra de manera independiente para cada función.

Se utiliza una lista para representar los asientos disponibles y un HashMap para relacionar las reservaciones en proceso con sus respectivos asientos.

### Métodos de pago

El diseño contempla una abstracción común para los diferentes métodos de pago, permitiendo incorporar nuevas modalidades sin modificar la lógica principal de reservación.

## Tecnologías

- Java.
- UML.
- PlantUML.
- Git.
- GitHub.

## Estado del proyecto

- [x] Modelado inicial del dominio.
- [x] Diseño del flujo de reservación.
- [x] Diseño de métodos de pago.
- [x] Diseño de gestión de disponibilidad.
- [x] Modelado del administrador.
- [ ] Validación del diagrama de clases.
- [ ] Implementación.
- [ ] Pruebas unitarias.
- [ ] Documentación final.

## Autor

Ricardo Acosta

Ingeniería en Sistemas Inteligentes — UASLP.
