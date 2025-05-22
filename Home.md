# 🐦 BlueBird - Documentación del Proyecto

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