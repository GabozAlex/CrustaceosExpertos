Descripción del Proyecto

El Sistema de Reconocimiento de Petrolisthes es una aplicación especializada desarrollada por estudiantes de la Universidad de Oriente (UDO-NE) en el marco de la asignatura de Sistemas Expertos. El objetivo principal es la identificación automatizada y precisa de ocho (8) especies distintas del género de crustáceos Petrolisthes, un grupo clave en los ecosistemas marinos.

Este proyecto representa una integración exitosa entre el conocimiento experto en Carcinología y las capacidades de Inteligencia Artificial (IA), proporcionando una herramienta invaluable para investigadores, biólogos marinos y entusiastas.

🧠 Tecnología y Metodología (Núcleo Experto)
El sistema se basa en una arquitectura de IA robusta para asegurar la máxima precisión diagnóstica:

Motor de Predicción: Utiliza un modelo de Red Neuronal Profunda (Modelo Keras) para procesar las características de la especie.

Metodología IDEAL: El desarrollo siguió la metodología IDEAL (Identificación, Diseño, Ejecución, Análisis, Lectura), asegurando la validación científica de los resultados.

Precisión: El modelo ha demostrado una precisión promedio superior al 95% en la identificación de las 8 especies objetivo, validado con claves taxonómicas oficiales.

🖥️ Arquitectura y Funcionamiento (Clasificación Ascendente)
La solución está implementada en una aplicación de escritorio (utilizando Tkinter para la interfaz gráfica) que guía al usuario paso a paso en el proceso de identificación:

Inicio Interactivo: Ejecución de la aplicación a través de interfaz.py.

Cuestionario Dinámico: El usuario responde a un cuestionario de 23 preguntas de tipo Sí/No, diseñadas en colaboración con expertos en carcinología.

Recolección de Datos: Las respuestas se traducen a un vector binario (1/0) que representa el patrón de características morfológicas y ecológicas.

Predicción: El vector binario alimenta el Motor de Predicción (Red Neuronal), que procesa las respuestas.

Resultado Final: La interfaz muestra la especie predicha con alta confianza.

🔬 Impacto y Relevancia Académica
Interdisciplinariedad: Demuestra la aplicación práctica de la Informática (Redes Neuronales, Sistemas Expertos) para resolver problemas complejos en la Biología Marina.

Automatización de la Taxonomía: Ofrece una solución rápida y consistente a un proceso que tradicionalmente depende de claves dicotómicas manuales y el juicio experto.

Validación Científica: El proyecto cuenta con el aval y la colaboración de profesores de la Escuela de Ciencias Aplicadas al Mar (ECAM), garantizando la rigurosidad de los datos y el modelo.
