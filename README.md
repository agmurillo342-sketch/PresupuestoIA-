# PresupuestoIA — propuesta de rediseño Kyvora

## Estado
Demo visual interactiva, independiente y sin conexión a base de datos. Está pensada para revisión del propietario; no sustituye ni modifica su producto original.

## Qué se corrigió
- Se corrigió un error de sintaxis JavaScript que impedía ejecutar el script principal y, por tanto, dejaba la interfaz sin renderizar ni responder.
- Se validó nuevamente la sintaxis del JavaScript incrustado: **correcta**.
- Se mantiene una interfaz responsive con navegación lateral y menú móvil.
- Se conservan los módulos demostrativos: resumen, presupuestos, creación de presupuesto, clientes y configuración.

## Funciones disponibles en la demo
- Navegación entre módulos.
- Búsqueda de presupuestos por cliente, folio o descripción.
- Formulario de creación con conceptos editables.
- Cálculo de subtotal, IVA de ejemplo (16 %) y total.
- Agregar y eliminar conceptos.
- Validación del nombre del cliente.
- Registro temporal del presupuesto en memoria para demostrar el flujo.
- Mensajes de confirmación y menú móvil.

## Datos y límites
- No existe conexión a Supabase, Firebase, API, autenticación ni base de datos.
- Los registros iniciales son ficticios.
- Los cambios se mantienen solamente en memoria mientras la página está abierta; al recargar, se restablecen.
- Los botones de exportación PDF, envío, pagos e IA no están conectados ni se presentan como funciones implementadas.
- El IVA del 16 % es un valor ilustrativo editable en una futura iteración; no debe asumirse como regla fiscal del producto real.

## Revisión recomendada
1. Abrir `index.html` en un navegador moderno o desplegar el repositorio como sitio estático.
2. Probar el menú de escritorio y el menú móvil.
3. Entrar a «Mis presupuestos» y utilizar el buscador.
4. Entrar a «Crear presupuesto», añadir y quitar conceptos, cambiar cantidades y precios y guardar un presupuesto de prueba.
5. Revisar los módulos «Clientes» y «Mi negocio».
6. Comprobar contraste, legibilidad y distribución en móvil y escritorio.

## Próxima fase, si el propietario aprueba el concepto
- Recibir acceso al repositorio original y conocer su stack.
- Comparar esta propuesta con los componentes y flujos reales.
- Definir qué se conserva y qué se rediseña.
- Integrar el diseño con la lógica existente sin tocar datos ni servicios hasta contar con autorización expresa.
