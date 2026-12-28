# PresupuestoIA — propuesta de rediseño Kyvora

## Objetivo
Prototipo interactivo para revisar una nueva experiencia de PresupuestoIA en escritorio y móvil. Se orienta al mercado argentino y busca mejorar legibilidad, navegación, jerarquía visual y flujo de creación de presupuestos.

## Qué incluye esta versión
- Interfaz responsive con navegación lateral en escritorio y menú desplegable en móvil.
- Dashboard con indicadores y actividad ilustrativa.
- Listado de presupuestos con búsqueda y filtro por estado.
- Creación de presupuestos con múltiples conceptos, cantidades y precios.
- Cálculo de subtotal, impuesto configurable y total.
- Moneda predeterminada ARS y selector de ARS, USD, EUR, MXN, CLP, UYU y BRL.
- Vista de clientes derivada de presupuestos de ejemplo.
- Configuración ilustrativa de datos de empresa, CUIT, contacto, dirección y tasa de impuesto.
- Vista conceptual de planes Free y Pro.
- Vista imprimible de presupuesto desde el navegador, que permite guardar como PDF usando la función de impresión del dispositivo.
- Estados, validaciones, mensajes y accesibilidad básica de teclado.

## Funcionalidades que NO están conectadas
Este repositorio es un prototipo de experiencia. No se conecta a la aplicación original ni a sus servicios.
- Sin autenticación ni base de datos.
- Sin persistencia: los cambios de presupuestos y configuración se pierden al recargar.
- Sin llamadas reales a IA. La función IA se representa como una capacidad de producto, no como una integración operativa.
- Sin integración de pagos ni suscripciones.
- Sin almacenamiento remoto de logotipos.
- El PDF se genera mediante impresión del navegador a partir de datos de demostración; no replica ni reemplaza el generador PDF de la aplicación original.
- Los ejemplos, clientes, métricas, estados y precios son ficticios.

## Consideraciones fiscales
La moneda inicial es ARS. La tasa de impuesto comienza en 0 y es configurable únicamente para demostrar la interfaz. No se incorporan reglas fiscales automáticas ni se presupone el tratamiento impositivo de una empresa argentina. El propietario debe definir y validar cualquier cálculo fiscal aplicable.

## Cómo revisar
1. Abrir `index.html` en un navegador moderno o desplegar el repositorio como sitio estático.
2. En escritorio, probar la navegación lateral. En móvil, abrir el menú con el botón superior.
3. Abrir «Presupuestos» y probar búsqueda y filtro de estado.
4. Abrir «Nuevo presupuesto», cambiar moneda, añadir o quitar conceptos, editar cantidades y precios y guardar.
5. Abrir «Mi empresa» para modificar datos y la tasa ilustrativa.
6. Abrir «Plan y suscripción» para revisar cómo se presentarían las prestaciones.
7. En el listado, usar «Ver» para abrir una vista imprimible y probar «Guardar como PDF» desde el navegador.

## Alcance de la siguiente etapa
Antes de implementar en el producto real, se requiere revisar el repositorio y la arquitectura originales, confirmar las reglas fiscales/monetarias del negocio y mapear cada pantalla con sus servicios existentes. La implementación debe realizarse en una rama de trabajo, con pruebas de regresión, manteniendo IA Pro, carga de logotipo/datos por plan, conceptos múltiples, generación PDF, autenticación y suscripciones sin alterar datos ni infraestructura sin autorización.
