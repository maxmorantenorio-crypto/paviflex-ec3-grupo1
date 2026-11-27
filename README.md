# PaviFlex · Diseño de pavimento flexible (EC3 Pavimentos – Grupo 1)

> **Prototipo académico.** No sustituye el juicio profesional ni una revisión de ingeniería.

Aplicación web para diseñar la sección de un **pavimento flexible nuevo** (carpeta asfáltica en caliente sobre base y subbase granulares) con el método **AASHTO 93 por capas** (clase S07), usando las fórmulas de tránsito, los rangos y los espesores mínimos del **Manual de Carreteras MTC 2014**. Muestra cada cálculo intermedio, valida los datos de entrada, compara escenarios y alternativas, y genera un reporte técnico en PDF.

- **Curso:** Pavimentos – Universidad Científica del Sur
- **Evaluación:** EC3 – Reto integrador (Grupo 1: pavimento flexible)
- **Caso de proyecto:** Av. Industrial, Lurín (Lima), tramo Av. Gasoducto – Av. Sumapacha. Suelos reales publicados; tránsito hipotético.
- **Versión:** v2.0 (congelada el 27/11/2026; registro de pruebas en `PRUEBAS.md`)

## Enlace público

**https://maxmorantenorio-crypto.github.io/paviflex-ec3-grupo1/**

Repositorio: https://github.com/maxmorantenorio-crypto/paviflex-ec3-grupo1

## Requisitos

- Un navegador web actual: Chrome, Edge o Firefox, en computadora o celular.
- **No** requiere instalación, internet (si se usa el archivo local), cuentas, claves API ni servicios externos. La tipografía (Barlow, licencia SIL OFL) va incrustada en el archivo.

## Ejecución

**Opción 1 – En línea:** abrir el enlace público.

**Opción 2 – Local (sin internet):**
1. Descargar el repositorio (botón verde *Code → Download ZIP*) y descomprimirlo.
2. Abrir `index.html` con doble clic.

## Ejemplo de uso (caso base)

1. Pestaña **1 Datos generales** → botón **Caso base (Paso 1)**.
2. Revisar las pestañas en orden (2 a 7). Los resultados se recalculan al cambiar cualquier dato.
3. Pestaña **Reporte** → **Imprimir / Guardar como PDF**.

Resultados esperados del caso base (deben coincidir con `validacion/PASO3.xlsx`):

| Resultado | Valor |
|---|---|
| W18 (solo pesados, 20 años) | 14 334 377 EE → TP11 |
| SN1 / SN2 / SN3 | 3.237 / 4.053 / 4.218 |
| a1 de la carpeta | 0.440 /pulg (E limitado a 450 000 psi) |
| Alternativa A (con subbase) | 19 cm carpeta + 25 cm base + 15 cm subbase · SN 5.361 · CUMPLE |
| Alternativa B (sin subbase) | 19 cm carpeta + 25 cm base · SN 4.653 · CUMPLE |

Para mostrar las validaciones: botón **Probar datos inválidos** (campos en rojo; la app no calcula hasta corregirlos).

## Estructura del repositorio

```
index.html                 Aplicación completa (HTML + CSS + JavaScript, un solo archivo)
README.md                  Este archivo
validacion/PASO3.xlsx      Caso de validación independiente (hoja de cálculo)
PRUEBAS.md                 Registro de 20 pruebas con datos válidos e inválidos
docs/MapaFlujo.pdf         Mapa de flujo de la aplicación
```

Dentro de `index.html`:

| Bloque | Contenido |
|---|---|
| Estilos (CSS) | Apariencia, vista para celular e impresión del reporte |
| Interfaz (HTML) | Pestañas de los módulos 1 a 7, Reporte y Acerca de |
| **Motor de cálculo** (entre `MOTOR-INICIO` y `MOTOR-FIN`) | Tablas normativas (`NORMAS`) y ecuaciones (`Motor`), sin interfaz. Cada función cita su fuente |
| Interfaz (JavaScript) | Formularios, validaciones, tablas, gráficos SVG y reporte |

## Método (resumen)

