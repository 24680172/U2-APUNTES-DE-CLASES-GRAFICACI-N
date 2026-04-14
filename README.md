<div align="justify">
  
# Unidad 2 Graficación2D.

## Graficación 2D
La computación gráfica 2D es la generación de imágenes digitales por computadora - sobre todo de modelos bidimensionales (comomodelos geométricos, texto y imágenes digitales 2D) y por técnicas específicas para ellos. La palabra puede referirse a la rama de lasciencias de la computación que comprende dichas técnicas, o a los propios modelos.<br>
La computación gráfica 2D se utiliza principalmente en aplicaciones que fueron desarrolladas originalmente sobre tecnologías deimpresión y dibujo tradicionales, tales como tipografía, cartografía, dibujo técnico, publicidad, etc. En estas aplicaciones, la imagenbidimensional no es sólo una representación de un objeto del mundo real, sino un artefacto independiente con valor semánticoañadido; los modelos bidimensionales son preferidos por lo tanto, porque dan un control más directo de la imagen que los gráficos 3Dpor computadora (cuyo enfoque es más semejante a la fotografía que a la tipografía)

## Transformación bidimensional.
Las transformaciones nos permiten alterar de una forma uniforme toda la imagen. Es un hecho que a veces es más fácil modificar todala imagen que una porción de ella. Esto supone un complemento muy útil para las técnicas de dibujo manual, donde es normalmentemás fácil modificar una pequeña porción del dibujo que crear un dibujo completamente nuevo.

En esta unidad aprendimos acerca de los gráficos 2D o bidimensionales. Éstos solo cuentan con 2 propiedades, largo y ancho, y en unplano, ocuparían los ejes x e y.

Un ejemplo muy de un grafo de una sola dimensión es una línea, que es una sucesión de puntos infinitos que cuenta con un puntoinicial y un punto final.

Existen diversos algoritmos para trazar líneas rectas como el Analizador Diferencial Digital, pero uno más especializado a líneas rectases el algoritmo de Bresenham que determina que pixeles se rellenaran en función al grado de inclinación de la recta.

A partir de estas líneas rectas unidimensionales podemos crear figuras bidimensionales, como lo son los polígonos, los cuales estánformados por líneas que encierran una determinada área. A las líneas que forman al polígono se les llama lados o aristas y al puntodonde se unen dos líneas se llama vértice.

Existe una clasificación para polígonos, si son simples o complejos, cóncavos o convexos (ángulos) o regulares o irregulares (ladosiguales). En este caso, para trazar polígonos en una computadora, es más efectivo el algoritmo diferencial digital.

Los objetos bidimensionales pueden transformarse. Si cambian su posición en el plano, se le llama Traslación. Si aumenta odisminuye su tamaño, se llama Escalamiento. Si gira o cambia su posición respecto a los grados de algún punto, se llama Rotación.

Además, para poder visualizar determinada parte de algún objeto bidimensional, se hace uso de las ventanas o puerto de visión, loscuales, de determinado objeto creado, permite visualizar en el monitor un área seleccionada.

**¿QUE ES UNA TRANSFORMACION BIDIMENSIONAL?**

Las transformaciones nos permiten alterar de una forma uniforme toda la imagen. Es un hecho que a veces es más fácil modificar todala imagen que una porción de ella. Esto supone un complemento muy útil para las técnicas de dibujo manual, donde es normalmentemás fácil modificar una pequeña porción del dibujo que crear un dibujo completamente nuevo.

La composición de transformaciones bidimensionales consiste en la mezcla de las transformaciones bidimensionales básicas comoson traslación, sesgado y escalado.

Notemos que no mencionamos la rotación como una transformación básica, esta es en realidad la combinación de escalado y sesgado.

Estas transformaciones se representan mediante un matriz de tres por tres como esta en la siguiente figura. Los elementos a, b, c, d,tx y ty. Las posiciones adicionales u, v y w no las tomaremos en cuenta porque por el momento no son importantes. 

