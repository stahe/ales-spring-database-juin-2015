# Uso de una base de datos relacional con el ecosistema Spring (junio de 2015)

El objetivo de este proyecto es estudiar y comparar diferentes arquitecturas de acceso a datos en una aplicación Java basada en el ecosistema **Spring**, en particular **Spring JDBC** y **Spring JPA**, aplicadas a una base de datos relacional.

El material teórico y didáctico correspondiente está disponible aquí:  
👉 https://stahe.github.io/ales-spring-database-juin-2015/

---

## Objetivos del proyecto

- Comprender una **arquitectura de aplicación en capas**
- Comparar dos enfoques para el acceso a datos:
  - JDBC «clásico»
  - JPA (Java Persistence API)
- Medir y comparar el **rendimiento** de ambas soluciones
- Estudiar los desafíos de la **portabilidad entre SGBD**

---

## Arquitectura general

La aplicación se basa en una arquitectura en capas, en la que el flujo de ejecución va de izquierda a derecha:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000007080000017A09403716.png)


### Función de las capas

#### Capa de interfaz de usuario (UI)
- Punto de acceso a la aplicación
- Recibe las acciones del usuario
- Muestra los resultados

#### Capa de negocio
- Implementa las **reglas de negocio**
- Procesa datos procedentes de:
  - la base de datos (a través de DAO)
  - el usuario (a través de la interfaz de usuario)
- Puede devolver o guardar los resultados

#### Capa DAO (Objeto de Acceso a Datos)
- Ofrece una **interfaz para acceder a los datos de negocio**
- Oculta los detalles técnicos del acceso a la base de datos
- Depende de la tecnología utilizada (JDBC o JPA)

#### Capa JDBC
- Interfaz estándar para acceder a bases de datos relacionales
- Independiente del SGBD (a través de controladores JDBC)
- Ofrece buen rendimiento, pero en la práctica tiene una portabilidad limitada

---

## Evolución hacia JPA

Desde mediados de la década de 2000, la arquitectura puede evolucionar de la siguiente manera:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006FE000001774C207100.png)

### Características de JPA

- La capa **JPA** genera las consultas SQL
- La capa DAO:
  - ya no contiene SQL
  - trabaja con objetos persistentes
- Ventajas:
  - mayor portabilidad entre SGBD
  - abstracción del SQL propietario
- Desventaja:
  - el rendimiento suele ser menor que con JDBC

JPA formaliza conceptos que anteriormente habían sido introducidos por marcos de trabajo como **Hibernate**.

---

## Comparación entre JDBC y JPA

El proyecto implementa **dos implementaciones DAO independientes**:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006FE000001774C207100.png)

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006E10000016947159BE8.png)


### Restricciones comunes

- `DAO1` y `DAO2` implementan **la misma interfaz `IDAO`**
- Las pruebas unitarias son **idénticas** para ambas implementaciones
- Objetivo: comparar **el funcionamiento** y **el rendimiento**

---

## Pruebas y rendimiento

- Las pruebas se ejecutan con **JUnit**
- Se utiliza una sola clase de prueba (`JUnitTestsDao`)
- Con los resultados se puede:
  - verificar la conformidad funcional;
  - comparar los tiempos de ejecución de JDBC y JPA;

---

## Portabilidad del SGBD

Aunque JDBC busca la máxima portabilidad:
- el SQL propietario;
- las estrategias para generar claves primarias;
- las palabras reservadas específicas;

limitan esta portabilidad en la práctica.

En este proyecto, las arquitecturas de JDBC y JPA se han portado a **seis SGBD diferentes**, a costa de configuraciones específicas para cada SGBD.

---

## Conclusión

Este proyecto ilustra:
- las consideraciones entre **rendimiento** y **abstracción**
- las decisiones arquitectónicas relacionadas con el acceso a los datos
- la contribución de Spring a la estructuración y la capacidad de prueba de las aplicaciones

Constituye una herramienta educativa para comprender de manera concreta JDBC, JPA y sus aplicaciones comparativas en una arquitectura Spring.

---
