# ShopAI

> Plataforma de comercio electrónico basada en arquitectura de microservicios.

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)](#)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)](#)
[![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)](#)
[![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)](#)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Estado-En%20desarrollo%20activo-yellow?style=flat)](#)

ShopAI es un proyecto personal desarrollado con **Java, Spring Boot, C# y .NET**, aplicando principios de arquitectura de microservicios, APIs REST, seguridad y separación de responsabilidades.

Actualmente el proyecto está compuesto por servicios de **identidad**, **catálogo**, un **API Gateway** y una **aplicación administrativa de escritorio**.

Este repositorio funciona como **índice del proyecto**: aquí se documenta la arquitectura general y se enlaza cada componente, que vive en su propio repositorio independiente.

---

## Tabla de contenidos

- [Arquitectura](#arquitectura)
- [Repositorios](#repositorios)
- [Tecnologías](#tecnologías)
- [Servicios](#servicios)
- [Comunicación](#comunicación)
- [Autenticación](#autenticación)
- [Persistencia](#persistencia)
- [Cómo ejecutar el proyecto](#cómo-ejecutar-el-proyecto)
- [Puertos de desarrollo](#puertos-de-desarrollo)
- [Estado del proyecto](#estado-del-proyecto)
- [Objetivo](#objetivo)
- [Autor](#autor)

---

## Arquitectura

```text
                    ┌─────────────────────┐
                    │    ShopAIDesktop    │
                    │      C# / WPF       │
                    └──────────┬──────────┘
                               │
                               │ REST
                               ▼
                    ┌─────────────────────┐
                    │     API Gateway     │
                    │ Java / Spring Boot  │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
             ┌──────────────┐      ┌──────────────┐
             │   Identity   │      │   Catalog    │
             │ Java / Spring│      │   C# / .NET  │
             └──────────────┘      └──────────────┘
```

El **API Gateway** funciona como punto de entrada único para la aplicación administrativa y enruta las solicitudes hacia el servicio correspondiente.

---

## Repositorios

ShopAI está organizado en repositorios independientes, lo que permite que cada componente mantenga su propia evolución, historial y ciclo de despliegue.

| Componente | Descripción | Stack | Repositorio |
|---|---|---|---|
| **API Gateway** | Punto de entrada único, enruta solicitudes a los microservicios | Java, Spring Boot | [shop-AI-Gateway](https://github.com/maherrera603/shop-AI-Gateway) |
| **Identity Service** | Autenticación, usuarios administrativos y roles | Java, Spring Boot, JWT | [Shop-AI-Identity](https://github.com/maherrera603/Shop-AI-Identity) |
| **Catalog Service** | Gestión de categorías y productos | C#, .NET | [Shop-AI-Catalog](https://github.com/maherrera603/Shop-AI-Catalog) |
| **Desktop App** | Aplicación administrativa de escritorio | C#, .NET 10, WPF | [Shop-AI-Desktop](https://github.com/maherrera603/Shop-AI-Desktop) |

---

## Tecnologías

**Backend**
- Java · Spring Boot · Spring Cloud Gateway · Spring Security
- C# · .NET
- APIs REST · JWT

**Base de datos**
- SQL Server
- Stored Procedures

**Desktop**
- C# · .NET 10 · WPF · XAML
- Dependency Injection · HttpClient · SharpVectors

**Herramientas**
- Git · GitHub
- Maven · .NET CLI
- Visual Studio · IntelliJ IDEA

---

## Servicios

### Identity Service
Gestiona la identidad y autenticación de la plataforma.

- Autenticación con JWT (Access Token y Refresh Token)
- Usuarios administrativos y roles
- Verificación de cuenta por correo electrónico

### Catalog Service
Gestiona el catálogo de productos de ShopAI.

- Categorías
- Productos

### ShopAI Desktop
Aplicación administrativa de escritorio (C# / WPF).

- Login y gestión de sesión
- Dashboard administrativo
- Visualización e interfaz de categorías del catálogo
- Componentes reutilizables y alertas de éxito/advertencia

---

## Comunicación

Todos los componentes se comunican mediante APIs REST, usando el API Gateway como punto de entrada único.

```text
ShopAIDesktop
      │
      │ HTTP / REST
      ▼
API Gateway
      │
      ├──────────────► Identity Service
      │
      └──────────────► Catalog Service
```

---

## Autenticación

La autenticación utiliza JWT y es gestionada por el Identity Service.

```text
ShopAIDesktop ──Sign In──► API Gateway ──► Identity Service ──JWT──► ShopAIDesktop (sesión)
```

Las operaciones protegidas requieren el token de acceso generado por el Identity Service.

---

## Persistencia

Cada servicio mantiene su propia base de datos en **SQL Server**, siguiendo el principio de *database per service*.

| Servicio | Base de datos |
|---|---|
| Identity Service | `shop_ai_identity` |
| Catalog Service | `shop_ai_catalog` |

---

## Cómo ejecutar el proyecto

1. Clonar cada repositorio individual (Gateway, Identity, Catalog, Desktop).
2. Configurar la cadena de conexión de SQL Server en cada servicio backend.
3. Levantar los servicios en el siguiente orden recomendado:
   1. Identity Service
   2. Catalog Service
   3. API Gateway
4. Ejecutar ShopAI Desktop, apuntando al API Gateway (`http://localhost:3000`).

> Cada repositorio individual incluye su propio README con instrucciones específicas de instalación y configuración.

---

## Puertos de desarrollo

| Servicio | Puerto |
|---|---:|
| API Gateway | `3000` |
| Identity Service | `3001` |
| Catalog Service | `3002` |

La aplicación administrativa utiliza el API Gateway como único punto de entrada: `http://localhost:3000`

---

## Estado del proyecto

🚧 **En desarrollo activo**

**Implementado**
- [x] API Gateway
- [x] Identity Service (autenticación JWT, usuarios administrativos, roles, verificación de cuenta, envío de correo)
- [x] Catalog Service (categorías, productos)
- [x] ShopAI Desktop (login, sesión, dashboard, integración con el Gateway)

**Próximos pasos**
- [ ] Servicio de pedidos/órdenes
- [ ] Pruebas automatizadas (unit e integración)
- [ ] Contenerización con Docker
- [ ] Pipeline de CI/CD

---

## Objetivo

Construir una plataforma de comercio electrónico con una arquitectura moderna y modular, donde cada servicio mantenga responsabilidades independientes y pueda evolucionar de forma desacoplada — aplicando en la práctica microservicios, seguridad basada en JWT y separación de responsabilidades entre capas.

---

## Autor

**Miguel Ángel Herrera Vargas**
Desarrollador Backend | .NET · Node.js · Python

[GitHub](https://github.com/maherrera603) · [LinkedIn](https://linkedin.com/in/miguel-angel-herrera-vargas)

Proyecto personal desarrollado como parte de mi crecimiento profesional en desarrollo de software y arquitectura de microservicios.
