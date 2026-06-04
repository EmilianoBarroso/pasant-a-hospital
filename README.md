# Página Web Básica en HTML

Este repositorio contiene el proyecto práctico desarrollado para cumplir con los requisitos mínimos de la entrega del módulo de HTML. El objetivo es estructurar un sitio web básico utilizando únicamente HTML puro, sentando las bases antes de la integración de estilos visuales.

---

## 🔗 Enlace al Repositorio

Para facilitar la navegación y revisión del código fuente, puedes acceder al repositorio oficial a través del siguiente enlace:

👉 https://github.com/EmilianoBarroso/pasant-a-hospital

---

## 🚀 Requisitos del Proyecto Cumplidos

El documento cumple estrictamente con la siguiente lista de verificación solicitada en la consigna:

*   **Estructura Completa**: Inclusión de las etiquetas fundamentales `<html>`, `<head>` y `<body>`.
*   **Título de la Página**: Configurado correctamente en la pestaña del navegador mediante `<title>`.
*   **Jerarquía de Encabezados**: Uso de etiquetas `<h1>` y `<h2>` para organizar las secciones.
*   **Texto Descriptivo**: Introducción y detalles del perfil usando párrafos `<p>`.
*   **Lista de Intereses**: Listado de habilidades implementado de forma limpia con una estructura no ordenada (`<ul>` y `<li>`).
*   **Contenido Multimedia**: Inclusión de una imagen de muestra a través de la etiqueta `<img>` con su respectivo texto alternativo (`alt`).
*   **Formulario de Contacto**: Bloque funcional `<form>` que recopila la información del usuario con validaciones básicas.

---

## 🛠️ Modificaciones Especiales e Implementación

Para asegurar la robustez del código y una mejor experiencia de entrega, se aplicaron dos mejoras clave:

1. **Validación de Datos en el Nombre**: Se configuró el atributo `pattern` en el campo de texto para que **solo acepte letras (mayúsculas, minúsculas, tildes, la letra ñ) y espacios**, bloqueando automáticamente el ingreso de números o caracteres especiales.
2. **Mensaje de Error Personalizado**: Se implementó el atributo `title` para que el navegador guíe al usuario de forma clara si intenta rellenar el campo con un formato incorrecto.

---

## 📋 Guía de Pasos Realizados para el Proyecto

A continuación, se detalla el flujo de trabajo técnico seguido para completar y subir esta entrega:

### Paso 1: Estructuración del Código HTML
Se creó el archivo `index.html` escribiendo el código limpio bajo el estándar HTML5 (`<!DOCTYPE html>`). Se estructuró el formulario asignando los tipos de entrada correctos (`type="text"` para nombre, `type="email"` para correo y un elemento `<textarea>` para el cuerpo del mensaje), asegurando que todos fueran campos obligatorios (`required`).

### Paso 2: Control de Versiones con Git y VS Code
En lugar de utilizar comandos manuales por terminal, se utilizó la herramienta nativa de **Control de Código Fuente** integrada en Visual Studio Code bajo el sistema operativo **Ubuntu**. 
* Se inicializó el repositorio localmente.
* Se prepararon los archivos (`index.html`) para el registro.
* Se realizó el primer *Commit* para congelar la versión estable del proyecto.

### Paso 3: Vinculación y Publicación en GitHub
Utilizando la extensión de sincronización visual de VS Code, se vinculó la cuenta personal de GitHub de forma segura. Se procedió a publicar la rama principal (`master`) configurando el repositorio como **Público** para garantizar que los evaluadores tengan acceso directo al código fuente.

### Paso 4: Preparación del Envío en Moodle
Dado que la plataforma de entrega está restringida únicamente a la subida de archivos físicos y carece de un cuadro de texto directo para URLs, se generó un documento de texto plano (`https://github.com/EmilianoBarroso/pasant-a-hospital`). Este archivo contiene el enlace directo a este repositorio de GitHub para complementar la entrega del archivo `index.html` adjunto.