| Paso | Cálculo | Fuente |
|---|---|---|
| Tránsito | ESAL = IMDA·365·Fd·Fc·Fvp·Fp·Fca; Fca = ((1+r)^n − 1)/r; EE por eje (P/d)^e | MTC Cap. 6 (Cuadros 6.1, 6.2, 6.3, 6.13); S05 |
| Parámetros | R, ZR, Pi, Pt y espesores mínimos según el rango TP | MTC Cuadros 12.1, 12.6, 12.8, 12.10–12.12, 12.17 |
| Subrasante | CBR de diseño (MTC 4.3 g); Mr = 4326·ln(CBR) + 241 (CBR > 20 %) | S07 lám. 24 |
| Carpeta | f = v/2π; Ts = (−0.0093Ta² + 1.569Ta − 1.578)(−0.084 ln hs + 1.55); E de la curva de 1 Hz; a1 = 0.184·ln(E) − 1.9547 | S07 láms. 39–40; AASHTO p. II-18 |
| Diseño | log W18 = ZR·So + 9.36 log(SN+1) − 0.20 + log(ΔPSI/2.7)/[0.40 + 1094/(SN+1)^5.19] + 2.32 log Mr − 8.07; SN1, SN2, SN3 por capas; h1 = SN1/a1, h2 = (SN2 − SN1*)/(a2·m2), h3 = (SN3 − SN2*)/(a3·m3) | AASHTO 1993; S07 láms. 42–50 |

## Validación

- `validacion/PASO3.xlsx` resuelve el mismo caso de forma independiente (bisección y Newton en Excel) y compara contra el ejemplo de clase de la S07 (SN = 2.879 / 3.578 / 4.272) y los factores de la S05.
- La app reproduce el caso base y los escenarios E1, E2, S1 y S2 del Excel sin diferencias.

## Rango de uso y limitaciones

- 75 000 ≤ W18 ≤ 30 000 000 EE (TP0 a TP14; TP15 con advertencia) · CBR de subrasante ≥ 6 % · capas granulares no tratadas.
- Fuera de alcance: análisis mecanístico, método del Instituto del Asfalto, bases estabilizadas, sobrecapas y rehabilitación, costos detallados, mejoramiento de subrasante.
- Supuestos del caso: cargas máximas legales por eje; Fp = 1.00 (PCN 80 psi) en el caso base, con sensibilidad a presión real; módulo de la mezcla leído de una curva digitalizada; m = 1.00 (MTC).
- La vida estimada y la recomendación de mantenimiento son indicadores referenciales.

## Fuentes

1. AASHTO (1993). *Guide for Design of Pavement Structures*. Washington, D.C.
2. MTC (2014). *Manual de Carreteras: Suelos, Geología, Geotecnia y Pavimentos – Sección Suelos y Pavimentos*. R.D. N.° 10-2014-MTC/14.
3. Elescano Muñoz, C. (2025). *Estudio de tráfico para diseño de pavimentos* (S05) y *Diseño de pavimento flexible* (S07). Universidad Científica del Sur.
4. De La Cruz Vega, S. A. y Paredes Cahuana, G. A. (2021). Diseño de infraestructura vial con pavimento flexible para mejora de transitabilidad de la avenida Industrial, Lurín, Lima. *Memoria Investigaciones en Ingeniería*, 21, 108–114. https://doi.org/10.36561/ING.21.9
5. INEI (2021). *Perú: Anuario de Estadísticas Ambientales 2021* (fuente SENAMHI).

## Uso de inteligencia artificial

El código y la documentación se desarrollaron con apoyo de **Claude (Anthropic)**. Cada ecuación, factor y unidad fue contrastado por el grupo con las notas del curso, el Manual MTC 2014 y la Guía AASHTO 1993. El registro de prompts, decisiones y correcciones está en la bitácora de IA (hoja `Bitacora_IA` de `validacion/PASO3.xlsx`).

## Equipo

Grupo 1 – EC3 Pavimentos (5 integrantes). Completar nombres y el módulo que expone cada uno.

| Integrante | Responsabilidad |
|---|---|
| I1 – … | Datos generales y tránsito |
| I2 – … | Subrasante, materiales y drenaje |
| I3 – … | Diseño por capas y validación |
| I4 – … | Aplicación, mapa de flujo, bitácora y README |
| I5 – … | Escenarios, alternativas, desempeño, memoria y presentación |
