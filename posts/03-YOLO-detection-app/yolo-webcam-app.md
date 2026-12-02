---
title: "Detección de objetos en tiempo real en el navegador con WebGPU"
description: "Arquitectura 100 % client-side con Vite, Transformers.js y aceleración gráfica para usar desde webcam o móvil sin backend."
date: "2026-12-02"
categories: [Computer Vision, WebGPU, JavaScript]
image: "yolo.png"
---

## 🚀 Probar la aplicación en vivo

👉 **[Abrir la webapp en Vercel](https://yolo-webcam-app.vercel.app/)** *(recomendado abrir en un navegador compatible con WebGPU o con permisos de cámara HTTPS)*

---

## 💡 ¿Por qué hacerlo 100 % en el cliente?

En lugar de enviar fotogramas de vídeo a un servidor externo, esta aplicación ejecuta la inferencia directamente en el dispositivo del usuario:

- **Privacidad y baja latencia:** el flujo de vídeo de la cámara nunca sale del navegador.
- **Sin costes de servidor:** al ser una aplicación estática desplegada en Vercel, no requiere GPUs en la nube ni APIs de pago.
- **Aceleración WebGPU con respaldo:** aprovecha la GPU del navegador cuando está disponible y mantiene el control de FPS y umbral de confianza en tiempo real.

---

## 🛠️ Arquitectura y retos técnicos

El proyecto está construido con **Vite** y **`@huggingface/transformers`**, combinando un elemento `<video>` para la captura y un `<canvas>` superpuesto para dibujar las cajas delimitadoras y etiquetas:

1. **Evitar bloqueos de interfaz:** la inferencia se ejecuta sin solaparse mediante un control de estado (`isInferring`) mientras el `canvas` redibuja con fluidez.
2. **Optimización de memoria y rendimiento:** limitar la resolución de captura y espaciar el bucle resulta clave, especialmente en dispositivos móviles con menos memoria o drivers gráficos más estrictos.
3. **Despliegue con HTTPS:** los navegadores exigen contexto seguro (`HTTPS`) para acceder a la cámara, lo que encaja de forma natural con Vercel y GitHub.

---

## 📂 Código y documentación

Puedes revisar el código fuente y la configuración completa en el repositorio de GitHub:
[github.com/gabriel-sanchez-data/yolo-webcam-app](https://github.com/gabriel-sanchez-data/yolo-webcam-app)