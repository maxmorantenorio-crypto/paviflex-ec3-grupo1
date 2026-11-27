# Registro de pruebas – PaviFlex v2.0

Fecha: 27/11/2026 · Navegador: Chromium (automatizado con Playwright) · Archivo probado: `index.html` v2.0

Cada prueba carga la app real, ingresa los datos indicados y compara el resultado con lo esperado.

| ID | Prueba | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P01 | Caso base (Paso 1) | Calcula: TP11, SN3 = 4.218, Alt. A 19+25+15 cm, cumple | TP11; SN3 4.218; A 19+25+15 | Pasa |
| P02 | Escenario E2: CBR 21 % | SN3 = 4.429; ambas alternativas cumplen | SN3 4.429; márgenes 21.1 % / 5.1 % | Pasa |
| P03 | Sensibilidad S1: PCN 100 psi | Pasa a TP12; carpeta 22 cm | TP12; W18 16484533; h1 22 cm | Pasa |
| P04 | Sensibilidad S2: m = 1.25 | Mismo espesor (gobierna el mínimo de base); mayor margen | base 25 cm; margen A 39.4 % | Pasa |
| P05 | Campo vacío (Ta) | Bloquea el cálculo y marca el campo | Campo obligatorio. | Pasa |
| P06 | Periodo fuera de rango (n = 45 años) | Error de rango, no calcula | Valor fuera del rango admisible (5 a 30 años). | Pasa |
| P07 | Periodo poco usual (n = 15 años) | Calcula con aviso (MTC recomienda 10 o 20) | Aviso: el MTC recomienda 10 o 20 años. | Pasa |
| P08 | CBR de calicatas no numérico | Error de formato, no calcula | Ingrese valores numéricos entre 0 y 150 separados por comas. | Pasa |
| P09 | CBR de diseño 4 % (menor de 6 %) | Fuera de alcance: requiere mejoramiento | CBR de subrasante menor de 6 %: requiere mejoramiento o estabilización (fuera del alcance). | Pasa |
| P10 | IMDA negativo (camión C2 = −10) | Error en la tabla de vehículos | Camión C2: IMDA debe ser un entero ≥ 0 | Pasa |
| P11 | Carga imposible (60 t en eje tándem) | Error de carga imposible | Camión C3, eje 2: carga imposible | Pasa |
| P12 | Sobrecarga (tándem 20 t > 18 t legal) | Calcula con aviso de carga legal | Camión C3, eje 2: 20 t supera la carga legal de 18 t (TAN). | Pasa |
| P13 | Tránsito muy bajo (solo 2 ómnibus/día) | Fuera de alcance (W18 < 75 000 EE) | W18 29527; W18 menor de 75 000 EE: fuera del alcance del método (caminos de bajo volumen). | Pasa |
| P14 | Tránsito muy alto (factor 2.5) | TP15 con aviso de fuera de manual | TP15; W18 35835942 | Pasa |
| P15 | Correlación MTC con CBR 32.5 % | Aviso: correlación fuera de rango (CBR > 10 %) | La correlación del MTC (2555·CBR^0.64) está limitada a suelos finos con CBR ≤ 10 %: fuera de rango. | Pasa |
| P16 | m adoptado mayor que la tabla (m2 = 1.40, drenaje bueno) | Aviso en drenaje | m3 = 1.00. El m adoptado supera el máximo de la tabla para la condición elegida. | Pasa |
| P17 | Sin tope de E (como el ejemplo de clase) | a1 > 0.44 y carpeta igual o menor | a1 0.450; h1 19 cm | Pasa |
| P18 | Subbase con CBR 30 % (< 40 %) | Aviso de requisito MTC | La subbase debe tener CBR ≥ 40 % (MTC Cuadro 12.13). | Pasa |
| P19 | Selección de la alternativa B | Reporte y corte muestran 19 + 25 cm sin subbase | Alt. B | Pasa |
| P20 | Recuperación tras error (vuelve al caso base) | Vuelve a calcular sin residuos | calculado | Pasa |

**Resumen:** 20 de 20 pruebas pasan. Errores de consola: 0.

Nota: en la primera ejecución la prueba P13 se planteó con un factor de tránsito de 0.002, que la app rechaza por estar fuera del rango del campo (0.1 a 5). Se rehízo con un tránsito real bajo (2 ómnibus/día), que es el caso que se quería probar.
