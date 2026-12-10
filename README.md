# 📊 PROMETHEUS y GRAFANA

> 🚀 Guía práctica completa de monitorización de sistemas, métricas, pruebas de estrés, consultas PromQL, alertas por Gmail y monitorización de bases de datos MariaDB con **Prometheus** y **Grafana** en **Debian 13**.

---

## 🗺️ Índice del Repositorio

| # | Apartado | Descripción | Documento |
|:-:|---|---|:-:|
| **0** | 📖 **Introducción** | Arquitectura y funcionamiento conjunto de Prometheus, `node_exporter` y Grafana | [📄 0.md](0.md) |
| **1** | 🔥 **Instalación de Prometheus** | Instalación de `prometheus` y `prometheus-node-exporter` y verificación de *Targets* | [📄 1.md](1.md) |
| **2** | 📈 **Instalación de Grafana** | Dependencias, clave GPG, repositorio oficial y acceso web (`:3000`) | [📄 2.md](2.md) |
| **3** | 🔗 **Prometheus como Data Source** | Conexión en Grafana e importación del dashboard *Node Exporter Full* | [📄 3.md](3.md) |
| **4** | 🖥️ **Monitorización de varios servidores** | Nodos remotos (`paris` y `roma` en Proxmox) y validación con `promtool` | [📄 4.md](4.md) |
| **5** | ⚡ **Estresando al servidor** | Pruebas de carga de RAM, CPU, disco (`stress-ng`) y red (`iperf3`) | [📄 5.md](5.md) |
| **6** | 🔍 **Consultas personalizadas y paneles** | PromQL avanzado y resolución de la Práctica 06 | [📄 6.md](6.md) |
| **7** | 📧 **Alertas con Gmail** | Configuración SMTP, *Contact Point*, regla de RAM y plantilla dinámica | [📄 7.md](7.md) |
| **8** | 🗄️ **Monitorización de MariaDB** | `mariadb-server`, `prometheus-mysqld-exporter`, estrés con `mysqlslap` y *MySQL Overview* | [📄 8.md](8.md) |
| **9** | 🌐 **Monitorización de un servidor Web** | Página web en Apache2, `mod_status`, `prometheus-apache-exporter` y estrés con `ab` | [📄 9.md](9.md) |

---

## 🛠️ Entorno y Puertos Utilizados

| Servicio / Componente | Host / IP | Puerto | Función |
|---|---|:-:|---|
| 🔥 **Prometheus** | `172.26.2.57` (`debian13`) | `9090` | Recolección y almacenamiento de métricas (*TSDB*) |
| 📈 **Grafana** | `172.26.2.57` (`debian13`) | `3000` | Visualización en *dashboards* y gestión de alertas |
| 💻 **Node Exporter (local)** | `localhost` (`debian13`) | `9100` | Métricas del servidor de monitorización |
| 🖥️ **Node Exporter (`paris`)** | `172.26.2.107` (Proxmox) | `9100` | Métricas del nodo remoto `paris` |
| 🖥️ **Node Exporter (`roma`)** | `172.26.2.207` (Proxmox) | `9100` | Métricas del nodo remoto `roma` |
| 🗄️ **MariaDB** | `172.26.2.57` (`debian13`) | `3306` | Servidor de bases de datos relacional |
| 📡 **MySQLd Exporter** | `172.26.2.57` (`debian13`) | `9104` | Exportación de métricas de MariaDB hacia Prometheus |
| 🌐 **Apache2** | `172.26.2.57` (`debian13`) | `80` | Servidor web HTTP (`/var/www/html` y `/server-status`) |
| 📡 **Apache Exporter** | `172.26.2.57` (`debian13`) | `9117` | Exportación de métricas de Apache2 hacia Prometheus |

---

<div align="center">

**🐧 Sistema:** Debian 13 (Trixie) &nbsp;|&nbsp; **📊 Stack:** Prometheus + Grafana &nbsp;|&nbsp; **🎓 Módulo:** ASIR / Herramientas y técnicas DevOps

</div>
