# 🐦 BlueBird - Documentación del Proyecto

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue)

## 📚 Tabla de Contenido

- [Descripción](#descripción)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Requisitos Previos](#requisitos-previos)
- [Instalación y Configuración](#instalación-y-configuración)
- [Ejecución](#ejecución)
- [Uso de la API](#uso-de-la-api)
- [Testing](#testing)
- [Contribución](#contribución)
- [Licencia y Autores](#licencia-y-autores)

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

test
