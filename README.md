# Scrawl

**App de notas manuscritas para Windows, pensada para estudiar con lápiz.**

Escribís a mano, anotás tus PDFs y organizás las materias en un solo lugar. Es una app nativa: el editor y la tinta no dependen de una interfaz web.

> **Estado:** versión 1 terminada y en uso diario personal. Todavía no está disponible para descargar.

![Hoja cuadriculada de Scrawl con una fórmula escrita a mano y la barra de herramientas](capturas/escritura.png)

## Por qué existe

Estudio Ingeniería en Inteligencia Artificial y tomo apuntes a mano, con bastante matemática. Quería una app para Windows que cumpliera dos cosas antes que cualquier otra: **escribir con fluidez** y **no perder ni un trazo**.

## Qué hace

**Escribir**
- Lapicera, lápiz, resaltador y borrador, con grosor y sensibilidad a la presión ajustables.
- Lazo para seleccionar, mover y editar lo escrito.
- Formas que se enderezan al dibujarlas y mantener el lápiz quieto.

**Estudiar**
- Importa PDFs para escribir encima y los exporta con las anotaciones.
- Combina en un cuaderno hojas propias, páginas de PDF, imágenes, texto y código.
- Inserta gráficos de funciones en la hoja.
- Busca en la escritura a mano y en el texto de los PDFs.

**Organizar**
- Carpetas, cuadernos, favoritos y archivo por semestre.
- Pestañas y varias ventanas.
- Modo claro y oscuro, en español e inglés.

## Capturas

| Cuaderno nuevo | Gráfico de funciones |
|---|---|
| ![Ventana para crear un cuaderno, con tamaño, color y tipo de papel](capturas/cuaderno-nuevo.png) | ![Ventana para insertar el gráfico de una función](capturas/insertar-grafico.png) |

## Desafíos

- **Guardado confiable.** Cada trazo se guarda al levantar el lápiz. Se puso a prueba cortando la app a la fuerza mientras escribía y revisando después el archivo.
- **Escritura natural.** Convivir con lápiz, dedo y palma en la misma pantalla obliga a distinguir bien qué quiso hacer la persona.

## Tecnologías

C# · .NET 10 · WinUI 3 · Windows App SDK · SQLite

## Mi rol

Scrawl está desarrollada con asistencia de IA. Yo defino el producto, los requisitos y el diseño, tomo las decisiones, pruebo cada versión con el lápiz y reporto los errores. El código lo escribe un agente de IA bajo mi dirección.

## Código y contacto

El código es privado. Este repositorio es solo una presentación del proyecto.

¿Te interesa o querés probarla cuando esté disponible? Escribime por [LinkedIn](https://www.linkedin.com/in/emanuel-lincic-06805a276).

© 2026 Emanuel Lincic. Todos los derechos reservados.
