# Pipeline de Análisis — Heart Disease Dataset

Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.

## Autor

Richard Jesus Guillen Dugarte
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science

## Instalación

```
pip install ucimlrepo pandas matplotlib seaborn
```

## Ejecución

Abrir y ejecutar el notebook main.ipynb en orden.
Los datos se descargan automáticamente en la primera celda.

## Estructura del proyecto

    data/           Datos generados por el notebook (ignorados por Git)
    outputs/        Figuras y resúmenes generados (ignorados por Git)
    main.ipynb      Notebook principal del pipeline
    README.md       Descripción del proyecto
    .gitignore      Archivos excluidos del control de versiones

## Historial de la Fase 1
70a7aee (HEAD -> master) feat: analisis exploratorio con tres visualizaciones
c9e2d20 feat: limpieza de valores invalidos y duplicados
9712cfd feat: inspeccion inicial del dataset
14e6ba2 feat: cargar dataset cardiovascular desde UCI
cea456b chore: agregar notebook principal del pipeline
39d3a8e chore: inicializar estructura del proyecto


## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.

## Decisiones del historial

En la Fase 2 se usó `git reset HEAD~1` para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.

Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.

- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto

*   d88686a (HEAD -> master) merge: integrar visualizaciones y estadisticas en main
|\  
| * 6a05f73 (feature/estadisticas) docs: registrar cambio en README rama estadisticas
| * 5b6a102 feat: agregar resumen estadistico por grupo de edad
* | 7220df6 (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
* | ff4220a feat: agregar boxplot de colesterol por condicion
|/  
* 304753d docs: documentar correccion de historial en README
* 3dcbf67 docs: agregar resultado clave del EDA en README
* 0c70d96 docs: registrar historial de fase 1 en README
* 70a7aee feat: analisis exploratorio con tres visualizaciones
* c9e2d20 feat: limpieza de valores invalidos y duplicados
* 9712cfd feat: inspeccion inicial del dataset
* 14e6ba2 feat: cargar dataset cardiovascular desde UCI
* cea456b chore: agregar notebook principal del pipeline
* 39d3a8e chore: inicializar estructura del proyecto