<img width="90" height="67" alt="image" src="https://github.com/user-attachments/assets/5724886e-b1fe-4a0e-854b-7cafad4a13c7" />

El significado para cada posición es la siguiente:
- a: escalado en el eje x.
- b: sesgado en el eje y.
- c: sesgado en el eje x.
- d: escalado en el eje y.
- tx: traslación en el eje
- xty: traslación en el eje y

### Traslación.

Una traslación es el movimiento en línea recta de un objeto de una posición a otra. Movimiento de una figura, sin rotarla ni voltearla."Deslizar".

La figura sigue viéndose exactamente igual, solo que en un lugar diferente. Se aplica una transformación en un objeto para cambiar suposición a lo largo de la trayectoria de una línea recta de una dirección de coordenadas a otra. 

**CARACTERISTICAS:**
- Se traslada un punto de la posición coordenada (X, Y) a una nueva posición (x’, y’) agregando distancias de traslación, Tx yTy, a las coordenadas originales: x’ = x + Tx, y’ = y + Ty.
- El par de distancia de traslación (Tx, Ty) se denomina también vector de traslación o bien vector de cambio.
- Los polígonos se trasladan agregando las distancias de traslación especificadas a las coordenadas de cada punto extremo dela línea en el objeto.
- Los objetos trazados con curvas se trasladan cambiando las coordenadas definidoras del objeto. Para cambiar la posición deuna circunferencia o elipse, se trasladan las coordenadas centrales y se vuelve a trazar la figura en la nueva localidad.
- Las distancias de traslación pueden especificarse como cualquier número real (positivo, negativo o cero). Si un objeto setraslada más allá de los límites del despliegue en coordenadas del dispositivo, el sistema podría retornar un mensaje de error,suprimir partes del objeto que sobrepasan los límites del despliegue o presentar una imagen distorsionada.

Se aplica una traslación en un objeto para cambiar su posición a lo largo de la trayectoria de una línea recta de una dirección decoordenadas a otra. Convertimos un punto bidimensional al agregar las distancias de traslación, tx y ty la posición de coordenadasoriginal (x,y).

El par de distancia de traslación se llama vector de traslación o vector de cambio. Se pueden expresar las ecuaciones anteriores enuna sola ecuación matricial al utilizar vectores de columna para representar las posiciones de coordenadas y el vector de traslación.

Los polígonos se trasladan al sumar el vector de traslación a la posición de coordenadas de cada vértice y se vuelve a generar elpolígono utilizando un nuevo conjunto de coordenadas y vértices y las especificaciones actuales de los atributos

<img width="987" height="502" alt="image" src="https://github.com/user-attachments/assets/291051cb-fb8a-418a-b13e-f50987857d03" />

### Escalamiento.

El escalamiento es la transformación técnica utilizada para alterar el tamaño de un objeto, produciendo efectos de ampliación o reducción. Esta operación se realiza multiplicando las coordenadas originales por factores de escala específicos, 
$S_z$ 
y
$S_y$,
para los ejes horizontal y vertical respectivamente.

Las ecuaciones fundamentales son:

$$x' = x \cdot s_x$$
$$y' = y \cdot s_y$$

Cualquier valor positivo puede asignarse a estos factores. Sin embargo, su impacto visual varía drásticamente dependiendo de su magnitud en relación con la unidad:

| Valor del Factor (sx, sy) | Efecto sobre el Objeto     | Implicación Geométrica                                                                 |
|--------------------------|----------------------------|----------------------------------------------------------------------------------------|
| s > 1                    | Ampliación                 | El objeto aumenta su tamaño y se aleja del origen de coordenadas.                      |
| 0 < s < 1                | Reducción                  | El objeto disminuye su tamaño y se desplaza hacia el origen.                           |
| s = 1                    | Sin cambios                | Las dimensiones del objeto permanecen inalteradas.                                     |
| sx = sy                  | Escalamiento Uniforme      | Se preservan las proporciones y la forma original del objeto.                          |
| sx ≠ sy                  | Escalamiento Diferencial   | Se produce una distorsión en la forma del objeto (anisotropía).                        |

