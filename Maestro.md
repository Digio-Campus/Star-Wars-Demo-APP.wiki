- ## ¿Qué es Maestro?
  
  Maestro se presenta como el **framework más simple y efectivo**  
  para automatización de UI (interfaz de usuario) en mobile y web. Su   
  enfoque principal es eliminar la complejidad mediante el uso de **flujos (flows) escritos en YAML intuitivo**.  
- ## Componentes principales
  
  Maestro ofrece tres formas de trabajar, adaptándose a diferentes necesidades:  
	- **Maestro Studio**: Una **aplicación de escritorio**
	  que permite crear tests visualmente. Ideal para quienes prefieren una   
	  configuración cero (zero-IDE) y conexión instantánea con dispositivos.  
	- **Maestro CLI**: La interfaz de línea de comandos para **instalar, gestionar dispositivos y ejecutar tests** directamente desde la terminal.
	- **Maestro Cloud**: Pensado para escalar el testing, se integra con plataformas de CI (como GitHub Actions) para **ejecutar tests en paralelo** en la nube.
-
- ## Características técnicas destacadas
	- **Arquitectura agnóstica**:
	  No importa la tecnología subyacente de la app (React Native, Flutter,   
	  nativa, web), Maestro la controla simulando interacciones humanas   
	  reales.  
	- **Flujos modulares y potentes**: Permite crear tests complejos mediante:
		- **Flujos anidados (Nested Flows)**
		- **Bucles (Loops)**
		- **Condicionales (Conditions)**
		- **Hooks** (para configurar acciones antes/después de los tests)
	- **Soporte JavaScript**:
	  Para casos más complejos, se puede usar JS dentro de los flujos para   
	  manejar lógica, manipulación de datos o interacciones con APIs externas.  
	- **Configuración global**: Se puede definir el comportamiento con un archivo `config.yaml`, permitiendo organizar la arquitectura del repositorio y la gestión de ejecuciones.
- ## Recursos para desarrolladores
  
  La documentación incluye secciones muy prácticas:  
- **API Reference**: Lista completa de todos los comandos disponibles.
- **Examples**: Recetas y ejemplos reales probados.
- **Troubleshooting**: FAQ y problemas conocidos.
- **Community Projects**: Extensiones para VSCode, plugins y wrappers creados por la comunidad.
- **Artículos y Customer Showcase**: Casos de éxito de equipos como Doccla, Wahed y Eneco, además de tutoriales de expertos.
- ## En resumen
  
Maestro está diseñado para hacer la **automatización de UI indolora**, reduciendo la curva de aprendizaje con YAML, pero manteniendo la potencia para tests complejos mediante modularidad, JS y una infraestructura que escala desde pruebas locales hasta integración continua en la nube.


## Identificadores

La forma en la que Maestri maneja la ausencia de identificadores es uno de sus puntos fuertes y lo diferencia de frameworks mas tradicionales. En lugar de depender de IDs fragiles, Maestro usa una estrategia de localización resiliente basada en lo que el usuario ve e interactua. Funciona operando sobre la capa de accesibilidad de la aplicación, lo que permite ver la interfaz de forma muy similar a como lo haria un usuario real.

Maestro ofrece un completo "kit de herramientas" para localizar elementos que se pueden usar de forma aislada o combinada:

### Por texto visible (el mas facil)
Es la forma mas rapida y legible. Maestro busca cualquier elemento que contenga el texto indicado.

```yaml
# Para tocar un boton que dice "Iniciar sesión"
- tapOn: "Iniciar Sesión"

# Para verificar que un texto de bienvenida aparece
- assertVisible: "Bienvenido, usuario"
```
La ventaja de esto es que los test validan lo que realmente ve el usuario, y son muy faciles de escribir y entender

### Por ID (cuando esta disponible)

Aunque maestro no exige IDs, seguir utilizandolos cuando existen es una buena practica para elementos que no tienen texto, como iconos, o para hacer los test mas robustos frente a cambios de texto (por ejemplo, por localización)

En React Native, se usa la prop ``testID``, y en iOS nativo, el ``accessibilityIdentifier``
```yaml
- tapOn:
    id: "boton-enviar-icon"
```

### Por posición relativa (El mas potente)
Esta es una de las funcionalidades mas utiles de Maestro, puedes localizar un elemento basandote en su relacion con otro que si sea facil de identificar, Es ideal para elementos dinamicos o que no tienen un identificador unico

```yaml
# Toca el elemento que esta DEBAJO del texto "Seccion de ayuda"

- tapOn:
    below: "Seccion de Ayuda"

# O busca un campo de texto que este a la DERECHA de la etiqueta "Email:"
- tapOn:
    rigthOf: "Email:"
```

### Por otras propiedades y estado

Puedes usar una combinacion de atributos para afinar la busqueda. Maestro solo itereactua con el elemento que cumpla todas las condiciones

```yaml
# Tap a un boton con el texto "Continuar" que ademas esta habilitado
- tapOn:
    text: "Continuar"
    enabled: true
```

### Por coordenadas (como ultimo recurso)

Se puede usar la coordenada especifica en la pantalla, pero es la opcion menos recomendada porque hace los test fragiles ante cambios de diseño

```yaml
- tapOn:
    point: "50%,80%" #toca en el centro horizontal, a un 80% desde arriba
```

### Usando JavaScript y Page Object Model (POM)

Para proyectos grandes, Maestro permite definir tu selectores (ya sean textos, IDs o la estrategia que se elija) en archivos JavaScript. Luego, los flujos YAML referencian variables, no valores hardcodeados, Esto hace que mantener los test sea mucho mas facil

```JavaScript
// elements/loginScreen.js
module.exports = {
  emailInput: { text: "Correo Electronico"}, //Lo busca por texto
  loginButton: { id: "login_btn" } //Lo busca por ID
};
```

Luego en el YAML, se usaria algo como ``- tapOn: ${output.loginScreen.loginButton}``.

## Practicas para no depender de IDs
La documentación ofical sugiere un enfoque muy claro:

- **Priorizar el texto visible**: Es la forma mas natural y auto-documentada. Si el texto cambia, el test fallara, lo cual es bueno porque refleja un cambio en la UI que el usuario tambien veria

- **Usar IDs para estabilidad**: Reserva los IDs ora elementos sin texto (Iconos) o cuando la app soporte varios idiomas. Un id como ``carrito-icon`` nunca cambiara, aunque el texto varíe.

- **Ancla con logica relacional**: Para elementos complejos, busca un elemento "ancla" estable (como titulo de seccion) y usa ``below:``, ``rightOf:``, etc., para llegar al elemento objetivo.

- **Aprovechar las expresiones regulares**: Si un texto es dinamico (ej. "Quedan 3 segundos"), pues usar patrones como ``.*`` para coincidir con una parte del texto.
```yaml
- assertVisible: "Quedan .* segundos"
```

En resumen, Maestro te da la flexibilidad para elegir la estrategia que mejor se adapte a tu aplicación, permitiendo escribir test que son resilientes, legibles y que se centran en la experiencia del usuario, sin quedar atado a una estructura de codigo interna y fragil.