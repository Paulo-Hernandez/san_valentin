# Propuesta de San Valentin - Proyecto Moni

Este proyecto consiste en una página web interactiva desarrollada para realizar una propuesta de San Valentín. Utiliza una interfaz minimalista y dinámica con elementos visuales programados en JavaScript para mejorar la experiencia del usuario.

## Descripción Técnica

El sitio presenta una tarjeta central con una pregunta interactiva. La lógica del sistema está diseñada para guiar al usuario hacia una respuesta positiva mediante el uso de eventos de puntero y animaciones en tiempo real.

## Características Principales

* Interfaz Estética: Implementación de tipografías legibles y un diseño limpio basado en CSS.
* Fondo Animado: Sistema de partículas que genera elementos flotantes de forma aleatoria mediante manipulación del DOM.
* Botón Dinámico: El control negativo posee una función de desplazamiento automático basada en coordenadas aleatorias, impidiendo su selección y garantizando el flujo deseado de la aplicación.
* Confirmación de Evento: Al activarse la respuesta positiva, el sistema ejecuta una función de limpieza de pantalla y activa un generador de partículas de celebración.

## Tecnologías Utilizadas

* HTML5: Estructuración de la semántica y contenedores del sitio.
* CSS3: Definición de estilos, transiciones de estado y animaciones mediante keyframes.
* JavaScript: Motor de interactividad, cálculo de posiciones dinámicas y control de animaciones de éxito.

## Instrucciones de Ejecución

1. Clonar o descargar el archivo moni.html.
2. Ejecutar el archivo en cualquier navegador web.
3. El proyecto es autónomo y no requiere de dependencias externas o servidores para su funcionamiento básico.

## Personalización

Para modificar los destinatarios o los mensajes de éxito, se deben editar las etiquetas de texto dentro de la división con clase "card" y la sección "success-message" en el código fuente.
