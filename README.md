# Perfulandia · Microservicio de productos

Este proyecto forma parte de mis prácticas de desarrollo backend con Java y Spring Boot. El objetivo fue trabajar con un catálogo de productos y sus relaciones con categorías, marcas e inventario, utilizando una API REST y persistencia en MySQL.

## Funcionalidades

- Registrar y listar productos, categorías, marcas e inventarios.
- Consultar y eliminar productos por identificador.
- Separar la lógica de negocio de los controladores y la persistencia.
- Documentar la API con Springdoc OpenAPI.
- Practicar pruebas de controladores y servicios.

## Tecnologías

Java 17 · Spring Boot 3.3.11 · Spring Web · Spring Data JPA · MySQL · Lombok · Maven · Spring HATEOAS · Springdoc OpenAPI 2.2.0.

## API

| Método | Ruta | Operación |
| --- | --- | --- |
| GET / POST | `/api/productos` | Listar y registrar productos |
| GET / DELETE | `/api/productos/{id}` | Consultar y eliminar un producto |
| GET / POST | `/api/categorias` | Listar y registrar categorías |
| GET / POST | `/api/marcas` | Listar y registrar marcas |
| GET / POST | `/api/inventarios` | Listar y registrar inventarios |

## Ejecutar en local

Requisitos: JDK 17, Git y una instancia MySQL configurada.

```bash
git clone https://github.com/pauzunigaa/productos-perfulandia.git
cd productos-perfulandia
```

Para mantener la conexión a la base de datos fuera del código, utilizo las siguientes variables de entorno:

| Variable | Configuración |
| --- | --- |
| `DB_URL` | URL JDBC; por ejemplo, `jdbc:mysql://localhost:3306/nombre_base` |
| `DB_USERNAME` | Usuario autorizado |
| `DB_PASSWORD` | Contraseña del usuario |

Se pueden definir desde el entorno del sistema o en IntelliJ IDEA, en **Run → Edit Configurations → Environment variables**. Spring Boot también admite las variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` para sobrescribir estas propiedades. Un archivo `.env` no se carga automáticamente.

```bash
./mvnw spring-boot:run
./mvnw test
```

En Windows, utilizar `mvnw.cmd`. Las pruebas pueden requerir una configuración de base de datos. No se deben versionar contraseñas ni archivos de configuración local; si una credencial fue expuesta, debe rotarse o revocarse.

## Aprendizaje

Este ejercicio me permitió practicar la estructura de un microservicio, el manejo de entidades relacionadas y el consumo de datos mediante una API REST.
