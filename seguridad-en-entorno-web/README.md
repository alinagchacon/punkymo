---
description: ModSecurity
---

# Seguridad en entorno web



ModSecurity Project - `https://modsecurity.org/`

**ModSecurity** es un motor de cortafuegos de aplicaciones web (**WAF**, _Web Application Firewall_) de código abierto y multiplataforma, mantenido de forma activa por la comunidad y respaldado por la fundación **OWASP**. Conocido como la _"navaja suiza"_ de los WAF, inspecciona el tráfico HTTP(S) en ambos sentidos (peticiones entrantes y respuestas salientes) para ofrecer visibilidad completa y protección frente a amenazas cibernéticas mediante un potente lenguaje de reglas y API.

### Versiones Oficiales&#x20;

El proyecto mantiene activas dos ramas principales de desarrollo (con última fecha de lanzamiento registrada el **29 de septiembre de 2026**):

* **Rama v2 (Estable / Clásica):** Versión **2.9.15** (habitualmente integrada como módulo en servidores Apache).
* **Rama v3 (`libmodsecurity`):** Versión **3.0.17** (arquitectura modular independiente del servidor web, utilizada mediante conectores como `ModSecurity-nginx`).

### Fundación OWASP

El proyecto **ModSecurity** se encuentra bajo la custodia oficial de la **OWASP® Foundation**, la comunidad abierta de referencia dedicada a la seguridad de aplicaciones.

* **Integración estratégica:** Dado que OWASP ya gestiona el **Core Rule Set (OWASP CRS)** —el conjunto de reglas WAF más extendido del mercado—, integrar el motor de ModSecurity bajo su mismo paraguas permite dirigir su evolución con una visión integral y lograr una cohesión técnica mucho más estrecha entre el motor y sus reglas.
* **Adopción global:** Es utilizado en millones de dominios por empresas privadas, organismos gubernamentales, proveedores de servicios de Internet (ISP) y fabricantes comerciales de soluciones WAF.

### Escenarios de uso

ModSecurity está diseñado para cubrir cuatro grandes casos de uso en entornos de producción:

1. **Monitorización de seguridad y control de acceso en tiempo real:** Inspección continua del tráfico HTTP para detectar y bloquear ataques activos (como inyecciones SQL, XSS o _Path Traversal_) antes de que alcancen la aplicación.
2. **Registro completo de tráfico HTTP (**_**Full HTTP Traffic Logging**_**):** Capacidad de auditar y almacenar en detalle cabeceras y cuerpos de peticiones y respuestas para análisis forense y cumplimiento normativo.
3. **Evaluación pasiva continua de seguridad:** Análisis del comportamiento de las aplicaciones web sin interferir en el tráfico de los usuarios (`DetectionOnly`) para identificar anomalías o debilidades.
4. **Endurecimiento de aplicaciones web (**_**Web Application Hardening**_**):** Aplicación de parches virtuales (_virtual patching_) y restricciones estrictas sobre protocolos y parámetros para proteger aplicaciones vulnerables o heredadas.

### Principios de diseño del proyecto

El desarrollo y arquitectura del motor se rigen por cuatro pilares fundamentales:

* **Flexibilidad:** Adaptable a múltiples plataformas, servidores web y arquitecturas mediante su lenguaje de reglas personalizable.
* **Pasividad:** Capacidad de operar sin alterar el flujo ni el rendimiento normal de las aplicaciones web legítimas.
* **Previsibilidad:** Comportamiento determinista y transparente en la evaluación de cada fase de la transacción HTTP.
* **Calidad sobre cantidad:** Priorización de reglas y funcionalidades robustas, bien probadas y con baja tasa de falsos positivos frente a la acumulación innecesaria de firmas.
