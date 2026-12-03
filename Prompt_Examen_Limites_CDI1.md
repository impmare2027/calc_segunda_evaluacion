# Prompt: Examen en línea «Noción de límite» (Cálculo Diferencial e Integral I, CCH Oriente)

## Archivos que adjunto

- **A.** `index.html`: segunda evaluación de Estadística y Probabilidad I. Es la **plantilla**: su motor, su estilo y su forma de operar se conservan.
- **B.** `Segundo_parcial_limites.pdf`: apuntes, apartado 1.13 «Noción de límite» (págs. 119-185). Es la **fuente de contenidos**: técnicas 1-10, límites infinitos, límites al infinito, funciones a trozos y continuidad, la propuesta de evaluación (reactivos G-S) y los ejercicios propuestos.

## Lo que necesito

Construye un examen en línea de **límites** para Cálculo Diferencial e Integral I (quinto semestre, CCH Oriente). Debe ser **un solo archivo `index.html`** que funcione igual que A. Cambia solo los contenidos.

Tiene **8 reactivos**, cada uno de un tipo distinto, para cubrir la variedad de límites de los apuntes. Las situaciones deben ser **distintas a los ejemplos resueltos de B, pero parecidas** (mismas técnicas, otros números).

## Qué se conserva de la plantilla A (no lo cambies)

1. **Registro:**
   - nombre completo;
   - número de cuenta de **9 dígitos** exactos;
   - grupo elegido de una lista (501-520 y 701-720);
   - **clave de acceso** con botón de ojito.
   Las claves se guardan como código: `CLAVE_ACCESO_COD`, `CLAVE_DOCENTE_COD`, calculadas con `hashClave` y la `SAL` propia de este examen.
2. **Recorrido en orden estricto.** Encabezado fijo con la barra de avance por bloques, el valor de cada reactivo en pantalla y la tabla de ponderación en el registro.
3. **Calificación al primer intento.** Solo suma lo que se acierta la primera vez. El alumno corrige para avanzar y siempre ve la respuesta correcta con su explicación. En las preguntas numéricas, después de 2 fallos se muestra el valor correcto.
4. **Retroalimentación por opción.** Cada opción incorrecta explica el error típico que la produce (signo de factores opuestos, ceros faltantes en Ruffini, ∞/∞ = 1, etc.). Cada reactivo trae una **pista** que no descuenta.
5. **Datos aleatorios con semilla.** Los reactivos de opción múltiple generan números nuevos en cada intento. La semilla se guarda en el intento, de modo que **«Continuar donde me quedé»** reconstruye exactamente las mismas preguntas.
6. **Guardado y límites:**
   - avance guardado en `localStorage` (caduca a las 12 h);
   - **2 intentos** por cuenta y dispositivo (`MAX_INTENTOS`);
   - panel docente con clave: +1 intento, borrar intentos, código de intento extra a distancia y generador de claves.
7. **Vigilancia de la pantalla:**
   - pantalla completa y bloqueo del botón «atrás»;
   - **2 advertencias** por salir de la pantalla y **−0.5 pts** por cada salida posterior (`AVISOS_SALIDA`, `PENALIZACION_SALIDA`);
   - salidas registradas en el campo `SAL=` del Detalle.
8. **Cierre:**
   - botón **📤 Enviar mi resultado a mi profesor** arriba de los resultados, con vínculo rellenado de Microsoft Forms y marcadores `TOK_NOMBRE … TOK_DETALLE`;
   - Resumen;
   - **Detalle** con código de verificación y verificador en el panel;
   - CSV de respaldo con BOM UTF-8;
   - repaso de cada reactivo.
9. **Funcionamiento técnico:** archivo autocontenido (HTML + CSS + JS nativo, sin bibliotecas ni internet salvo Forms). Debe funcionar en Chrome y Edge de Android, Safari de iPhone y escritorio, y mostrar un aviso visible si el visor no ejecuta JavaScript.

## Ajustes propios de este examen

- `EXAMEN = 'lim-v1'`, `SAL = 'CDI1·LIM·CCH-Ote'`, claves de `localStorage` propias (`cdi1_lim_*`) y título «Evaluación: noción de límite».
- Enlace del pie: `https://github.com/impmare2027/evaluacion_limites`.
- **Respuestas en fracción.** Las casillas numéricas aceptan decimales, coma decimal, el signo «−» tipográfico y **fracciones** como `-3/4`. Usa `inputmode="text"` para que el teclado del celular tenga la diagonal.
- **Notación matemática con HTML y CSS**, sin bibliotecas:
  - `lím` con el subíndice `x→a`;
  - fracciones apiladas;
  - raíces con barra superior;
  - exponentes con `<sup>`.
  Las tarjetas de clasificación también deben mostrar esta notación.

