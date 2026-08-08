

# Introducción

Este proyecto es un sistema de clasificación inteligente de contenedores de basura embebido en 5G basado en YOLOv3. El contenedor tiene dos opciones: se puede conectar a una cámara USB local para obtener imágenes, o a una red 5G para obtener imágenes de una webcam. Debes obtener la dirección IP y el puerto de la cámara 5G con antelación.  


![](/picture/2.png)

La imagen anterior muestra la interfaz de detección simple del contenedor.
# Requisitos

| sistema operativo | Ubuntu 18.04 LTS                            |
| -------- | ------------------------------------------- |
| CPU      | Intel i7-6700U + 8GB                         |
| GPU      | GTX 1080Ti, 12GB RAM                       |
| plataforma de desarrollo | pycharm + keil5 (python3 + c51)             |
| placa de desarrollo   | STC89C52RC                                  |

Para instalar las bibliotecas dependientes de Python, usa el siguiente comando:

```python
pip3 install -r requirements.txt
```

Si deseas portar el proyecto a tu propia computadora, debes modificar la ruta de acceso relevante en el archivo `cap.py` y la ruta (PATH) del puerto serial USB.  
Es necesario grabar previamente el código del microcontrolador en un microcontrolador 51, así como configurar cómo conectar el servidor a través del puerto serial.  

![](/picture/1.jpg)

La figura muestra el diagrama de bloques del sistema completo, el cual requiere dos servomotores digitales, una cámara industrial, un módulo estabilizador de voltaje de 5V, un módulo de alimentación y un módulo mínimo de microcontrolador.  

# Entrenamiento

**Iniciar Entrenamiento:** `python3 train.py` para comenzar el entrenamiento después de descargar el conjunto de datos.

**Reanudar Entrenamiento:** `python3 train.py --resume` para reanudar el entrenamiento desde `weights/xxx.pt`

![](/picture/chart.png)

La figura muestra la curva de pérdida de entrenamiento.

# Conjunto de Datos

Recolectamos más de 1.000 conjuntos de datos de categorías comunes de basura, incluyendo metal, plástico, papel y vidrio, y obtuvimos decenas de miles de imágenes mediante aumento de datos.  

![](train_batch0.jpg)

Hay aproximadamente 300 imágenes en cada categoría.

#



```
pip3 install -r requirements.txt
```



# Entrenamiento

##### Inicio del Entrenamiento:

```python
python3 train.py
```

![](/picture/chart.png)




![](/pictute/1.jpg)



#
