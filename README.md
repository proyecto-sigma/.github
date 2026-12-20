# Proyecto SIGMA
**Sistema Inteligente de Gestión y Monitorización Ambiental**

Red *Open Source* de nodos IoT autónomos e infraestructura local de análisis en tiempo real para monitorizar la calidad del aire, la contaminación acústica y las islas de calor en entornos escolares.

El proyecto integra Formación Profesional (**CFGB, CFGM y CFGS**) de las familias de **Informática y Comunicaciones** y **Electricidad y Electrónica**, uniendo soberanía tecnológica, aprendizaje basado en proyectos reales y servicio a la comunidad educativa.

---

## Arquitectura del sistema

SIGMA adopta una arquitectura distribuida en estrella de código abierto y gestión local del dato:

1. **Nodos sensores autónomos (Edge / OE2):** estaciones basadas en **DFRobot FireBeetle 2 ESP32-E (16 MB Flash + PSRAM)** alimentadas mediante panel fotovoltaico y batería, con ciclos de *Deep Sleep*, ahorro nocturno y buffer local en **LittleFS** para evitar pérdidas ante cortes de red.
2. **Comunicación segura:** envío en ráfaga mediante **MQTT sobre TLS (MQTTS, puerto 8883)** con validación de certificado CA y credenciales aisladas por nodo.
3. **Servidor central local (OE1):** pila contenerizada (Docker Compose) desplegada en infraestructura del centro con broker **Mosquitto**, servicio ingestor, base de datos de series temporales **TimescaleDB**, visualización en **Grafana** y proxy inverso **Caddy**.

### Variables monitorizadas

| Categoría | Parámetros | Sensor / Módulo en nodo |
| :--- | :--- | :--- |
| **Gases en ppm** | NO₂, CO, VSC (H₂S + SO₂) | 4× SPEC ULPSM + ADS1115 (16 bits) |
| **Partículas en suspensión** | PM1.0, PM2.5, PM4.0, PM10.0 | Sensirion SEN65 |
| **Índices de calidad del aire** | VOC Index y NOx Index | Sensirion SEN65 |
| **Microclima** | Temperatura, humedad y presión atmosférica | BME280 *(SEN65 como respaldo T/HR)* |
| **Acústica** | Nivel de presión sonora continuo (dBA, IEC 61672-1) | Micrófono MEMS INMP441 (I2S) |
| **Radiación solar** | Índice UV | LTR390 *(soporte en firmware)* |

---

## Repositorios de la organización

| Repositorio | Contenido |
| :--- | :--- |
| [`sigma-firmware`](https://github.com/proyecto-sigma/sigma-firmware) | Firmware del nodo ESP32-E (sensores, calibración, buffer LittleFS, *Deep Sleep* y MQTTS). |
| [`sigma-infra`](https://github.com/proyecto-sigma/sigma-infra) | Despliegue Docker del servidor central, aprovisionamiento de Grafana, esquemas de TimescaleDB y configuración de Mosquitto. |

*(Sustituye o añade enlaces si creas repositorios adicionales para hardware/carcasas 3D, documentación pedagógica o IA predictiva).*

---

## Objetivos del proyecto (OE1 – OE9)

- **OE1.** Implementar la infraestructura de servidor local (virtualización, bases de datos, dashboards, Big Data y analítica).
- **OE2.** Desplegar la red de **10 nodos sensores IoT** bajo estándares de hardware abierto.
- **OE3.** Capacitar al alumnado mediante formación técnica senior con empresas colaboradoras.
- **OE4.** Aplicar metodologías ágiles (**Scrum**) con Sprints quincenales y validación de entregables.
- **OE5.** Fomentar la cultura *Maker* y el conocimiento abierto (**Open Source**).
- **OE6.** Integrar **Aprendizaje-Servicio (ApS)** vinculando la técnica con el impacto social.
- **OE7.** Divulgar y trabajar los **ODS de la ONU (Agenda 2030)**.
- **OE8.** Colaborar con otros centros fomentando la transferencia de conocimiento y alianzas.
- **OE9.** Difundir informes de calidad ambiental a la comunidad educativa.

> Esta base tecnológica y el histórico estructurado en series temporales están diseñados para habilitar, en futuras fases, modelos de **inteligencia artificial predictiva**.

---

## Alineamiento con los ODS (Agenda 2030)

- **ODS 3 — Salud y bienestar:** meta 3.9 (reducción de riesgos por contaminación química y polución).
- **ODS 4 — Educación de calidad:** metas 4.4 (competencias técnicas para el empleo) y 4.7 (educación para el desarrollo sostenible).
- **ODS 11 — Ciudades y comunidades sostenibles:** meta 11.6 (reducción del impacto ambiental urbano).
- **ODS 13 — Acción por el clima:** meta 13.3 (educación y sensibilización medioambiental).
- **ODS 17 — Alianzas para lograr objetivos:** meta 17.6 (transferencia tecnológica abierta entre centros).

---

## Metodología e innovación

- **Metodológica (Agile-Scrum):** trabajo en equipos multidisciplinares con Sprints quincenales y empresa colaboradora en el rol de *Product Owner*.
- **Tecnológica (Soberanía del Dato y Open Source):** diseño propio del firmware y la arquitectura de datos con software libre, 100 % replicable por cualquier otro centro educativo.
- **Pedagógica (Aprendizaje-Servicio):** aplicación directa de los módulos de Sistemas, Electrónica y Desarrollo a un servicio real de salud ambiental para la comunidad.

---

## Seguridad y replicabilidad

Nunca se suben credenciales, certificados privados ni constantes individuales de estación a estos repositorios:

- En `sigma-firmware`, cada estación utiliza su propio archivo local `Secrets.h` (ignorado en `.gitignore`).
- En `sigma-infra`, los archivos `.env`, credenciales de nodos y certificados TLS se gestionan localmente en el servidor.

---

## Licencia y colaboración

- **Licencia:** *(indicar licencia elegida antes de publicar: p. ej., MIT / GPL-3.0 para código y CC BY-SA 4.0 / CERN-OHL para documentación y hardware).*
- **Cómo contribuir o replicar SIGMA en tu centro:** abre un *Issue* en el repositorio correspondiente indicando si se trata de hardware/sensores, firmware o infraestructura de servidor.
