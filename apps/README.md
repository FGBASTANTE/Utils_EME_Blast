# Apps docentes de explosivos

Apps interactivas para las clases de explosivos. Cada una es un único archivo HTML que funciona sin instalar nada y sin conexión.

## Cómo usarlas

1. Abre aquí la app que quieras y pulsa **Download raw file** (el icono de la flecha hacia abajo). GitHub solo muestra el código.
2. Abre el archivo descargado con el navegador.
3. Para tenerla a mano, guárdala en una carpeta fija y añádela a los marcadores (Ctrl + D).

## Apps

| Archivo | Para qué sirve |
|---|---|
| [`calculo_termoquimico.html`](calculo_termoquimico.html) | Termoquímica de explosivos, cálculo simplificado. Calcula las características teóricas de un explosivo a partir de su composición: balance de oxígeno, productos, calor, temperatura, presiones y velocidad de detonación. Parte de la hoja `Pract_Termo`. |
| [`simulador_anfo.html`](simulador_anfo.html) | Diseña tu ANFO: efecto del porcentaje de gasóleo en el calor, la temperatura y los gases tóxicos. |
| [`simulador_potencia.html`](simulador_potencia.html) | Potencia que desarrolla un explosivo al detonar, según el diámetro, la densidad, la velocidad y el calor. |
| [`simulador_semenov.html`](simulador_semenov.html) | Explosión térmica: modelo de Semenov para la pentrita, según la temperatura exterior y el tamaño. |
| [`simulador_rayleigh_hugoniot.html`](simulador_rayleigh_hugoniot.html) | Recta de Rayleigh, curva de Hugoniot y estado C-J. |
| [`simulador_diametro_confinamiento.html`](simulador_diametro_confinamiento.html) | ¿Se propaga o se apaga?: efecto del diámetro y del confinamiento en la detonación. |

## Sobre `calculo_termoquimico.html`

- Puedes escribir una composición nueva, cargar una de los ejercicios o subir un CSV descargado de la propia app.
- Puedes editar los datos de los ingredientes (fórmula, entalpía y densidad máxima) y volver a los originales.
- Las composiciones, los ingredientes y los cambios que guardes quedan solo en tu navegador.
- Por defecto calcula según la UNE 31.002, como la hoja. La opción avanzada **Iterar en C-J** estima los productos y la temperatura en el estado C-J, con disociación, NO y cloruros.
- Puedes añadir ingredientes propios con C, H, N, O, Na, K, Cl, Al, Si y S.
- Hace barridos de un ingrediente y dibuja las gráficas. Los resultados se descargan en CSV y cada figura, en PNG, JPG o SVG.
- El método, los datos y los cambios respecto a la hoja están en la pestaña **Ingredientes y método**.

## Aviso

Material de uso exclusivamente docente. Los modelos son simplificados y no sirven para diseñar explosivos o voladuras ni para fijar límites de seguridad.

Fernando García Bastante, Universidad de Vigo.