Es crucial comprender que el escalamiento convencional se realiza con respecto al origen de coordenadas $(0, 0)$. Esto significa que, a menos que el objeto esté centrado en el origen, la operación de escalado provocará también un desplazamiento del objeto en el plano. Para escalar un objeto respecto a un punto fijo arbitrario, se debe realizar una secuencia compuesta de traslaciones y escalamiento.

### Rotación.

La rotación implica el desplazamiento de los puntos de un objeto a lo largo de trayectorias circulares centradas en un punto pivote. Por convención en graficación, los ángulos positivos $\theta$ indican una rotación en sentido antihorario, mientras que los ángulos negativos indican un giro en sentido horario.

Para un punto P(x, y), la rotación de un ángulo $\theta$ con respecto al origen se calcula utilizando trigonometría básica:

x' = x cos ($$\theta$$) - y sin($$\theta$$)<br>
y' = x sin ($$\theta$$) + y cos($$\theta$$)

Si se requiere rotar un objeto alrededor de su propio centro geométrico o un punto de pivote general $(x_r, y_r)$, el procedimiento estándar es:
1. Trasladar el objeto para que el punto pivote coincida con el origen $(0, 0)$.
2. Aplicar la rotación del ángulo $\theta$ deseado.
3. Aplicar una traslación inversa para devolver el punto pivote a su posición original.

Este proceso multicapa subraya la importancia de la composición de transformaciones en la computación gráfica moderna.

### Sesgado.
El sesgado, también referido como "shearing" o "skewing", es una transformación no rígida que deforma la apariencia de un objeto al desplazar sus puntos en una dirección proporcional a su distancia desde un eje fijo. Esta operación es fundamental para simular perspectivas oblicuas y crear estilos tipográficos cursivos de forma dinámica.<br>
Existen dos modalidades principales de sesgado:

- Sesgado en X: Las coordenadas verticales (y) permanecen fijas, mientras que las horizontales (x) se alteran. Esto hace que las líneas verticales parezcan inclinarse hacia la izquierda o derecha.
- Sesgado en Y: Las coordenadas horizontales (x) permanecen fijas, mientras que las verticales (y) cambian. Esto transforma líneas horizontales en líneas con pendiente ascendente o descendente.

Las ecuaciones para el sesgado horizontal son $x' = x + sh_x \cdot y$ y $y' = y$. Para el sesgado vertical son $x' = x$ y $y' = y + sh_y \cdot x$. A diferencia de la rotación y el escalamiento uniforme, el sesgado altera los ángulos internos de la figura, transformando rectángulos en paralelogramos.

## Representación matricial de las transformaciones bidimensionales.

El manejo eficiente de múltiples transformaciones requiere una notación unificada. Mientras que el escalamiento y la rotación son operaciones multiplicativas que pueden representarse con matrices de $2 \times 2$, la traslación es aditiva, lo que impide su integración directa en una multiplicación matricial lineal. Para resolver este inconveniente, la computación gráfica utiliza el sistema de Coordenadas Homogéneas.

**Coordenadas Homogéneas y Unificación Matricial**

En este sistema, un punto cartesiano $P(x, y)$ se representa como una tripleta $(x_h, y_h, h)$, donde habitualmente $h=1$ para transformaciones en el plano euclidiano. Esto permite representar todas las transformaciones 2D como matrices de $3 \times 3$.

<img width="856" height="564" alt="image" src="https://github.com/user-attachments/assets/6f7bf13b-2214-414b-887f-5cae082a5013" />

