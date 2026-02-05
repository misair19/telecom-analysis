## Identificación de Operadores Ineficaces – Telecomunicaciones

### Descripción del proyecto
Este proyecto analiza datos operativos del servicio de telefonía virtual con el objetivo de identificar operadores con bajo desempeño que impactan negativamente la calidad del servicio.

El análisis se centra en métricas clave de eficiencia operativa, como llamadas entrantes perdidas y tiempos de espera, y utiliza técnicas de análisis exploratorio y pruebas estadísticas para respaldar los hallazgos.

### Objetivos
- Realizar un análisis exploratorio de datos (EDA).
- Identificar operadores ineficientes a partir de métricas operativas clave.
- Evaluar diferencias estadísticamente significativas entre operadores eficientes e ineficientes.
- Proponer un criterio robusto de clasificación de ineficiencia.

### Datasets
- telecom_dataset_us.csv: registros de llamadas (dirección, duración, operador, llamadas perdidas).
- telecom_clients_us.csv: información de clientes y planes tarifarios.

### Principales resultados
- Se identificaron 50 operadores globalmente ineficientes con alto impacto en la calidad del servicio.
- Estos operadores concentran:
  - 37.8% de las llamadas entrantes perdidas.
  - 27.1% del tiempo total de espera.
- Las diferencias entre operadores eficientes e ineficientes son estadísticamente significativas.

### Tecnologías utilizadas
- Python
- Pandas
- Matplotlib / Seaborn
- SciPy

### Conclusión
El análisis permite identificar de forma objetiva un grupo reducido de operadores que genera ineficiencia operativa, proporcionando una base sólida para acciones correctivas y mejora continua del servicio.

### Resumen ejecutivo 

[Ver reporte de resultados](/Telecom-op-efficiency/reports/telecom-results.pdf)
