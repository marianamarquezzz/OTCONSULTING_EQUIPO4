# OT Consulting | Reto de soporte analítico

Repositorio académico del equipo 4 para el análisis de recursos humanos, asignaciones, proyectos y costos de OT Consulting. Trabajamos con datos de prueba (*dummy*).

## Organización

```text
OTCONSULTING_EQUIPO4/
├── datos/
│   ├── originales/            # 8 catálogos y fuentes originales
│   └── procesados/            # Resultados y archivo consolidado
├── notebooks/
│   ├── AVANCE3 (2).ipynb      # Exploración
│   └── SueldoNetoTotal.ipynb  # Cálculos salariales
├── entregas/
│   ├── etapa_01/
│   ├── etapa_02/
│   ├── etapa_03/
│   └── etapa_04/
├── .gitignore
├── requirements.txt
└── README.md
```

## Documentación del reto

[Ver entregas por etapa](entregas/README.md).

## Cómo ejecutar los notebooks

1. Abrir este repositorio en VS Code con Python/Jupyter.
2. Instalar dependencias: `pip install -r requirements.txt`.
3. Ejecutar las celdas de los notebooks en orden. Los Excel se leen de `datos/originales/`, y el notebook salarial guarda su resultado en `datos/procesados/`.

Los notebooks están adaptados para ejecutarse tanto desde la raíz como desde `notebooks/`.

## Criterios del proyecto

- No inventar datos faltantes. Conservar y señalar fechas, puestos, habilidades y otros atributos no confirmados.
- Las asignaciones de colaboradores a proyectos son la unidad principal del modelo dimensional propuesto.
- Para costos, el equipo usa como referencia 176 horas mensuales y un 20 % de carga administrativa; validar la base salarial antes de utilizar los resultados en decisiones reales.
- Todavía faltan datos de horas asignadas e ingresos o tarifas para estimar rentabilidad de proyectos de manera confiable.
- Mantener privados los datos de personal y no subir credenciales, archivos con contraseñas o respaldos sensibles.

## Colaboración

Subir los documentos finales a la carpeta correspondiente dentro de `entregas/` y los nuevos programas a `notebooks/`. Usar ramas y revisión de cambios cuando se trabaje en equipo.
