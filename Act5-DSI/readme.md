# UI kit - sistema de control de rescates y adopciones animales

librería de componentes visuales reutilizables desarrollada en CSS3 para estandarizar la interfaz gráfica del sistema web

## estructura del proyecto
* index.html: catálogo interactivo de demostración de todos los componentes
* style.css: hoja de estilos con variables root, reset de caja y clases modulares
* readme.md: documentación de integración y uso



## guía rápida de componentes

### variables globales (root)
modifique los tokens principales al inicio de "style.css" para ajustar el tema visual:
* --color-primary: color institucional principal (#1b6b63)
* --color-secondary: color de apoyo (#475569)
* --color-success, color-warning, color-danger: estados semánticos

### botones (.btn)
combine la clase base ".btn" con su modificador de acción: html
<button class="btn btn--primary">guardar</button>
<button class="btn btn--secondary">cancelar</button>
<button class="btn btn--danger">eliminar</button>


### formularios (.form-control)
envuelva cada campo con <label class="form-label"> y aplique .form-control a <input> o <select>: html
<div class="form-group">
  <label for="campo" class="form-label">etiqueta</label>
  <input id="campo" type="text" class="form-control" placeholder="texto...">
</div>

### alertas / badges (.badge)
indique la prioridad o estado del rescate: html
<span class="badge badge--high">alta</span>
<span class="badge badge--medium">media</span>
<span class="badge badge--low">baja</span>

### tarjetas (.card)
estructura dividida en cabecera (.card__header), cuerpo (.card__body) y pie (.card__footer): html
<article class="card">
  <div class="card__header">
    <h3 class="card__title">título</h3>
    <span class="badge badge--low">estado</span>
  </div>
  <div class="card__body"><p>descripción...</p></div>
  <div class="card__footer"><button class="btn btn--primary">acción</button></div>
</article>
