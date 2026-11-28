# Acceso a datos · Persistencia en ficheros

Esta sección acompaña al módulo *Acceso a Datos* de 2.º DAM. Los apuntes de clase están en la Moodle del curso (son del profesor, no de esta web). Aquí no se repiten: se indica **dónde estudiar cada apartado** en las unidades de la web de Kotlin, se añade lo que faltaba (**ficheros log**) y hay un **simulador de examen tipo test**.

## Dónde estudiar cada apartado de los apuntes

| Apuntes de la Moodle | Dónde estudiarlo (web de Kotlin) |
|---|---|
| Persistencia, ficheros binarios y de texto | [7.B Archivos y carpetas](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-archivos/) y [7.C Ficheros de texto](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-texto/) |
| Entrada y salida estándar (`readln`, `readlnOrNull`, `toIntOrNull`) | [7.A Consola](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-consola/) |
| Sistema de ficheros: `Path` | [7.B Archivos y carpetas](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-archivos/) y [7.E Path, bytes y bloques](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-path/) |
| Excepciones (jerarquía de `java.nio.file`, `catch` en orden, `finally`) | [2.3 Excepciones](https://apuntes-dam.github.io/kotlin-apuntes/u02/02-excepciones/) y [7.E](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-path/) |
| Ficheros binarios y bloques de bytes | [7.E Path, bytes y bloques](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-path/) |
| Ficheros de texto y bloques de caracteres | [7.C Ficheros de texto](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-texto/) y [7.E](https://apuntes-dam.github.io/kotlin-apuntes/u07/t-path/) |
| Ficheros log (SLF4J, Logback, kotlin-logging) | [Ficheros log](logs.md), página de esta sección |

## Si tu próximo examen es el de 1.PD-B

Hay una página con [qué es probable que entre](prediccion.md): está hecha leyendo los apuntes reales de 1.PD-B y las soluciones oficiales de los ejercicios 14, 15 y 16 de la Moodle, no son preguntas inventadas.

## Simulador de examen

El [simulador](simulador.md) es **tipo test**: preguntas de teoría y «qué muestra este programa» en Kotlin (la opción correcta es la salida real de ejecutarlo). Cubre: persistencia, entrada y salida estándar, `Path`, excepciones, ficheros binarios, ficheros de texto y ficheros log.

!!! warning "No es el examen real"
    Es un banco de práctica hecho a partir de los apuntes. Si tu examen es a mano, practica también escribiendo las respuestas en papel.
