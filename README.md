# Análisis Retail en Argentina  
### *Sistema automatizado de scraping, monitoreo y análisis de precios en supermercados argentinos*

---

## Vista general del sistema

<img width="1223" height="799" alt="image" src="https://github.com/user-attachments/assets/34d189fa-15df-43e3-9aaa-04e337d94ffa" />

<img width="884" height="355" alt="image" src="https://github.com/user-attachments/assets/408bd76a-1e48-44ab-a3b1-9575d4587cb2" />

<img width="901" height="538" alt="image" src="https://github.com/user-attachments/assets/6c931446-998d-4d7e-a902-d06939c8cf07" />

<img width="904" height="569" alt="image" src="https://github.com/user-attachments/assets/f1d815ce-cc03-4a37-a916-4106f3e6a60a" />

<img width="874" height="414" alt="image" src="https://github.com/user-attachments/assets/d78eb34a-8723-4d15-a963-a88e437e0af2" />

---

#  Análisis Retail en Argentina

Este proyecto implementa una **plataforma completa, robusta y escalable** para el monitoreo diario de precios en supermercados argentinos.  
A través de scrapers especializados, se recolectan datos de múltiples tiendas online —incluyendo **VTEX, Coto, Jumbo, Carrefour, Disco, La Anónima, DAR en tu Casa, Pingüino, Atomo**, entre otras— construyendo una base histórica ideal para análisis económico, de pricing y competencia.

Es un sistema pensado para **alta disponibilidad**, ingestión estandarizada y un foco profundo en calidad de datos.

---

##  Características principales

### Scraping automático diario
- Lectura de miles de productos por tienda.  
- Extracción de precios, categorías, imágenes, EAN, SKU, descripción, ofertas.  
- Manejo automático de errores, reintentos, user-agents y proxys.  
- Scrapers preparados para correr 24/7 vía *cron jobs* o VPS.

### Ingesta estandarizada en MySQL
Basado en tu arquitectura de helpers:

- `upsert_tienda()`  
- `find_or_create_producto()`  
- `upsert_producto_tienda()`  
- `insert_historico()`

Con claves naturales como:
- **EAN**, **SKU**, **record_id**  
- Precios almacenados como **VARCHAR** para evitar problemas con formatos diferentes.

Incluye:
- Limpieza y normalización de texto  
- Recortes automáticos para columnas VARCHAR  
- Parseo inteligente de precios ARS  
- Asociación producto ↔ tienda  
- Registro histórico de precios por día

---

## Análisis económico y visualización

Con la base histórica es posible construir:

- Comparadores de supermercados  
- Seguimiento de la inflación real  
- Evolución de precios por categoría, marca o producto  
- Dashboards en Power BI / Grafana / Streamlit  
- Detección de aumentos, rebajas y outliers  
- Estudios de estacionalidad y competencia  

Las imágenes anteriores ilustran el funcionamiento real del sistema.

---


###  Componentes

1. **Scrapers por tienda**  
   - Motores: VTEX, HTML simple, Selenium, APIs JSON.  
   - Concurrencia opcional.  
   - Anti-bloqueos con proxies, headers rotativos y reintentos.

2. **Normalización**  
   - Limpieza de strings, SKU, EAN.  
   - Corrección de formatos de precio.  
   - Prevención de duplicados inter-tienda.

3. **Ingesta ETL**  
   Guía estándar:
   - Registrar tienda  
   - Buscar/crear producto  
   - Upsert producto_tienda por SKU / record_id  
   - Insertar histórico con timestamp  

4. **Exportación**  
   CSV, Excel y JSON para analistas.

---

##  Impacto y utilidad

Este sistema permite:

- Medir inflación de manera independiente  
- Comparar precios entre cadenas en tiempo real  
- Monitorear aumentos diarios o semanales  
- Estudiar competencia entre supermercados  
- Generar reportes de pricing para empresas  
- Realizar análisis económicos y sectoriales  

Ideal para **Data Scientists, Economistas, Equipos de Pricing, Investigadores y Retailers**.

---

## Tecnologías utilizadas

- Python  
  - Requests  
  - BeautifulSoup  
  - Selenium  
  - Pandas / NumPy  
  - ThreadPoolExecutor  
- MySQL  
- Cron / VPS Linux  
- Power BI, Grafana, Streamlit  

---

##  Estado del proyecto

Actualmente:

- Monitorea múltiples cadenas en Argentina  
- Genera series temporales completas de precios  
- Carga datos diariamente  
- Permite agregar nuevas tiendas muy rápido  

Próximos pasos:

- Módulo de alertas  
- API pública  
- Dashboard web propio  
- Nuevas cadenas de retail  

---

##  Licencia

Proyecto disponible para fines educativos y analíticos.  
Para usos comerciales, consultar primero.






