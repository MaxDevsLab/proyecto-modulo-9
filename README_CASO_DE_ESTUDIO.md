# 📁 Caso de Estudio — RetailAseo

> Proyecto integrador de los módulos 6, 7 y 8 Bootcamp JavaScript Sence Talento Digital — Alkemy 2026  
> Desarrollado por **Maximiliano Vilugrón Cofré**

---

## 📌 Descripción de la actividad

RetailAseo es una aplicación web backend para una tienda de artículos de higiene y limpieza. Se trata de una **API REST completa** construida con Node.js, Express 5, Sequelize y PostgreSQL, que expone endpoints para gestionar productos, categorías, usuarios, pedidos y archivos. El proyecto fue desarrollado de forma incremental a lo largo de tres módulos del programa, integrando cada nuevo concepto sobre la base del anterior hasta obtener un sistema funcional de gestión de comercio electrónico.

---

## 🧩 Desafío principal

El desafío central del proyecto fue **integrar múltiples conceptos técnicos en un solo sistema cohesivo**: servidor HTTP, base de datos relacional, autenticación stateless, control de roles, transacciones de base de datos y manejo de archivos, todo funcionando en conjunto sin romper la arquitectura. A nivel concreto, el punto más complejo fue implementar la creación de pedidos con **transaccionalidad real**: al registrar un pedido, el sistema debía descontar el stock de cada producto de forma atómica — si cualquier parte del proceso fallaba, toda la operación debía revertirse. Coordinar esto junto con el control de roles JWT y el manejo de errores centralizado representó el mayor salto de complejidad del proyecto.

---

## 💡 Solución propuesta

Se adoptó una **arquitectura en capas basada en el patrón MVC**, separando responsabilidades en rutas, controladores, servicios, modelos y middlewares. Esta decisión permitió aislar la lógica de negocio en la capa de servicios, manteniendo los controladores delegados y los modelos enfocados exclusivamente en la estructura de datos.

Para el problema de la transaccionalidad, se utilizó `sequelize.transaction()` que garantiza que el descuento de stock y la creación del pedido ocurran como una única operación atómica. La autenticación se resolvió con JWT stateless, validado en un middleware reutilizable que también gestiona el control de roles (usuario/admin) antes de que el request llegue al controlador.

---

## 🛠️ Herramientas técnicas utilizadas

| Tecnología | Rol en el proyecto |
|---|---|
| Node.js ≥ 18 | Runtime del servidor |
| Express 5 | Framework HTTP y manejo de rutas |
| Sequelize 6 | ORM para modelado y consultas a PostgreSQL |
| PostgreSQL | Base de datos relacional |
| jsonwebtoken | Autenticación stateless con JWT |
| bcryptjs | Hash seguro de contraseñas |
| multer | Subida y gestión de archivos |
| dotenv | Gestión de variables de entorno |
| nodemon | Recarga automática en desarrollo |

---

## 📚 Principales aprendizajes

- **Arquitectura en capas real**: entender por qué separar routes, controllers, services y models no es solo una convención sino una decisión que impacta directamente en la escalabilidad y mantenibilidad del código.
- **Autenticación stateless con JWT**: comprender la diferencia entre sesiones en servidor y tokens portables, y cómo implementar control de roles sin acoplamiento.
- **Transacciones en base de datos**: aprender que operaciones críticas de negocio requieren atomicidad y que Sequelize ofrece mecanismos nativos para garantizarla.
- **Manejo centralizado de errores**: implementar un middleware de errores global que evita la repetición de bloques try/catch y entrega respuestas consistentes al cliente.
- **Logging sin bloquear el event loop**: usar `fs.appendFile()` asíncrono para registrar cada request sin afectar el rendimiento del servidor.

---

## 📊 Métricas de impacto

| Métrica | Resultado |
|---|---|
| Endpoints implementados | 20+ rutas organizadas por recurso |
| Módulos integrados | abarca el bootcamp en su totalidad, módulos del programa (3, 4, 5, 6, 7 y 8) |
| Modelos de datos y relaciones | 6 modelos con 5 relaciones definidas |
| Cobertura funcional | Autenticación, CRUD completo, pedidos transaccionales y upload de archivos |
| Tiempo de desarrollo | Desarrollo incremental a lo largo de 3 módulos |
| Registro de actividad | Logging automático de cada request HTTP en archivo plano |

---

## ⚙️ Habilidades técnicas aplicadas

- Diseño e implementación de APIs REST con Express
- Modelado de base de datos relacional y definición de asociaciones con Sequelize
- Autenticación y autorización con JWT y control de roles
- Programación orientada a middlewares (logging, auth, errores)
- Manejo de transacciones en base de datos para operaciones críticas
- Gestión de archivos con Multer (imágenes de productos y avatares)
- Estructuración de proyectos Node.js siguiendo el patrón MVC
- Uso de variables de entorno para separar configuración del código
- Desarrollo de logica frontend
- diseño de interfaz de usuario (html, css y Js)

---

## ✅ Justificación de elección para el portafolio

Elegí RetailAseo como caso de estudio porque es el proyecto que mejor refleja la evolución técnica durante el programa. No es un ejercicio aislado sino un sistema construido de forma incremental donde cada módulo agregó una capa real de complejidad: primero el servidor y el logging, luego la base de datos y el CRUD, finalmente la autenticación y los archivos mas el diseño web de frontend (visto en los modulos 2 , 3 ,4 y 5). Eso significa que el código final es el resultado de decisiones técnicas acumuladas y revisadas, no de un desarrollo único.

Además, el dominio del problema — gestión de una tienda con pedidos, stock y usuarios — es directamente transferible a contextos laborales reales. Cualquier empresa con un sistema de inventario, e-commerce o gestión de clientes trabaja con problemas análogos. Por eso considero que este proyecto comunica de forma concreta qué sé hacer y cómo pienso cuando tengo que construir algo desde cero.

---
