
# 🎲 Introducción a los Algoritmos de Monte Carlo

Los **algoritmos de Monte Carlo** pertenecen a la categoría de algoritmos estocásticos, donde se utiliza el **azar como herramienta computacional**.  
Estos métodos no siempre entregan una respuesta exacta, pero ofrecen **resultados aproximados con un margen de error bajo y controlado**, especialmente útiles en contextos donde una solución determinista sería demasiado costosa o compleja.

---

## ⭐ Rasgos destacados

- **Alta eficiencia**: Ejecutan rápidamente tareas que serían lentas con enfoques clásicos.
- **Resultados variables**: La misma entrada puede producir diferentes salidas debido a su naturaleza aleatoria.
- **Tolerancia al error**: Existe una posibilidad de fallo, pero se minimiza repitiendo el proceso múltiples veces.
- **Confiabilidad estadística**: Aunque no son infalibles, sus respuestas tienden a ser correctas con alta probabilidad.

---

## 📛 ¿De dónde viene el nombre "Monte Carlo"?

El nombre se inspira en el famoso casino de Mónaco, ya que estos algoritmos **emulan juegos de azar** mediante el uso de números aleatorios o pseudoaleatorios.  
Fueron diseñados para abordar situaciones donde no es posible o no vale la pena encontrar una solución exacta, por lo que se usan simulaciones para tomar decisiones o estimar resultados.

---

## 🔍 Caso ilustrativo: Estimación de π

Uno de los ejemplos más comunes de aplicación es la estimación del valor de π:

1. Se generan puntos aleatorios dentro de un cuadrado.
2. Se determina cuántos caen dentro de un círculo inscrito.
3. Se calcula π con base en la proporción de puntos en el círculo respecto al total.

Este enfoque utiliza la **probabilidad geométrica** para aproximar un valor matemático.

---

## ✅ Beneficios

- Son eficaces cuando los algoritmos tradicionales resultan lentos o inviable su implementación.
- Ideales para procesos como simulación, integración, y problemas de optimización.
- Su precisión mejora a medida que se incrementa el número de ejecuciones o muestras.

---

## ⚠️ Consideraciones o limitaciones

- No garantizan una solución exacta, solo una estimación confiable.
- Requieren **validación estadística** para medir el nivel de confianza y precisión del resultado.
- La calidad del generador de números aleatorios utilizado impacta directamente en los resultados.

---

## 📌 Ámbitos donde se aplican

- Finanzas: modelado de riesgos e inversiones
- Ciencias físicas: simulación de partículas o fenómenos naturales
- Inteligencia artificial: toma de decisiones con incertidumbre
- Juegos y motores gráficos: generación de eventos o resultados aleatorios
