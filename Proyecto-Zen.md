# Introducción

Frikear con el simulador Mujoco para que las **configuraciones mínimas** de un robot modular aprendan a caminar, y posteriormente implementarlo en un robot real

# Configuraciones mínimas

* [Minicube](https://www.iearobotics.com/wiki/index.php?title=MiniCube)

# Modulos Y1

* [Módulos Y1](https://iearobotics.com/wiki/index.php?title=M%C3%B3dulos_Y1). Estos fueron los módulos originales
* [Módulos Repyz](https://iearobotics.com/wiki/index.php?title=M%C3%B3dulos_REPYZ). Versión especial para ser impresa en 3D

# Planificación

1. **Simulación de la configuración PP (Minicube-I) usando "cajas"**. ¿Qué patrón de movimiento se genera?. Hay que recompensar el movimiento en línea recta, y penalizar las desviaciones. Gana el que mayor avance consiga

2. Obtener las posiciones de los servos en cada instante de tiempo
3. Probar esa secuencia en un robot real básico. El controlador simplemente enviará las posiciones de los servos. No hay realimentación todavía. La idea es comprobar que la simulación se puede llevar a la realidad y resaltar los probelmas que tiene el no usar realimentación: en principio funciona, pero depende de la superficie empleada
4. Simulación de la configuración PP (Minicube-II) usando el modelo 3D de los módulos Y1. Que aprendan a andar
5. Probar en robot real. Todavía sin realimentación
6. Localizar los servos que utiliza el robot duck (DYNAMIXEL), y construir una configuración mínima. Habrá que diseñar unos módulos específicos con ellos
7. Entrenar esta configuración para andar hacia adelante
8. Probar en robot real

