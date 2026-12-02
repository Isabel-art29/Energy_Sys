# ⚡ Energy_Sys v2.0

**Auditoría exacta de facturas eléctricas, monitorización PVPC en tiempo real (REE / ESIOS) y comparador multi-tarifa para España (Peaje 2.0TD).**

![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)
![Peaje](https://img.shields.io/badge/Peaje-2.0TD%20Espa%C3%B1a-0f766e?style=flat-square)
![Privacidad](https://img.shields.io/badge/Datos-100%25%20Local%20y%20Privado-10b981?style=flat-square)
![Versión](https://img.shields.io/badge/Versi%C3%B3n-2.0-38bdf8?style=flat-square)

---

## 📥 Descarga Directa (Windows)

👉 **[Descargar Energy_Sys v2.0 para Windows (`Energy_Sys.zip`)](../../releases/latest)**

📄 **[Ver Guía de Usuario Completa (PDF)](./Guia_Usuario_Energy_SyS.pdf)**

> **Sin requisitos previos:** no necesitas tener Python instalado. Incluye asistente visual de instalación para Windows 10 y Windows 11.

---

## ✨ ¿Qué puedes hacer con Energy_Sys?

* **📊 Monitor PVPC en tiempo real (REE / ESIOS):** Consulta los precios horarios oficiales de hoy y mañana, identifica el semáforo de tramos (**Punta / Llano / Valle**) y recibe recomendaciones de las horas más baratas para tus electrodomésticos o recarga de vehículo eléctrico.
* **🧾 Auditoría exacta de tu factura (Peaje 2.0TD):** Importa el archivo horario **CSV o Excel (.xlsx)** de tu distribuidora (i-DE, e-distribución, UFD, E-REDES, Datadis…) o introduce los kWh manualmente. Calcula al céntimo potencia `P1`/`P3` (`€/kW·año` o `€/kW·día`), energía por tramos con festivos nacionales, autoconsumo solar con compensación de excedentes, bono social, IEE, alquiler de contador e IVA/IGIC.
* **🕒 Gráficos interactivos de consumo y hábitos:**
  * **Vista `DÍA A DÍA`:** Consumo diario de todo el periodo por tramos con línea de media diaria (haz clic en cualquier barra para abrir ese día).
  * **Vista `DETALLE POR DÍA`:** Selecciona cualquier fecha (desplegable, flechas `◀ ▶` o acceso rápido `★ Pico`) para analizar sus **24 horas** frente a la **curva de media horaria del periodo** y su coste diario en euros.
  * **Reparto económico (Donut):** Coste total de energía y desglose por tramos en `€`, `kWh` y `%`.
* **🤖 Reconstrucción de huecos con IA + Clima:** Si el fichero de tu distribuidora tiene horas vacías, el modelo predictivo las reconstruye cruzando tu historial con temperatura y radiación solar real (*Open-Meteo*).
* **⚖️ Comparador Multi-Tarifa «Cara a Cara» (Mensual y Anual):** Simula tus consumos reales frente a otras tarifas del mercado libre o PVPC, con ranking por ahorro neto real y desglose mes a mes.
* **📄 Informes ejecutivos en PDF:** Exporta auditorías de factura y comparativas tarifarias listas para guardar o imprimir.

---

## 🛠️ Instalación en 3 pasos (Windows 10 / 11)

1. Descarga **`Energy_Sys.zip`** desde la sección **[Releases](../../releases/latest)**.
2. Haz clic derecho sobre `Energy_Sys.zip` → **Extraer todo...** *(no lo ejecutes desde dentro del ZIP sin descomprimir)*.
3. Abre la carpeta extraída `Energy_Sys` y haz doble clic en **`Instalar_Energy_Sys.exe`**.

El asistente instalará la aplicación en tu carpeta de usuario (`%LOCALAPPDATA%\Programs\Energy_Sys`) y creará un acceso directo con el icono oficial en tu **Escritorio** y **Menú Inicio**.

---

## 🔒 Privacidad

* **100 % local y privada:** tus facturas, consumos horarios, contratos y tarifas se guardan únicamente en tu propio ordenador (SQLite local). **Ningún dato personal se envía a servidores externos.**
* La aplicación solo accede a Internet para consultar precios públicos oficiales de **REE (ESIOS)** y datos meteorológicos públicos de **Open-Meteo**.

---

## 💬 Feedback y Sugerencias

¿Has probado Energy_Sys y tienes alguna sugerencia, duda o has detectado un fallo?
👉 **[Abrir un comentario / Issue aquí](../../issues/new)**

---

## 📜 Licencia

© 2026 Energy_Sys. **Todos los derechos reservados.**
Se autoriza la descarga y el uso gratuito de esta aplicación para fines personales y no comerciales. No está permitida la redistribución modificada, ingeniería inversa ni el uso comercial sin autorización expresa del autor.
