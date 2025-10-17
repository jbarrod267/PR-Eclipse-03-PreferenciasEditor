## Instrucciones y Resultados

### **1. Opciones generales**
**Configuración aplicada:** activada la opción **Matching Bracket**.  
Permite resaltar la llave o paréntesis correspondiente al situar el cursor sobre uno de ellos.

**Captura:**  
![Matching Bracket](capturas/01_general.PNG)

**Explicación:**  
Esta opción ayuda a mantener el control sobre la estructura del código, evitando errores de cierre de bloques o paréntesis. Es especialmente útil en bloques anidados o métodos largos.

---

### **2. Save Actions**
**Configuraciones aplicadas:**
-  *Format source code*  
-  *Organize imports*

**Antes y después de guardar:**  
![Save Actions1](capturas/02_save_actions1.PNG)
![Save Actions2](capturas/02_save_actions2.PNG)

**Explicación:**  
- **Format source code:** corrige automáticamente la indentación y espaciado del código.  
- **Organize imports:** elimina los `import` no utilizados y ordena los existentes al guardar.  
Estas acciones mantienen el código limpio y legible sin necesidad de formatearlo manualmente.

---

### **3. Content Assist**
**Configuración aplicada:** *Auto activation delay (ms) = 1000*

**Captura:**  
![Content Assist](capturas/03_content_assist.PNG)

**Explicación:**  
Este parámetro controla el **retraso (en milisegundos)** antes de que aparezcan las sugerencias automáticas de código.  
Al cambiarlo de `1000` a `0`, las sugerencias aparecen instantáneamente.  

**“Content Assist”** facilita la escritura mostrando métodos, atributos o clases disponibles, lo que **mejora la productividad** y reduce errores de tipeo.

---

### **4. Syntax Coloring**
**Configuración modificada:** cambio de color en **comentarios** y **palabras clave** (sin aplicar).  

**Captura:**  
![Syntax Coloring](capturas/04_syntax_coloring.PNG)

**Explicación:**  
Un buen contraste de colores mejora la **legibilidad y detección de errores**, permitiendo identificar rápidamente comentarios, palabras clave o variables. Es fundamental para mantener una lectura cómoda durante largas sesiones de programación.

---

### **5. Mark Occurrences**
**Configuración aplicada:** desactivado *Mark Occurrences* temporalmente y uso manual de `Ctrl + Shift + U`.
**Captura:**  
![Mark Occurrences](capturas/05_mark_occurrences.PNG)

**Explicación:**  
- **Mark Occurrences:** resalta automáticamente todas las apariciones de una variable o método.  
- **Search References (`Ctrl + Shift + U`):** muestra una búsqueda detallada en la vista *Search*, útil para análisis más complejos.  

La primera es visual y rápida; la segunda, más potente para búsquedas globales.

---

### **6. Typing**
**Configuración aplicada:** activadas las opciones de **Auto close** (paréntesis, comillas y llaves).

**Captura:**  
![Typing](capturas/06_typing.PNG)

**Explicación:**  
Estas funciones completan automáticamente los símbolos de apertura y cierre, reduciendo errores comunes y mejorando la velocidad de escritura.  
Ejemplo: al escribir `(`, Eclipse añade `)` automáticamente.

---

### **7. Templates**
**Configuración observada:** plantilla `sysout`.

**Captura:**  
![Templates](capturas/07_templates.PNG)

**Explicación:**  
Las **plantillas** son fragmentos de código predefinidos que se insertan con combinaciones como `Ctrl + Espacio`.  
Por ejemplo, `sysout` genera automáticamente `System.out.println();`.  
Se gestionan desde:  
> *Window → Preferences → Java → Editor → Templates*

---

## Reflexión final
De todas las configuraciones exploradas, la más útil me parece **Save Actions**, ya que garantiza que cada vez que se guarda el archivo, el código se mantiene **ordenado, formateado y limpio automáticamente**, ayudando a mantener estándares de estilo sin esfuerzo.

---