La gran ventaja de este enfoque es la concatenación o composición de transformaciones. Se pueden multiplicar las matrices de una secuencia de transformaciones para obtener una única matriz compuesta $[M]$. Aplicar $[M]$ a cada punto de un objeto es computacionalmente más barato que aplicar cada transformación por separado, ahorrando ciclos de CPU/GPU críticos en aplicaciones de tiempo real.

**Ejercicio**

*Creación del dibujo*
1. **Configuración del Entorno 2D Puro**
En lugar de abrir un archivo general, haz lo siguiente:
  - File > New > 2D Animation.
  - Esto configurará automáticamente:
     - La cámara en vista ortográfica (ejes $X$ e $Y$ únicamente).
     - El modo de sombreado en Flat (para ver colores reales, sin luces).
     - Un objeto Grease Pencil ya creado y listo en Draw Mode.

2. **Importación Técnica de la Referencia**
Para que la imagen no sea un objeto 3D flotante, la trataremos como un Background Image de la cámara:
- En el Outliner (arriba a la derecha), selecciona la Camera.
- Ve a Object Data Properties (icono de cámara verde).
- Activa la casilla Background Images y dale a Add Image.
- Carga tu archivo.
- Ajustes técnicos:
  - Depth: Cámbialo a Front para que la imagen esté por encima de tus trazos (esto ayuda a ver cuánto te desvías del original si bajas la opacidad).
  - Opacity: Ajústalo a 0.2 o 0.3.
  - Scale/Offset: Alinea la imagen perfectamente con el marco de renderizado.

3. **Configuración del Pincel y Precisión**
Para un calcado técnico, la configuración del trazo es vital. En la barra superior, ajusta estos parámetros:

Estabilización y Suavizado
- Post-processing: Sube el valor de Simplify (cerca de 0.001) para reducir la cantidad de vértices en cada línea sin perder forma.
- Stabilize Stroke: Actívalo (Shift + S es el atajo).
  - Radius: Define la longitud de la "cuerda" de arrastre.
  - Factor: Qué tanto suaviza el movimiento (un valor de 0.9 es ideal para entintado lento).

Modos de Dibujo
- Stroke Placement: Asegúrate de que esté en Origin o Stroke. Como estamos en un lienzo 2D, esto garantiza que todos tus trazos se mantengan en el plano $Z = 0$.

Ejemplo<br>
<img width="214" height="493" alt="image" src="https://github.com/user-attachments/assets/9537c6aa-d647-4dd9-9c75-f8b335102eec" />

Código para mover el dibujo con las teclas
```python
import bpy

class ModalMoveOperator(bpy.types.Operator):
    bl_idname = "object.modal_move_operator"
    bl_label = "Modal Move Operator"

    def modal(self, context, event):
        # Usamos el objeto activo
        obj = context.active_object
        
        if obj is None:
            return {'PASS_THROUGH'}

        # Detectar eventos de teclado
        if event.value == 'PRESS':
            if event.type == 'LEFT_ARROW':
                obj.location.x -= 0.5
                print("Moviendo a la izquierda")
            elif event.type == 'RIGHT_ARROW':
                obj.location.x += 0.5
                print("Moviendo a la derecha")
            elif event.type == 'UP_ARROW':
                obj.location.z += 0.5
                print("Moviendo arriba")
            elif event.type == 'DOWN_ARROW':
                obj.location.z -= 0.5
                print("Moviendo abajo")
            
            # Forzar actualización de la vista
            context.area.tag_redraw()

        elif event.type in {'ESC'}:
            print("Control finalizado.")
            return {'FINISHED'}

        return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        if context.object is None:
            self.report({'WARNING'}, "Selecciona el gatito primero")
            return {'CANCELLED'}
            
        context.window_manager.modal_handler_add(self)
        print("MODO ACTIVO: Pon el ratón sobre la vista 3D y usa las flechas.")
        return {'RUNNING_MODAL'}

# Limpieza antes de registrar para evitar duplicados
if hasattr(bpy.types, "ModalMoveOperator"):
    bpy.utils.unregister_class(bpy.types.ModalMoveOperator)

bpy.utils.register_class(ModalMoveOperator)
bpy.ops.object.modal_move_operator('INVOKE_DEFAULT')
```

