# JavaScript

**JavaScript** es un lenguaje de programación interpretado, dinámico y multiparadigma, diseñado principalmente para la web. Es el unico lenguaje que se ejecuta de forma nativa en navegadores y puede usarse fuera de la web gracias al motor V8 de chromium.

- Lenguaje de scripting (no necesita compilación previa)
- Tipado dinámico débil (las variables pueden cambiar de tipo)
- Interpretado (ejecutado línea por línea)
- Basado en prototipos (no tiene clases tradicionales hasta ES6)
- Single-threaded con asincronía (usa event loop)
 
    
## ¿Qué es un paradigma? 
 **Paradigma = manera de pensar.**
 
 En programación se refiere a un módelo, patrón o enfoque de diseño que nos permite estructurar nuestro código. Define como pensamos y resolvemos problemas en nuestra maquina.
 
 Los principales paradigmas son:
 - Imperativo: ¿Cómo hacerlo? (paso a paso)
    - usa código secuencial que cambia el estado
    - usa bucles, condicionales, y asignaciones
   
 - Declarativo: ¿Qué Quiero? (resultado)
    - describe el resultado no el proceso
    - mas abstract, menos detalles de implementación
 
 - Orientado a objetos: organizar en objetos
    - Encapsulamiento: ocultar detalles internos
    - Herencia: reutilizar comportamiento
    - Polimorfismo: misma interfaz, multiples formas
    - Abstracción: simplificar complejidad
 
 - Funcional: usar funciones mátematicas
    - Funciones puras sin (side effects)
    - Inmutabilidad (no modificar datos)
    - First-class functions (funciones como valores)  
    - Composición (combinar funciones pequeñas)

 ## ¿Qué es compilado y que es transpilado?

 ### Compilado:
- Compilación previa a ejecución
- Genera binario ejecutable específico para la plataforma
- Análisis completo del código antes de ejecutar
- Más rápido en ejecución (ya está optimizado)
- Menos flexible (no puede modificar código en runtime)

```javascript
  // Ejemplo: C, C++, Go, Rust
  // CÓDIGO FUENTE → COMPILADOR → CÓDIGO MÁQUINA (binario)
  //                     ↓
  //             Ejecución directa en CPU
```

 ### Transpilado:
- Traducción entre lenguajes de mismo nivel de abstracción
- No genera binario, genera otro código fuente
- Permite usar features nuevas en entornos viejos
- Mantiene lógica pero cambia sintaxis
- Optimiza pero menos que compilación

```javascript
  // Ejemplo: TypeScript, JSX, CoffeeScript, ES6+ a ES5
  // CÓDIGO FUENTE (A) → TRANSPILADOR → CÓDIGO FUENTE (B)
  //                             ↓
  //                    Otro intérprete/compilador           Ejecución directa en CPU
```

 ### Interpretado:
- Ejecución línea por línea en tiempo real
- No genera archivo intermedio (bytecode/máquina)
- Ejecuta directamente el código fuente
- Más lento en ejecución (análisis en tiempo real)
- Flexible (puede ejecutar código dinámico como eval())

```javascript
  // Ejemplo: C, C++, Go, Rust
  // CÓDIGO FUENTE → COMPILADOR → CÓDIGO MÁQUINA (binario)
  //                     ↓
  //             Ejecución directa en CPU
```