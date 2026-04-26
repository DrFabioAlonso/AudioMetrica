# AudioMetrica

AudioMetrica es una aplicación web diseñada específicamente para profesionales médicos y de la salud auditiva (Otorrinolaringólogos, Audiólogos, etc.). Su propósito principal es facilitar el registro, interpretación y comparación de datos audiométricos estándar introducidos de forma manual por el usuario.

## Características Principales

*   **Registro de Audiometrías:** Permite introducir de forma rápida y sencilla los umbrales auditivos por frecuencias para ambos oídos.
*   **Gestión de Pacientes/Sesiones:** Capacidad para guardar y cargar audiometrías anteriores para un acceso rápido.
*   **Comparación:** Herramienta integrada para comparar audiometrías (por ejemplo, una audiometría basal frente a una de seguimiento), facilitando la visualización de la evolución auditiva del paciente.
*   **Cálculos Automáticos:** Soporte para la interpretación y cálculo de los resultados estándar a partir de los datos introducidos.
*   **Interfaz Moderna y Accesible:** Diseño claro, profesional y preparado con un Modo Oscuro para mejorar la comodidad visual durante las consultas.

## Cómo Funciona

La aplicación se ejecuta íntegramente en el navegador web (Client-side), lo que significa que **no se envían datos a ningún servidor externo**, garantizando así la máxima privacidad y cumplimiento en el manejo de datos de salud a nivel local.

1.  **Introducción de Datos:** El profesional introduce los decibelios (dB) correspondientes a cada frecuencia testada durante la prueba de audiometría.
2.  **Análisis:** La aplicación procesa los datos para mostrar una interpretación visual o numérica.
3.  **Guardado/Carga:** Los datos pueden ser gestionados localmente en la sesión del navegador para revisarlos posteriormente o compararlos.

## Uso y Limitaciones (Disclaimer)

Esta aplicación es estrictamente una **herramienta de apoyo**. Los cálculos e interpretaciones proporcionados no sustituyen el criterio clínico de un profesional médico cualificado. El usuario final (el profesional) asume la responsabilidad total sobre el uso de los datos generados por esta aplicación para el diagnóstico o tratamiento. Por favor, consulte el archivo `DISCLAIMER.md` para más detalles.

## Despliegue

Al ser una aplicación basada en tecnologías web estándar (HTML, CSS, JS), su despliegue es inmediato. Basta con abrir el archivo `index.html` en cualquier navegador web moderno. 

## Licencia

Este proyecto está licenciado bajo la licencia **Apache License 2.0**.

```text
Copyright 2026

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