## Trazo de líneas curvas.

El diseño de formas orgánicas y fluidas en computación gráfica no puede depender exclusivamente de segmentos de recta. Para ello, se utilizan curvas paramétricas definidas por polinomios, donde la forma es controlada por un conjunto de puntos de referencia que no necesariamente forman parte de la curva final.

### Bézier.

Las curvas de Bézier son el estándar en diseño vectorial y tipografía digital. Se definen mediante puntos de control: los puntos extremos son los anclajes por donde pasa la curva, mientras que los puntos intermedios determinan la magnitud y dirección de la curvatura (tangentes).

Matemáticamente, se basan en los polinomios de Bernstein. Una curva de Bézier de grado $n$ tiene $n+1$ puntos de control. Los tipos más comunes son:
- **Lineal (Grado 1):** Una línea recta entre dos puntos.
- **Cuadrática (Grado 2):** Tres puntos de control; común en el formato de fuentes TrueType.
- **Cúbica (Grado 3):** Cuatro puntos de control; permite formas más complejas y es el estándar en herramientas como Adobe Illustrator y PostScript.

La propiedad más distintiva de las curvas de Bézier es el Control Global: mover un solo punto de control afecta la forma de toda la curva. Además, la curva siempre se encuentra dentro del cierre convexo (convex hull) de sus puntos de control, lo que proporciona una garantía de seguridad en algoritmos de detección de colisiones y renderizado.

### B-spline.

Las B-splines (Basis Splines) surgieron como una generalización de las curvas de Bézier para solventar sus limitaciones de flexibilidad. La principal ventaja de las B-splines es el Control Local: la modificación de un punto de control solo afecta a una sección específica de la curva, dejando el resto inalterado.

Las B-splines introducen el concepto de Vector de Nudos (Knot Vector), una secuencia de valores paramétricos que divide la curva en segmentos polinómicos. La continuidad entre estos segmentos está garantizada matemáticamente, lo que las hace ideales para el modelado de superficies industriales y CAD.

| Atributo            | Curva de Bézier                               | B-spline                                                      |
|---------------------|-----------------------------------------------|---------------------------------------------------------------|
| Control de Forma    | Global (un punto altera todo).                | Local (influencia en segmentos específicos).                  |
| Grado Polinomial    | Ligado al número de puntos (n−1).             | Independiente del número de puntos.                           |
| Flexibilidad        | Baja para curvas con muchos puntos.           | Alta; permite añadir puntos sin subir el grado.               |
| Aplicaciones        | Logos, fuentes, ilustraciones simples.        | Ingeniería, modelado 3D, animación avanzada.                  |

#### Ejercicios
**Animacón por medio de huesos**

Procedimiento
- Se abrió Blender y se cargó el proyecto correspondiente.
- Se seleccionó el objeto o personaje dentro de la escena.
- Se activó el modo Pose Mode para manipular la estructura de huesos (armature).
- Se seleccionaron los huesos principales para controlar el movimiento del objeto.

Se aplicaron transformaciones:
- Traslación → cambio de posición del objeto
- Rotación → giro de partes del cuerpo
- Escalamiento → ajuste de tamaño en ciertas partes

Se utilizaron los ejes de coordenadas (X, Y, Z) para realizar movimientos precisos.

Se registraron los movimientos en la línea de tiempo mediante keyframes para generar animación.

Se visualizaron los cambios en tiempo real para verificar el comportamiento del objeto.

https://github.com/user-attachments/assets/d21fd189-f32b-4011-9e35-a7f6f527a78b


