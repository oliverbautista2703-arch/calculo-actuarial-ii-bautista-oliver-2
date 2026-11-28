# Entrega — Cálculo Actuarial II

## Integrantes
- Itzel Patricia Flores Cruz
- Agregar los demás integrantes del equipo antes de entregar.

## Archivo principal
[Notebook de ejercicios 1–7](notebooks/Ejercicios_CA2.ipynb). Incluye cálculos, demostraciones, gráficas y análisis de los extractos mexicanos incluidos por el profesor. El bloque danés está preparado pero requiere la descarga original. No se han regenerado los extractos mexicanos a partir de las fuentes originales.

## Reproducción en Windows
Abrir PowerShell en la carpeta que contiene `DATOS.md` (escribir `powershell` en la barra de direcciones del Explorador y pulsar Enter). Ejecutar:

```powershell
py -m pip install -r requirements.txt
py -m actuarial.descargar
py notas/optimizacion_xl.py
py -m actuarial.problemas
py -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 notebooks/Ejercicios_CA2.ipynb
```

Si `py` no funciona, probar `python`. Si una descarga falla, seguir el camino manual de DATOS.md. Para el estudio completo adicional, `py -m actuarial`. Los resultados y gráficas originales de César se conservan y no se presentan como nuevas ejecuciones.

## Antes de subir
- Verificar las descargas y la ejecución del notebook; completar integrantes.
- Subir el contenido del repositorio, no el ZIP ni la carpeta `data/`, ni cachés o entornos virtuales. Si se usa la página de GitHub para subir archivos, excluir esas carpetas manualmente: `.gitignore` no filtra las cargas manuales.
- Conservar atribución y documentación originales. Compartir el enlace con el profesor según las instrucciones de entrega por equipo.

Fuente original: https://github.com/IvliCaesar/Actuarial_Sciences (commit del ZIP: 94678017485fb98a3c530658f5a6e9fedbf77286).
