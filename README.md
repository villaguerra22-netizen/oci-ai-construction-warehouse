# OCI AI Construction Warehouse

Sistema de gestión y automatización de almacén para obra civil construido sobre **Oracle Cloud Infrastructure (OCI)**, combinando un **Sistema de Registro** transaccional en servicios *Always Free* con automatización documental mediante **IA (OCR + Generative AI)**.

## Problema de negocio
En obras de edificación multifamiliar, el control de almacén suele depender de guías de remisión en papel, vales de salida físicos y hojas de cálculo aisladas. Esto genera:
- Riesgo de quiebres de stock en materiales críticos (acero, concreto, aditivos).
- Errores de digitación, guías duplicadas o fechas inconsistentes al reportar a Administración.
- Baja trazabilidad en la entrega y valorización de EPP para el área de Seguridad (SOMA).

## Arquitectura en Oracle Cloud (OCI)
El proyecto sigue un enfoque de dos capas: un **Sistema de Registro** centralizado y gratuito para la operación diaria, más una **Capa de IA** para lectura y validación automática.

| Capa | Servicio OCI | Modalidad | Función en obra |
| :--- | :--- | :--- | :--- |
| **Sistema de Registro** | Autonomous Database (ATP) | Always Free | Base de datos relacional del kárdex (entradas, salidas, stock, personal y EPP). |
| **Interfaz Web / Móvil** | Oracle APEX | Always Free | Formularios operativos para registrar movimientos y consultar stock en tiempo real. |
| **Respaldo Documental** | OCI Object Storage | Always Free | Almacenamiento seguro de imágenes de guías de remisión y vales. |
| **Extracción Automática** | OCI Document Understanding | Capa IA (OCR) | Lectura automática de guías y vales con validación humana (*human-in-the-loop*). |
| **Control y Reportes** | OCI Generative AI | Capa IA | Detección de anomalías/duplicados y resúmenes ejecutivos por excepción. |

## Hoja de ruta de implementación
- [x] **Fase 0:** Diseño de arquitectura, protocolo de seguridad y repositorio de portafolio.
- [ ] **Fase 1 — Cimientos:** Compartimento `Almacen-Obra`, Bucket `guias-y-vales`, Autonomous DB (*Always Free*) y Workspace en APEX.
- [ ] **Fase 2 — Kárdex vivo:** Modelo relacional (4 tablas base), formularios de entradas/salidas y cálculo automático de saldos.
- [ ] **Fase 3 — OCR con IA:** Integración con OCI Document Understanding para precargar guías de remisión.
- [ ] **Fase 4 — Control y Reportes:** Alertas de stock mínimo, reporte de valorización de EPP y exportación limpia a Excel.

## Estructura del repositorio
- `database/` — Scripts DDL de tablas, vistas y datos ficticios de prueba.
- `apex-app/` — Exportación versionada de la aplicación Oracle APEX.
- `ai-workflows/` — Prompts, reglas de validación y configuración de flujos OCR (sin credenciales).
- `docs/` — Diagramas de arquitectura y capturas de pantalla con datos simulados.

## Seguridad y privacidad
Este repositorio contiene exclusivamente arquitectura, código fuente y datos ficticios de demostración. Ningún registro real de obra, proveedor, precio ni credencial de OCI forma parte de este código.

---
**Autor:** Alejandro Villanueva | Consultoría en IA aplicada y procesos operativos en OCI