**Animación por medio de frame-by-frame**
##### 1. Configuración del Espacio de Trabajo (Setup)
Blender no es solo para cubos 3D; tiene un entorno específico para dibujo 2D llamado Grease Pencil.

Selección de Plantilla: Al inicio, se elige 2D Animation. Esto configura la cámara en una vista ortográfica perfecta y cambia el fondo a un color sólido (normalmente gris claro o blanco).

Capas de Dibujo: En el panel de propiedades del objeto (icono de garabato verde), se crean niveles de organización. Es vital separar Lines (contornos) de Fills (rellenos) para que, al colorear, la pintura no "pise" el trazo negro.

##### 2. Definición de Materiales y Pinceles
A diferencia de Photoshop, en Blender un trazo es un objeto vectorial con un "material" asignado.

Stroke vs Fill: Se crean materiales específicos. Uno que solo tenga activado el Stroke (para el delineado) y otro que solo tenga activado el Fill (para el color sólido).

Sensibilidad: Se ajusta el radio y la opacidad del pincel para que reaccione a la presión de la tableta gráfica, logrando trazos con terminaciones finas y orgánicas.

##### 3. El Proceso de Animación: "Pose a Pose"
El autor no dibuja cada cuadro desde cero (eso sería eterno). Utiliza una técnica de animación planificada:

Keyframes Primarios: Dibuja la "Pose A" (inicio) y la "Pose B" (fin).

Onion Skinning (Papel Cebolla): Activa esta función para ver el dibujo anterior en color verde y el siguiente en azul. Esto sirve de guía para que el personaje no cambie de tamaño accidentalmente.

Modo Esculpir (Sculpt Mode): En lugar de borrar y redibujar, el autor usa herramientas como Push o Grab (como si fuera plastilina) para mover ligeramente las líneas del dibujo anterior y crear la nueva posición. Esto mantiene la consistencia del trazo perfectamente.

