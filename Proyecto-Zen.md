# Introducción

Frikear con el simulador Mujoco para que las **configuraciones mínimas** de un robot modular aprendan a caminar, y posteriormente implementarlo en un robot real

# Configuraciones mínimas

* [Minicube](https://www.iearobotics.com/wiki/index.php?title=MiniCube)

# Modulos Y1

* [Módulos Y1](https://iearobotics.com/wiki/index.php?title=M%C3%B3dulos_Y1). Estos fueron los módulos originales
* [Módulos Repyz](https://iearobotics.com/wiki/index.php?title=M%C3%B3dulos_REPYZ). Versión especial para ser impresa en 3D

# Planificación

1. **Simulación de la configuración PP (Minicube-I) usando "cajas"**. ¿Qué patrón de movimiento se genera?. Hay que recompensar el movimiento en línea recta, y penalizar las desviaciones. Gana el que mayor avance consiga

2. **Obtener las posiciones de los servos** en cada instante de tiempo

3. **Probar esa secuencia en un robot real básico**. El controlador simplemente enviará las posiciones de los servos. No hay realimentación todavía. La idea es comprobar que la simulación se puede llevar a la realidad y resaltar los probelmas que tiene el no usar realimentación: en principio funciona, pero depende de la superficie empleada

4. **Simulación de la configuración PP** (Minicube-II) usando el **modelo 3D de los módulos Y1**. Que aprendan a andar. El objetivo es aprender a modelar y simular los módulos Y1 con un modelo geométrico más acorde a la realidad. La secuencia de movimiento genera, no obstante, no debería ser muy diferente de la anterior en su esencia, en principio

5. **Probar en robot real**. Todavía sin realimentación. Es una comprobación de que todo sigue funcionando, y ver si el movimiento es mejor, peor o igual

6. **Diseñar unos núevos módulos** con los servos del robot microcuck (DINAMIXEL), y construir una **configuración mínima**

7. Entrenar esta configuración para andar hacia adelante

8. Probar en robot real

9. **Aplicar a Minicube-II*. Ya tenemos el modelo mecánico de los nuevos módulos, y los sabemos simular. Hay que construir la configuración mínima PYP y enseñarle a que avance, gire, se desplace lateralmetne y ruede

10. **Aplicar a robots modulares mayores**. El siguiente paso es simular la locomoción de robots modulares de muchos más módulos, y lograr que aprendan a moverse de diferentes maneras