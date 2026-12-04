
# Informe de revisión de calidad del Grupo 7

**Actividad:** Tarea 5 - Proyecto en GitHub y Artículo de Sustentación  
**Rol:** Revisor de Calidad  
**Repositorio:** 202037696_Grupo7  
**Revisor:** elpote1999-sys

## 1. Objetivo de la revisión

Verificar la organización, legibilidad y cumplimiento de
las convenciones de estilo PEP 8 en los módulos Python
integrados en el repositorio del Grupo 7.

## 2. Archivos revisados

### 2.1. control_presion_gas.py

Se realizó una inspección estática del código de control
de presión de gas.

**Aspectos positivos:**
- Indentación de cuatro espacios.
- Variables con nombres en snake_case.
- Uso adecuado de estructuras condicionales.
- Uso de break para detener el ciclo ante una condición crítica.

**Oportunidades de mejora:**
- Simplificar las condiciones de comparación de presión.
- Definir constantes para los límites de operación.
- Encapsular la lógica en una función.
- Revisar la secuencia de lecturas para comprobar que
  se evalúen todos los estados de operación.

### 2.2. mppt_phocos_registros.py

Se revisó el diccionario de configuración del controlador
solar Phocos MPPT.

**Aspectos positivos:**
- Estructura de diccionario anidado organizada.
- Claves consistentes para los registros.
- Uso correcto de valores booleanos.
- Identificadores y variables con nombres legibles.

**Oportunidades de mejora:**
- Dividir los comentarios extensos para facilitar
  la lectura y cumplir la recomendación de longitud
  de línea de PEP 8.
- Incorporar una descripción general del módulo.

## 3. Recomendaciones técnicas

1. Mantener cuatro espacios de indentación.
2. Utilizar nombres descriptivos en snake_case.
3. Evitar líneas de código excesivamente extensas.
4. Documentar las funciones y módulos.
5. Realizar pruebas funcionales después de cada ajuste.

## 4. Alcance de la revisión

Esta revisión corresponde a una inspección estática
del código fuente compartido en el repositorio.
Las recomendaciones identificadas deberán validarse
mediante pruebas de ejecución antes de considerarse
corregidas.

## 5. Conclusión

La revisión permitió identificar buenas prácticas
de organización y legibilidad en los módulos del proyecto.
También se establecieron oportunidades de mejora para
fortalecer la uniformidad del código y su mantenimiento,
de acuerdo con las recomendaciones de PEP 8.

## 6. Validación funcional del módulo de control de presión

Se realizaron tres pruebas en Google Colab utilizando
valores simulados para verificar las condiciones de
operación del algoritmo.

| Prueba | Presión inicial | Resultado |
|---|---:|---|
| Inyección y flujo normal | 0.0 bar | Finalizó en 2.60 bar |
| Apertura del escape | 5.0 bar | Disminuyó a 4.20 bar |
| Condición crítica | 6.0 bar | Detuvo el ciclo y activó la alerta |

**Análisis:** Las pruebas permitieron comprobar la
ejecución de las condiciones de inyección, flujo normal,
apertura del escape y detención por presión crítica.

## 7. Validación funcional del módulo MPPT

Se verificaron los tres registros del diccionario
Phocos MPPT y se realizaron pruebas con mediciones
simuladas.

| Registro | Valor probado | Resultado |
|---|---:|---|
| 0x10 | 120.0 | Dentro del límite |
| 0x11 | 65.0 | Supera el límite |
| 0x15 | 18.0 | Registro deshabilitado |
| 0x20 | 10.0 | Registro no encontrado |

**Análisis:** Se comprobó la consulta de registros,
la comparación con los límites establecidos y la
identificación de registros deshabilitados e inexistentes.

Como oportunidad de mejora se incorporó en la prueba
una comprobación de system_flag antes de validar
la medición.

## 8. Conclusión de las pruebas funcionales

Se realizaron siete casos de prueba distribuidos
entre los dos módulos del proyecto: tres para el
controlador de presión y cuatro para el módulo MPPT.

Los resultados observados coincidieron con los
comportamientos esperados en los escenarios simulados.
Estas pruebas aportan evidencia de la validación
funcional del código, aunque no representan una
certificación de seguridad de los equipos físicos.

## 9. Evidencias de ejecución

Las capturas obtenidas en Google Colab documentan
los resultados de las pruebas de control de presión
y del controlador solar MPPT.

Estas evidencias complementan la revisión estática
y las recomendaciones de calidad del código.