![8049563](https://github.com/user-attachments/assets/a008d15f-3ca2-4ec8-a6e7-f944e03f5e64)


##### 4. Interpolación Automática (Sequence)
Esta es la magia del video. Blender puede calcular el movimiento intermedio entre dos dibujos si tienen la misma cantidad de puntos.

Se seleccionan los dos fotogramas clave en el Dope Sheet.

Se ejecuta el comando Grease Pencil > Interpolate > Sequence.

Blender genera automáticamente todos los dibujos intermedios, creando una fluidez que manualmente tomaría horas.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62d1a7f0-0db3-480a-a236-1fc3471aaa28" />


##### 5. Efectos de Post-Procesamiento (VFX)
Para que la animación no se vea "plana" o demasiado digital, se añaden modificadores y efectos de capa:

Noise Modifier: Añade un ligero temblor a las líneas para que parezca dibujado a mano tradicionalmente (estilo vibrating lines).

Glow/Blur: En el panel de Visual Effects Properties, se añade un brillo suave para que los colores "sangren" un poco y se sientan más vivos.

##### 6. Renderizado y Salida
Finalmente, se prepara el archivo para compartirlo:

Se define la resolución (usualmente 1920x1080).

Se configura el Frame Rate (el video original suele estar a 24 o 12 fps para ese look cinematográfico).

Se exporta usando el motor Eevee, que es extremadamente rápido para procesar dibujos 2D.

https://github.com/user-attachments/assets/705b8b79-1f88-42b3-b3bf-2dcd2673837a

## Fractales

Los fractales son estructuras geométricas cuya complejidad es infinita y que exhiben la propiedad de autosemejanza: una parte del objeto tiene la misma forma o estructura que el objeto completo. En computación gráfica, los fractales se utilizan para modelar terrenos realistas, vegetación (como helechos), nubes y otros fenómenos naturales que no pueden describirse con la geometría euclidiana tradicional.

**Dimensiones y Autosemejanza**<br>
A diferencia de los objetos convencionales, los fractales poseen dimensiones no enteras (dimensión fractal o de Hausdorff). Por ejemplo, el Copo de Nieve de Koch tiene una dimensión aproximada de 1.26, situándose entre una línea (dimensión 1) y una superficie (dimensión 2).

Existen tres niveles de autosemejanza:
1. Exacta: Idéntica en todas las escalas (Ej. Triángulo de Sierpinski).
2. Cuasi-autosemejanza: Aproximadamente similar; el patrón se repite con pequeñas distorsiones (Ej. Conjunto de Mandelbrot).
3. Estadística: Se conservan medidas estadísticas a través de las escalas; es la que se encuentra comúnmente en la naturaleza.

**Generación del Conjunto de Mandelbrot**<br>
Este fractal se genera iterando una función en el plano complejo: $z_{n+1} = z_n^2 + c$, partiendo de $z_0 = 0$. Para cada píxel de la pantalla (representado por un número complejo $c$), se comprueba si la secuencia tiende al infinito o permanece acotada. Si después de un número máximo de iteraciones el valor de $|z|$ es menor que 2, el punto se considera parte del conjunto y se pinta de negro; de lo contrario, se usa el número de iteraciones que tardó en "escapar" para asignar un color, creando las famosas aureolas psicodélicas del fractal.

## Uso y creación de fuentes de texto.

El texto en computación gráfica ha evolucionado de simples rejillas de puntos a sofisticados sistemas vectoriales que garantizan legibilidad en cualquier dispositivo.

Tipos de Fuentes:
- **Fuentes Raster (Mapa de Bits):** Cada glifo es un mapa de bits estático. Son rápidas de renderizar pero se pixelan al escalarlas y dependen de la resolución del dispositivo.
- **Fuentes Vectoriales:** Los glifos se definen mediante contornos de curvas de Bézier y líneas. Son independientes de la resolución y permiten escalado infinito sin pérdida de calidad.
- **TrueType y OpenType:** Son formatos modernos que combinan contornos vectoriales con instrucciones de "Hinting".
**Creación de Fuentes y Hinting**

La creación de una fuente implica el diseño individual de glifos en software especializado (como Glyphs o Adobe Illustrator). Un paso crítico es la colocación de puntos en los "extrema" (puntos más altos, bajos y laterales de la curva) para optimizar el renderizado.

El Hinting es un proceso técnico mediante el cual se añaden instrucciones matemáticas al archivo de la fuente para ayudar al motor de renderizado a alinear los contornos vectoriales con la rejilla de píxeles física de la pantalla. Sin hinting, las letras en tamaños pequeños podrían verse borrosas o con grosores inconsistentes debido a que los contornos no coinciden exactamente con los píxeles. El hinting automático y manual asegura que el texto sea nítido y legible incluso en pantallas de baja densidad de píxeles.

# REFERENCIAS BIBLIOGRÁFICAS

Smoke5284. (s.f.). Unidad II. Recuperado el 7 de abril de 2026, de https://smoke5284.wordpress.com/unidad-ii/

Mandal, P. K. (s.f.). Curves in Computer Graphics. Prabhat Kumar College, Contai. http://pkcollegecontai.dspaces.org/bitstream/123456789/234/1/Curves_in_Computer_Graphics.pdf

Silva Maya, H. (s.f.). Unidad II: Geometría de la computadora y modelado [Diapositivas]. Facultad de Ciencias de la Computación, BUAP. https://www.cs.buap.mx/~hilario_sm/slide/graficacion/Unidad-II.pdf

Anaya, J. (s.f.). Resumen Unidad 2 Graficación. PDFCoffee. https://pdfcoffee.com/resumen-unidad-2-graficacion-pdf-free.html

Instituto Tecnológico de Piedras Negras. (s.f.). Unidad II: Geometría de la computadora [Archivo PDF]. http://itpn.mx/recursosisc/6semestre/graficacion/Unidad%20II.pdf
</div>
