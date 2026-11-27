<p align="center">
  <a href="https://github.com/oscardelacuesta/WinCVE/releases/latest">
    <img src="assets/wincve-banner.png" alt="WinCVE - Explorer & Control Center" width="100%">
  </a>
</p>

<div align="center">

# WinCVE

### Explorer & Control Center

**Free Windows Vulnerability Intelligence Platform**  
**Plataforma gratuita de inteligencia y análisis de vulnerabilidades para Windows**

[![Latest release](https://img.shields.io/github/v/release/oscardelacuesta/WinCVE?label=Release&color=6d45bd)](https://github.com/oscardelacuesta/WinCVE/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oscardelacuesta/WinCVE/total?label=Downloads&color=2878bd)](https://github.com/oscardelacuesta/WinCVE/releases)
![Windows](https://img.shields.io/badge/Windows-x64%20%7C%20x86%20%7C%20ARM64-0078D4)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Distribution](https://img.shields.io/badge/Distribution-Freeware-24854a)
![Portable](https://img.shields.io/badge/Portable-Available-6d45bd)

[**Download latest version / Descargar última versión**](https://github.com/oscardelacuesta/WinCVE/releases/latest) · [All releases](https://github.com/oscardelacuesta/WinCVE/releases) · [Report an issue](https://github.com/oscardelacuesta/WinCVE/issues) · [Palentino](https://www.palentino.es/)

[English](#english) | [Español](#español)

</div>

---

## Downloads / Descargas

### WinCVE 2.0.5 — Explorer & Control Center

Six distributions with the vulnerability catalog included. / Seis distribuciones con el catálogo de vulnerabilidades incluido.

| Architecture / Arquitectura | Installer / Instalador | Portable |
| :--- | :---: | :---: |
| **x64** — Intel / AMD 64-bit | [Download EXE · 429 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-x64-con-catalogo-setup.exe) | [Download ZIP · 456 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-x64-con-catalogo-portable.zip) |
| **x86** — 32-bit Windows | [Download EXE · 422 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-x86-con-catalogo-setup.exe) | [Download ZIP · 449 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-x86-con-catalogo-portable.zip) |
| **ARM64** — Windows on ARM | [Download EXE · 421 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-arm64-con-catalogo-setup.exe) | [Download ZIP · 450 MB](https://github.com/oscardelacuesta/WinCVE/releases/download/v2.0.5/WinCVE-2.0.5-win-arm64-con-catalogo-portable.zip) |

> For most Intel and AMD computers, choose **x64**. Portable editions do not require a conventional installation. The links above refer specifically to v2.0.5; for future versions, visit [Latest release](https://github.com/oscardelacuesta/WinCVE/releases/latest).
>
> Para la mayoría de equipos Intel y AMD, elige **x64**. Las ediciones portables no requieren una instalación convencional. Los enlaces de la tabla corresponden a la versión 2.0.5; para futuras versiones, consulta la [última publicación](https://github.com/oscardelacuesta/WinCVE/releases/latest).

---

## English

### What is WinCVE?

WinCVE is a free Windows desktop application for exploring publicly disclosed cybersecurity vulnerabilities, consulting technical information and supporting vulnerability prioritization. It brings multiple vulnerability intelligence sources into a single environment, with an integrated local catalog, a graphical explorer, a dedicated AI Control Center and command-line tools.

It is intended for IT administrators, cybersecurity professionals, developers, researchers, students and anyone interested in understanding how vulnerabilities are identified, classified and prioritized.

### Key features

| Feature | Description |
| :--- | :--- |
| **CVE Explorer** | Search, filter and sort vulnerability records by publication, modification, local ingestion date, severity, CVSS and EPSS. |
| **Local vulnerability catalog** | Consult downloaded vulnerability records without requiring a constant Internet connection. |
| **Vulnerability intelligence** | Combine CVE information, severity metrics, known exploitation indicators and exploit probability estimates where available. |
| **AI Control Center** | AI-assisted analysis with multiple providers, configurable profiles and model selection. Optional AI features depend on provider availability and configuration. |
| **Command-line interface (CLI)** | Text-based tools for technical workflows and automation, complementing the graphical interface. |
| **Incremental updates** | Refresh the local catalog and intelligence datasets as new information becomes available. |
| **Flexible distribution** | Installer and portable editions for x64, x86 and ARM64. |

### Intelligence sources

| Source | Purpose |
| :--- | :--- |
| [NIST NVD](https://nvd.nist.gov/) | Vulnerability records, CVSS metrics and associated technical information. |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Catalog of vulnerabilities known to have been exploited in the wild. |
| [FIRST EPSS](https://www.first.org/epss/) | Estimated probability that a vulnerability will be exploited in the wild within the next 30 days. |
| [Microsoft Security Response Center](https://msrc.microsoft.com/) | Microsoft security advisories and vulnerability information. |

The initial NVD catalog validation for version 2.0.5 reported **433,082 CVE records** across **26 of 26 feeds**. This is a point-in-time NVD count, not a guarantee that every external source is complete or up to date. Data changes as feeds are updated.

### Technology

WinCVE is built using **.NET 10**, **WPF** and **SQLite**, combining a native Windows graphical interface with local data storage and command-line capabilities.

### Getting started

1. Select the package matching your Windows architecture.
2. Run the installer, or extract the portable ZIP to a writable folder and launch the application.
3. Open the CVE Explorer and search or filter the local vulnerability catalog.
4. Refresh the datasets when Internet access is available.
5. Optionally configure an AI provider for AI-assisted analysis.

An Internet connection is required for online catalog updates and remote AI services. Local catalog consultation does not require a continuous Internet connection. Remote AI providers may require an API key and may apply their own usage charges and data policies.

### Security and responsible use

WinCVE is an information and decision-support tool. The presence of a CVE in the catalog does not establish that a particular computer is vulnerable. CVSS severity, EPSS probability and CISA KEV status are complementary indicators, not interchangeable scores. Always validate findings against the actual software version, configuration and official vendor advisories. AI-generated output should be independently checked before taking remediation decisions.

This repository is the public distribution and documentation hub for WinCVE. The automatically generated GitHub source archives contain the repository files and are not the application distribution packages.

---

## Español

### ¿Qué es WinCVE?

WinCVE es una aplicación gratuita para Windows orientada a la consulta, exploración y análisis de vulnerabilidades de ciberseguridad publicadas. Reúne distintas fuentes de inteligencia en un mismo entorno, con un catálogo local integrado, un explorador gráfico de CVE, un centro de inteligencia artificial y herramientas de línea de comandos.

Está dirigida a responsables de informática, administradores de sistemas, profesionales de ciberseguridad, desarrolladores, investigadores, estudiantes y usuarios interesados en comprender y priorizar vulnerabilidades.

### Funcionalidades principales

| Funcionalidad | Descripción |
| :--- | :--- |
| **Explorador CVE** | Búsqueda, filtros y ordenación por fecha de publicación, modificación, incorporación local, gravedad, CVSS y EPSS. |
| **Catálogo local** | Consulta de vulnerabilidades descargadas sin necesidad de mantener una conexión permanente a Internet. |
| **Inteligencia de vulnerabilidades** | Información CVE, métricas de gravedad, indicadores de explotación conocida y estimaciones de probabilidad de explotación, cuando estén disponibles. |
| **Centro de Control de IA** | Análisis asistido por inteligencia artificial con múltiples proveedores, perfiles configurables y selección de modelos. Su uso es opcional. |
| **Modo texto y CLI** | Herramientas de línea de comandos para consultas, automatización y flujos de trabajo técnicos. |
| **Actualizaciones incrementales** | Actualización del catálogo y de las fuentes de inteligencia conforme se publica nueva información. |
| **Distribución para Windows** | Versiones instalables y portables para x64, x86 y ARM64. |

### Fuentes de inteligencia

| Fuente | ¿Qué aporta? |
| :--- | :--- |
| [NIST NVD](https://nvd.nist.gov/) | Registros de vulnerabilidades, métricas CVSS e información técnica asociada. |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Vulnerabilidades de las que existe evidencia de explotación real. |
| [FIRST EPSS](https://www.first.org/epss/) | Probabilidad estimada de explotación de una vulnerabilidad en los próximos 30 días. |
| [Microsoft Security Response Center](https://msrc.microsoft.com/) | Avisos de seguridad e información sobre vulnerabilidades de Microsoft. |

La validación inicial del catálogo NVD de la versión 2.0.5 registró **433.082 CVE y 26 de 26 feeds**. Es una cifra correspondiente a una instantánea del catálogo NVD; no certifica la integridad ni la actualización de todas las fuentes externas. Los datos evolucionan con cada actualización.

### CVE, CVSS, EPSS y KEV: cuatro conceptos complementarios

| Concepto | Pregunta que ayuda a responder |
| :--- | :--- |
| **CVE** | ¿Qué vulnerabilidad se ha identificado? |
| **CVSS** | ¿Cuál es su gravedad técnica? |
| **EPSS** | ¿Qué probabilidad estimada existe de que sea explotada en los próximos 30 días? |
| **KEV** | ¿Existe evidencia de explotación conocida recogida por CISA? |

WinCVE facilita la consulta de estos indicadores para apoyar la evaluación y priorización de vulnerabilidades. La decisión final debe tener en cuenta el inventario real, la exposición de los sistemas, las medidas de protección y el contexto de cada organización.

### Tecnología y primeros pasos

Desarrollado con **.NET 10, WPF y SQLite**, WinCVE combina una interfaz gráfica nativa de Windows, almacenamiento local y herramientas de línea de comandos.

1. Descarga el paquete correspondiente a la arquitectura de tu equipo.
2. Ejecuta el instalador o descomprime la edición portable en una carpeta con permisos de escritura y abre la aplicación.
3. Accede al explorador CVE y realiza búsquedas o aplica filtros sobre el catálogo.
4. Actualiza los datos cuando dispongas de conexión a Internet.
5. Si lo deseas, configura un proveedor de IA para ampliar las posibilidades de análisis.

La consulta del catálogo local puede realizarse sin conexión permanente. Las actualizaciones en línea y los servicios de IA remotos requieren Internet. Los proveedores externos pueden exigir una clave API, aplicar costes propios y establecer sus condiciones de tratamiento de datos.

### Uso responsable

WinCVE es una herramienta de información y apoyo a la toma de decisiones, no una garantía de seguridad. La existencia de un CVE en el catálogo no implica que un equipo concreto esté afectado. Verifica las versiones de software, configuraciones y avisos oficiales de los fabricantes. Contrasta también los resultados generados mediante inteligencia artificial antes de adoptar medidas de seguridad.

Este repositorio es el centro público de distribución y documentación de WinCVE. Los archivos `Source code` generados automáticamente por GitHub contienen los archivos del repositorio y no son los paquetes de instalación de la aplicación.

---

## Download integrity / Integridad de las descargas

GitHub displays SHA-256 digests for the uploaded release assets. Compare the published digest with the local file before running the installer or extracting the archive.

GitHub muestra los valores SHA-256 de los archivos publicados. Comprueba que coinciden con los de tu descarga antes de ejecutar el instalador o descomprimir el paquete.

```powershell
Get-FileHash -Algorithm SHA256 -Path ".\WinCVE-2.0.5-win-x64-con-catalogo-setup.exe"
```

Adapt the filename to your selected package. / Adapta el nombre al paquete descargado.

## License and distribution / Licencia y distribución

WinCVE is distributed free of charge. Free distribution does not imply that the application is open source. The application is subject to the license and terms accompanying the distributed package; third-party components and data remain subject to their respective terms.

WinCVE se distribuye gratuitamente. La distribución gratuita no implica que la aplicación sea de código abierto. La aplicación está sujeta a la licencia y condiciones que acompañan al paquete distribuido; los componentes y datos de terceros mantienen sus respectivas condiciones.

## Feedback and support / Sugerencias y soporte

Use [GitHub Issues](https://github.com/oscardelacuesta/WinCVE/issues) to report bugs, suggest improvements or discuss features. Include the application version, Windows architecture, a description of the problem and steps to reproduce it. Do not publish API keys, credentials or confidential information in public issues.

Utiliza [GitHub Issues](https://github.com/oscardelacuesta/WinCVE/issues) para comunicar errores, proponer mejoras o sugerir funcionalidades. Indica la versión, arquitectura de Windows, descripción del problema y pasos para reproducirlo. No publiques claves API, credenciales ni información confidencial.

---

<div align="center">

**Developed by Oscar de la Cuesta Campillo**  
**Palentino — Tecnología, desarrollo y ciberseguridad**

[Website / Web](https://www.palentino.es/) · [GitHub](https://github.com/oscardelacuesta) · [WinCVE Releases](https://github.com/oscardelacuesta/WinCVE/releases/latest)

If you find WinCVE useful, consider starring this repository.  
Si WinCVE te resulta útil, puedes apoyar el proyecto con una estrella en GitHub.

</div>