## Los 8 reactivos (orden fijo, 4 bloques, total 10 puntos)

| # | Bloque | Tipo | Contenido | Datos | Valor |
|---|---|---|---|---|---|
| R1 | 1 · Noción | Opción múltiple con gráfica SVG | Leer en la gráfica los límites laterales, f(a) y si el límite existe. Escenarios: hueco con punto suelto, salto, continua, hueco sin valor. | Aleatorios | 1.00 |
| R2 | 1 · Noción | Clasificación (arrastrar) | Llevar 6 límites a la técnica que conviene: sustitución directa, factorización, división sintética, racionalización, cambio de variable, dividir entre la mayor potencia. | Fijos | 1.00 |
| R3 | 2 · Caso 0/0 | Opción múltiple | Factorización. Variantes: trinomios, diferencia de cuadrados con factores opuestos, cubos, factor común. | Aleatorios | 1.25 |
| R4 | 2 · Caso 0/0 | Cálculo guiado (5 pasos) | División sintética: forma 0/0, coeficientes del cociente, residuo y valor del límite. | Fijos | 1.50 |
| R5 | 2 · Caso 0/0 | Opción múltiple | Racionalización con la raíz en el numerador o en el denominador. | Aleatorios | 1.25 |
| R6 | 3 · Infinito | Opción múltiple | Límites laterales de la forma k/0 (±∞) por análisis de signos y existencia del límite. | Aleatorios | 1.25 |
| R7 | 3 · Infinito | Opción múltiple | Límite al infinito ∞/∞ de un cociente de polinomios: grados iguales, menor y mayor. | Aleatorios | 1.25 |
| R8 | 4 · Continuidad | Cálculo guiado (5 pasos) | Función a trozos: límite por la izquierda, límite por la derecha, f(a), tipo de discontinuidad y valor de k que la hace continua. | Fijos | 1.50 |

## Convenciones matemáticas (iguales a las de B)

- Primero sustituir.
  - Si sale un número, es el límite.
  - Si sale k/0 con k ≠ 0, el límite **no existe** (±∞ según el lado).
  - Si sale 0/0, es una indeterminación y hay que transformar la expresión.
- El límite existe si y solo si los laterales existen, son números reales y son iguales.
- Factores opuestos: a − x = −(x − a).
- En Ruffini se usa c = valor al que tiende x y se escriben ceros en las potencias que faltan.
- Racionalización: multiplicar por el conjugado y dejar indicado el otro producto.
- ∞/∞:
  - grado de P menor que grado de Q → 0;
  - grados iguales → cociente de coeficientes principales;
  - grado de P mayor que grado de Q → no existe como número.
- Continuidad en a: f(a) existe, el límite existe y son iguales. Discontinuidad removible, de salto o infinita.
- Los resultados se dan como **fracción reducida** (o entero) y se aceptan en decimal.

## Verificación antes de entregar

1. Genera cada generador **1 000 veces** y comprueba:
   - 5 opciones distintas;
   - exactamente una correcta;
   - ningún `NaN`, `undefined` ni `Infinity` en el texto.
2. Recalcula con un programa independiente las respuestas de cada generador: sustituye x = a ± 10⁻⁶ para los 0/0, usa x = 10⁶ para ∞/∞ y revisa los signos para k/0. Comprueba también los datos fijos de R4 y R8.
3. Haz flujos completos en escritorio, Pixel 7 e iPhone 13:
   - clave correcta e incorrecta;
   - errores a propósito y calificación recalculada;
   - «Continuar» con las mismas preguntas;
   - salidas con advertencias y penalización;
   - límite de intentos y código extra;
   - CSV y vínculo de Forms;
   - verificador (Detalle válido y alterado);
   - sin errores en la consola.

## Entregables

1. **`index.html`** del examen.
2. **Instructivo** (alumno + profesor), con el mismo formato que el de la segunda evaluación de Estadística:
   - pasos del alumno y reglas;
   - tabla de reactivos y valores;
   - cómo se califica;
   - clave, intentos y vigilancia;
   - publicar en GitHub Pages;
   - conectar Microsoft Forms;
   - revisar resultados (Resumen, Detalle, verificador, CSV);
   - ajustes y límites conocidos.

   No escribas las claves en el instructivo.
3. **Un resumen breve:**
   - tabla de reactivos;
   - qué ejercicios de B inspiraron cada uno;
   - resultados de la verificación;
   - desviaciones de este prompt.
