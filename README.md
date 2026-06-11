markdown_content = """# 🧠 Proyecto de Implantación de Inteligencia Artificial en Local (On-Premise)

![Linux](https://img.shields.io/badge/OS-Linux_Ubuntu-orange?style=flat-square&logo=linux)
![Docker](https://img.shields.io/badge/Contenedores-Docker-blue?style=flat-square&logo=docker)
![Nvidia](https://img.shields.io/badge/GPU-NVIDIA_CUDA-76B900?style=flat-square&logo=nvidia)
![Python](https://img.shields.io/badge/Entorno-Python_Venv-3776AB?style=flat-square&logo=python)
![Ollama](https://img.shields.io/badge/Backend-Ollama-white?style=flat-square&logo=ollama)

## 🎯 Objetivo
El propósito de este proyecto es el despliegue de un ecosistema de Inteligencia Artificial de alto rendimiento operando de manera **100% local y aislada**. Ante la creciente necesidad de mantener la soberanía de los datos y garantizar la privacidad en entornos corporativos o laboratorios personales (homelabs), esta arquitectura elimina la dependencia de APIs de terceros (Cloud) garantizando una latencia mínima. 

Se demuestra la viabilidad de ejecutar flujos de trabajo profesionales de IA (LLMs y generación avanzada de imágenes) optimizando el rendimiento de hardware de consumo mediante técnicas de cuantización y gestión eficiente de recursos de sistema.

## 🏗️ Arquitectura del Sistema
El ecosistema opera mediante una arquitectura híbrida dividida en microservicios y entornos virtuales aislados:

1. **Backend LLM (Servicio Nativo):** Motor de inferencia (Ollama) gestionado mediante `systemd` para arranque automático y control a nivel de SO.
2. **Frontend UI (Contenedor Aislado):** Interfaz gráfica (Open WebUI) ejecutada en Docker con volúmenes persistentes para salvaguardar el histórico y configuraciones.
3. **Motor de Generación Gráfica (Entorno Virtual):** Plataforma basada en nodos (ComfyUI) ejecutada sobre un `venv` de Python independiente, con librerías PyTorch compiladas para aceleración CUDA.

## ⚙️ Tecnologías y Hardware Utilizado

### Infraestructura Lógica (Software)
* **Sistema Operativo:** Linux (Ubuntu/Debian)
* **Gestor de Contenedores:** Docker (`docker.io`)
* **Gestor de Servicios:** Systemd
* **Lenguajes y Dependencias:** Python 3.10+, Git, PyTorch (CUDA 12.1)
* **Modelos de IA:** Mistral Nemo 12B (LLM), Flux.1 Dev Q4_K_S GGUF (Generación de Imágenes)

### Infraestructura Física (Hardware)
* **CPU:** Intel i5-13600KF
* **GPU:** NVIDIA GeForce RTX 4060 Ti (16GB VRAM) - *Crítico para cargar modelos pesados sin swap a RAM.*
* **Almacenamiento:** SSD NVMe M.2 1TB

---

## 📸 Capturas del Despliegue

*(Nota: Añade tus imágenes en una carpeta `/img` en tu repositorio y descomenta estas líneas)*

<!--
| Servicio | Interfaz |
|---|---|
| **Terminal / Ollama** | ![Ollama Pull](img/ollama_pull.png) |
| **Open WebUI (Docker)** | ![Open WebUI](img/open_webui.png) |
| **ComfyUI (Nodos)** | ![ComfyUI Workflow](img/comfyui.png) |
-->

---

## 🛠️ Problemas Encontrados y Soluciones (Troubleshooting)

Un aspecto fundamental del despliegue fue la resolución de bloqueos técnicos para optimizar el rendimiento y la conectividad:

### 1. Limitación de VRAM con Modelos de Difusión Avanzados
* **Problema:** El modelo base *Flux.1 Dev* requiere una cantidad masiva de VRAM, provocando desbordamiento (OOM) en configuraciones de 16GB si se ejecuta junto a otros procesos.
* **Solución:** Se implementó una versión del modelo cuantizada a 4 bits (`Q4_K_S.gguf`), reduciendo drásticamente la huella en memoria sin pérdida perceptible de calidad. Para lograr compatibilidad, se instaló un nodo personalizado (`ComfyUI-GGUF`) clonando su repositorio dentro de la carpeta `custom_nodes` y aislando sus dependencias mediante `pip install -r requirements.txt` dentro del entorno virtual (`venv`).

### 2. Aislamiento de Red del Contenedor Frontend
* **Problema:** Por diseño de seguridad, Ollama escucha únicamente en la interfaz de bucle local (`127.0.0.1:11434`), impidiendo que el contenedor Docker de Open WebUI se comunique con el backend.
* **Solución:** Se modificó el demonio de ejecución mediante `sudo systemctl edit ollama.service` inyectando la directiva `Environment="OLLAMA_HOST=0.0.0.0"`. Tras realizar un `daemon-reload` y reiniciar el servicio, se expuso el socket a las interfaces de red locales. Posteriormente, el contenedor de Docker fue desplegado con el flag `--network host` para integrarse nativamente en la red de la máquina.

### 3. Errores de Extracción de Manifiestos de Modelos
* **Problema:** Fallos controlados durante el aprovisionamiento de modelos vía CLI (`pull model manifest: file does not exist`).
* **Solución:** Monitorización directa de los logs de la terminal y consulta del repositorio oficial de Ollama para garantizar la descarga de las nomenclaturas exactas y versiones eficientes (ej. `mistral-nemo` de 12B parámetros), validando en todo momento el cálculo del hash SHA256 durante el aprovisionamiento.

---
*Documentación técnica elaborada por Izan.*
"""

with open('/mnt/data/README.md', 'w', encoding='utf-8') as f:
    f.write(markdown_content)

print("File generated: [file-tag: /mnt/data/README.md]")
