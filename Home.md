# 🐦 BlueBird - Documentación del Proyecto

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue)

## 📚 Tabla de Contenido

- [Descripción](#descripción)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Decisiones de Diseño](#diseno)


---

## 🔍 Descripción

**BlueBird** es una aplicación web inspirada en Twitter que permite a los usuarios:

- Crear y publicar tweets (máximo 280 caracteres)
- Seguir a otros usuarios
- Consultar un timeline personalizado con los tweets de quienes siguen
- Procesamiento asíncrono de mensajes mediante AWS SQS

> Este proyecto forma parte del challenge técnico de **Ualá**.

---

## 🚀 Características

- ✍️ Tweets: creación y listado de tweets.
- 👥 Sistema de seguidores: seguir/seguir usuarios.
- 📰 Timeline personalizado.
- 📨 Integración con AWS SQS para mensajería asíncrona.
- 🧩 API RESTful para todas las operaciones.
- 💾 Persistencia en PostgreSQL.

---

## 🏗️ Arquitectura

El proyecto utiliza una **arquitectura hexagonal** (puertos y adaptadores):

### Capas principales

- **Dominio** (`domain/`): entidades, servicios, puertos, excepciones
- **Aplicación** (`application/`): orquestación de casos de uso
- **Infraestructura** (`infrastructure/`): controladores, persistencia (JPA), mensajería (Listeners/Publishers)
- **DTOs** (`dtos/`): objetos de transferencia y mapeo de datos

```mermaid
graph TB
  subgraph Infraestructura
    Web[Web Layer] --> DTOs
    Persistence[Persistence Layer] --> Entities
  end
  DTOs --> UseCases
  UseCases --> Ports
  Ports --> Services
  Services --> Models

```
## 📐 Decisiones de diseño

El desarrollo de BlueBird se abordó como un MVP (Producto Mínimo Viable), con foco en funcionalidades básicas pero con una arquitectura que permita escalar el sistema progresivamente según la demanda.

### 🧱 Escalabilidad y Separación de Servicios
Una de las decisiones clave fue construir la aplicación de manera monolítica pero modular, con la posibilidad futura de desacoplar componentes críticos como el servicio de timeline.

👉 En escenarios de alto tráfico, el timeline podría convertirse en un servicio independiente con su propia API y almacenamiento especializado.

### 🗃️ Elección futura de base de datos para Timeline
Para el componente de timeline, se consideró que una base de datos relacional (PostgreSQL) es suficiente en la etapa inicial. Sin embargo, en una escala mayor (millones de usuarios y relaciones), se investigó el uso de bases de datos NoSQL.

### 🔍 Según la investigación realizada, 
Apache Cassandra se destaca como una de las opciones más adecuadas debido a:

* Alta disponibilidad

* Escrituras distribuidas

* Buen rendimiento para workloads tipo "fan-out-on-write"

### ⚙️ Estrategias de Propagación de Tweets
Actualmente, cuando un usuario crea un tweet, este se propaga de forma inmediata a los timelines de sus seguidores (fan-out-on-write). Esta estrategia funciona en entornos controlados, pero no es escalable para usuarios con millones de seguidores.

Se consideraron alternativas más eficientes:

* Propagación selectiva: distribuir el tweet inicialmente solo a usuarios más activos.

* Propagación bajo demanda (fan-out-on-read): almacenar los tweets centralmente y generar el timeline del usuario en tiempo real al consultarlo.

* Híbrido: mezcla de fan-out-on-write para usuarios promedio y fan-out-on-read para cuentas masivas.

Estas decisiones buscan garantizar un equilibrio entre rendimiento, consistencia y costos operativos en futuras fases del sistema.