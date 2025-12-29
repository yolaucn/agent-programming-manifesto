# Manifiesto de Programación de Agentes
## Agent Programming Manifesto

> **No es programación orientada a objetos, es programación orientada a agentes.**

---

## Artículo 1: Prioridad a los objetivos, no a los procesos

### Mundo Antiguo (OOP)
- Te digo cada paso cómo hacerlo

### Nuevo Mundo (Agente)
- Solo te digo "qué hacer"

**Transformación Central:**
- El proceso ya no es el núcleo del código
- El objetivo se convierte en ciudadano de primera clase
- El código pasa de "describir pasos" a "restringir espacio"

> Escribir código ya no es escribir proceso, sino escribir "objetivo + límite".

---

## Artículo 2: La incertidumbre no es un error, sino una característica del sistema

### Mundo Antiguo
- Misma entrada → debe misma salida
- Inconsistencia = error

### Mundo de Agentes
- Misma entrada → posiblemente diferentes caminos
- La salida es distribución, no valor

**El paradigma de ingeniería cambia en consecuencia:**
- Las pruebas ya no son `assert ==`
- Sino **si satisface las restricciones**

> La estabilidad viene de la retroalimentación, no de la certeza.

---

## Artículo 3: La decisión migra del llamador al interior del sistema

### En OOP
```javascript
user.sendEmail()
```

### En Sistema de Agentes
```
Objetivo: notificar al usuario
Juicio: ¿necesita enviar email?
Elección: email / push / no hacer nada
```

**Cambios Clave:**
- Los métodos ya no son "llamados"
- El comportamiento es activado autónomamente por el Agente
- El control pasa de desarrollador → sistema

> Ya no diriges el programa, entrenas a un tomador de decisiones.

---

## Artículo 4: El Prompt es la nueva interfaz (Nueva API)

En la programación de Agentes:
- **Prompt ≠ texto**
- **Prompt = interfaz de comportamiento + inyección de cosmovisión**

### El Prompt determina:
- Límites de capacidad
- Consistencia de estilo
- Tendencias de decisión

> El Prompt es la "personalidad + constitución" del Agente.

---

## Artículo 5: Las herramientas no son funciones, son "capacidades de acción"

### Mundo Antiguo
```javascript
fetchData()
```

### Mundo de Agentes
```
Puedo buscar
Puedo calcular
Puedo escribir archivos
```

### La Herramienta es:
- Los "miembros" del Agente
- Extensión de capacidades
- Puede ser razonada, elegida, combinada

> Las funciones solo son llamadas, las herramientas son "decididas a usar".

---

## Artículo 6: El sistema es bucle, no pila de llamadas

### La estructura central ya no es:
```
llamada → retorno
```

### Sino:
```
Observar → Pensar → Actuar → Observar
```

**Características:**
- No hay "función final"
- Solo condiciones de convergencia
- El programa piensa mientras "corre"

> El programa tiene por primera vez "conciencia de proceso".

---

## Artículo 7: El fracaso es información, no terminación

### En el sistema de Agentes:
- Fallo de llamada ≠ colapso
- Salida pobre ≠ detener

### El fracaso se convierte en:
- Nueva observación
- Base para replanificar

> Los errores son consumidos por el sistema, no lanzados.

---

## Artículo 8: El software comienza a tener "personalidad"

### Cuando agregas al Agente:
- Memoria a largo plazo
- Preferencias
- Estrategias
- Funciones de valor

### Obtienes no un programa, sino:
**Una entidad en evolución continua**

Por eso:
> Dos Agentes, incluso usando el mismo modelo, el comportamiento se divergirá gradualmente

---

## Artículo 9: El Agente no reemplaza el código, el Agente se posa sobre el código

### Artículo muy importante:
- **Agente ≠ omnipotente**
- Los sistemas determinísticos siguen siendo importantes
- OOP sigue siendo infraestructura

### El Agente es:
- Capa de intención / Capa de decisión / Capa de orquestación

> El código maneja "confiabilidad", el Agente maneja "inteligencia".

---

## Artículo 10: El software futuro es sistema multi-agente

El Agente único es solo el comienzo.

### La forma verdadera es:
- Colaboración multi-agente
- División clara del trabajo
- Verificación mutua

### Como:
- Uno responsable de planificación
- Uno de ejecución
- Uno de auditoría
- Uno de corrección de errores

> El software evoluciona de programa a sociedad.

---

## Manifiesto Final

### Ya no escribimos pasos de ejecución, sino que diseñamos espacios de decisión.

### No es programación orientada a objetos, es programación orientada a agentes.