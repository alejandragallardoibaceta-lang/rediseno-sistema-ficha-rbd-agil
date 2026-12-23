# Rediseño de Sistema Ficha y RBD Ágil

Prototipo navegable del rediseño de tres pantallas: inicio de sesión, inicio y mantenimiento, en escritorio (1440 × 900) y móvil (360 × 800), con el estado sin conexión y los estados vacíos.

> Es una propuesta de diseño con datos ficticios. No es un sitio oficial ni está conectado a ningún sistema. No escribas una contraseña real.

![Mantenimiento por SLEP, en escritorio](capturas/escritorio-mantenimiento-slep.png)

![Ingreso, inicio, sin conexión, mantenimiento, focos y registro, en móvil](capturas/movil.png)

![Registrar certificado, en un panel lateral](capturas/escritorio-registrar-certificado.png)

## Cómo verlo

Descarga la carpeta y abre `index.html` en el navegador. No hay que instalar nada.

La barra superior, marcada como «Demostración», permite cambiar la cuenta de ejemplo y pasar de escritorio a móvil. No es parte del producto.

| Cuenta de ejemplo | Herramienta | Qué hace |
| --- | --- | --- |
| Profesional DIEE | Sistema Ficha | Compara los SLEP y aprueba o rechaza solicitudes |
| Gestora SLEP | RBD Ágil | Registra certificados y solicita «No aplica» |
| Consultora externa | RBD Ágil | Completa sus visitas asignadas |
| Administrador | Sistema Ficha | Ve todos los módulos |

## Un recorrido para probar

1. Entra como gestora SLEP y abre Mantenimiento, pestaña «No aplica».
2. Envía una solicitud.
3. Cambia a la cuenta de la profesional DIEE y apruébala.
4. Vuelve a la gestora: la respuesta ya aparece.

Los cambios se borran al recargar la página.

## Decisiones principales

- **El rol define la vista.** Se reconoce al ingresar; nadie elige un perfil.
- **Primero, dónde actuar.** Mantenimiento nombra el caso más urgente y explica por qué.
- **«Sin carga» se distingue de «vencido».** Cuenta como vencido, pero pide otra acción.
- **Los 12 focos están a la vista**, con los mismos filtros en escritorio y móvil.
- **Más limpia, con los resúmenes a la vista.** Las cifras de vencido, por vencer y al día siguen arriba, con su barra. Los formularios se abren solo al pedirlos.
- **Avisos y usuario, siempre arriba**, también en el teléfono.
- **El estado no depende solo del color:** siempre lleva texto o número.

La idea principal, los fundamentos, el recorrido de cada persona y lo que falta confirmar están en el [PDF](docs/rediseno-sistema-ficha-y-rbd-agil.pdf).

## Archivos

| Archivo | Contenido |
| --- | --- |
| `index.html` | Las pantallas |
| `estilos.css` | Colores, letras y componentes |
| `prototipo.js` | Datos de ejemplo, filtros y navegación |
| `capturas/` | Imágenes de las pantallas |
| `docs/` | PDF con los cuatro recorridos en escritorio y móvil, los fundamentos y las decisiones |

## Accesibilidad

- El texto tiene un contraste de 4,5:1 o más, medido en las pantallas.
- En móvil, las zonas táctiles miden 44 px o más.
- Se puede usar con teclado y respeta la opción de reducir el movimiento.
- Falta probarlo con lectores de pantalla y con personas usuarias.

## Créditos

- Diseño y decisiones: Alejandra.
- Claude, la IA de Anthropic, se usó como herramienta para dibujar las pantallas, redactar y programar el prototipo según sus indicaciones. ChatGPT aportó versiones para comparar, y de ahí salieron algunas ideas y la base de los logos.
- Íconos: [Phosphor](https://phosphoricons.com), licencia MIT. Letras: Roboto y Montserrat, de uso libre.
- El logo de Educación Pública y el de ClaveÚnica pertenecen a sus instituciones. Los de Sistema Ficha y RBD Ágil son una propuesta.
