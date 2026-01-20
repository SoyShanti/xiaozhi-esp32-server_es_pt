[![Banners](docs/images/banner1.png)](https://github.com/xinnan-tech/xiaozhi-esp32-server)

<h1 align="center">Servicio Backend Xiaozhi xiaozhi-esp32-server</h1>

<p align="center">
Este proyecto se basa en la teoría y tecnología de inteligencia simbiótica hombre-máquina para desarrollar sistemas de hardware y software de terminales inteligentes<br/>proporcionando servicios de backend para el proyecto de hardware inteligente de código abierto
<a href="https://github.com/78/xiaozhi-esp32">xiaozhi-esp32</a><br/>
Implementado utilizando Python, Java y Vue de acuerdo con el <a href="https://ccnphfhqs21z.feishu.cn/wiki/M0XiwldO9iJwHikpXD5cEx71nKh">Protocolo de Comunicación Xiaozhi</a><br/>
Soporte para protocolo MQTT+UDP, protocolo Websocket, punto de acceso MCP, reconocimiento de huella de voz y base de conocimientos
</p>

<p align="center">
<a href="./docs/FAQ.md">Preguntas Frecuentes</a>
· <a href="https://github.com/xinnan-tech/xiaozhi-esp32-server/issues">Reportar Problemas</a>
· <a href="./README.md#documentaci%C3%B3n-de-despliegue">Docs de Despliegue</a>
· <a href="https://github.com/xinnan-tech/xiaozhi-esp32-server/releases">Notas de Versión</a>
</p>

<p align="center">
  <a href="./README.md"><img alt="README en Español" src="https://img.shields.io/badge/Español-DBEDFA"></a>
  <a href="./README_zh.md"><img alt="简体中文版自述文件" src="https://img.shields.io/badge/简体中文-DFE0E5"></a>
  <a href="./README_en.md"><img alt="README in English" src="https://img.shields.io/badge/English-DFE0E5"></a>
  <a href="./README_vi.md"><img alt="Tiếng Việt" src="https://img.shields.io/badge/Tiếng Việt-DFE0E5"></a>
  <a href="./README_de.md"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DFE0E5"></a>
  <a href="https://github.com/xinnan-tech/xiaozhi-esp32-server/releases">
    <img alt="GitHub Contributors" src="https://img.shields.io/github/v/release/xinnan-tech/xiaozhi-esp32-server?logo=docker" />
  </a>
  <a href="https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/LICENSE">
    <img alt="GitHub pull requests" src="https://img.shields.io/badge/license-MIT-white?labelColor=black" />
  </a>
  <a href="https://github.com/xinnan-tech/xiaozhi-esp32-server">
    <img alt="stars" src="https://img.shields.io/github/stars/xinnan-tech/xiaozhi-esp32-server?color=ffcb47&labelColor=black" />
  </a>
</p>

<p align="center">
Liderado por el Equipo del Profesor Siyuan Liu (Universidad de Tecnología del Sur de China)
</br>
刘思源教授团队主导研发（华南理工大学）
</br>
<img src="./docs/images/hnlg.jpg" alt="Universidad de Tecnología del Sur de China" width="50%">
</p>

---

## Usuarios Objetivo 👥

Este proyecto requiere dispositivos de hardware ESP32 para funcionar. Si ha comprado hardware relacionado con ESP32, se ha conectado con éxito al servicio backend desplegado por Brother Xia, y desea construir su propio servicio backend `xiaozhi-esp32` de forma independiente, entonces este proyecto es perfecto para usted.

¿Quiere ver los efectos de uso? Haga clic en los videos a continuación 🎥

<table>
  <tr>
    <td>
        <a href="https://www.bilibili.com/video/BV1FMFyejExX" target="_blank">
         <picture>
           <img alt="Sensación de velocidad de respuesta" src="docs/images/demo9.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1vchQzaEse" target="_blank">
         <picture>
           <img alt="Secretos de optimización de velocidad" src="docs/images/demo6.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1C1tCzUEZh" target="_blank">
         <picture>
           <img alt="Escenarios médicos complejos" src="docs/images/demo1.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1zUW5zJEkq" target="_blank">
         <picture>
           <img alt="Entrega de comandos MQTT" src="docs/images/demo4.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1Exu3zqEDe" target="_blank">
         <picture>
           <img alt="Reconocimiento de huella de voz" src="docs/images/demo14.png" />
         </picture>
        </a>
    </td>
  </tr>
  <tr>
    <td>
        <a href="https://www.bilibili.com/video/BV1pNXWYGEx1" target="_blank">
         <picture>
           <img alt="Control de electrodomésticos" src="docs/images/demo5.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1ZQKUzYExM" target="_blank">
         <picture>
           <img alt="Punto de acceso MCP" src="docs/images/demo13.png" />
         </picture>
        </a>
    </td>
    <td>
      <a href="https://www.bilibili.com/video/BV1TJ7WzzEo6" target="_blank">
         <picture>
           <img alt="Tareas multi-instrucción" src="docs/images/demo11.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1VC96Y5EMH" target="_blank">
         <picture>
           <img alt="Reproducción de música" src="docs/images/demo7.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1Z8XuYZEAS" target="_blank">
         <picture>
           <img alt="Plugin de clima" src="docs/images/demo8.png" />
         </picture>
        </a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://www.bilibili.com/video/BV12J7WzBEaH" target="_blank">
         <picture>
           <img alt="Interrupción en tiempo real" src="docs/images/demo10.png" />
         </picture>
        </a>
    </td>
    <td>
      <a href="https://www.bilibili.com/video/BV1Co76z7EvK" target="_blank">
         <picture>
           <img alt="Reconocimiento de objetos por foto" src="docs/images/demo12.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV1CDKWemEU6" target="_blank">
         <picture>
           <img alt="Timbre de voz personalizado" src="docs/images/demo2.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV12yA2egEaC" target="_blank">
         <picture>
           <img alt="Comunicación en cantonés" src="docs/images/demo3.png" />
         </picture>
        </a>
    </td>
    <td>
        <a href="https://www.bilibili.com/video/BV17LXWYvENb" target="_blank">
         <picture>
           <img alt="Reporte de noticias" src="docs/images/demo0.png" />
         </picture>
        </a>
    </td>
  </tr>
</table>

---

## Advertencias ⚠️

1. Este proyecto es software de código abierto. Este software no tiene relación comercial con ningún proveedor de servicios API de terceros (incluyendo, pero no limitado a, reconocimiento de voz, modelos de lenguaje grande (LLM), síntesis de voz, etc.) con los que se conecta, y no ofrece ninguna garantía de calidad de servicio o seguridad financiera. Se recomienda que los usuarios prioricen proveedores con licencias comerciales relevantes y lean atentamente sus acuerdos de servicio y políticas de privacidad. Este software no aloja claves de cuenta, no participa en flujos de fondos y no asume el riesgo de pérdida de fondos de recarga.

2. La funcionalidad de este proyecto no está completa y no ha pasado la evaluación de seguridad de red. Por favor, no lo use en entornos de producción. Si despliega este proyecto con fines de aprendizaje en un entorno de red pública, asegúrese de aplicar las medidas de protección necesarias.

---

## Documentación de Despliegue

![Banners](docs/images/banner2.png)

Este proyecto ofrece dos métodos de despliegue. Por favor, elija según sus necesidades específicas:

#### 🚀 Selección del Método de Despliegue
| Método de Despliegue | Características | Escenarios Aplicables | Docs de Despliegue | Requisitos de Configuración | Tutoriales en Video | 
|---------|------|---------|---------|---------|---------|
| **Instalación Simplificada** | Diálogo inteligente, gestión de un solo agente | Entornos de baja configuración, datos en archivos config, sin base de datos | [① Versión Docker](./docs/Deployment.md#modo-1-docker-solo-ejecuci%C3%B3n-de-server) / [② Código Fuente](./docs/Deployment.md#modo-2-despliegue-de-c%C3%B3digo-fuente-local-solo-ejecuci%C3%B3n-de-server)| 2 núcleos 4GB con `FunASR`, 2 núcleos 2GB con solo APIs | - | 
| **Instalación de Módulo Completo** | Diálogo, gestión multiusuario/agente, operación de interfaz de consola inteligente | Experiencia completa, datos en base de datos |[① Versión Docker](./docs/Deployment_all.md#modo-1-docker-ejecuci%C3%B3n-de-todos-los-m%C3%B3dulos) / [② Código Fuente](./docs/Deployment_all.md#modo-2-despliegue-de-c%C3%B3digo-fuente-local-ejecuci%C3%B3n-de-todos-los-m%C3%B3dulos) / [③ Tutorial Update Automático](./docs/dev-ops-integration.md) | 4 núcleos 8GB con `FunASR`, 2 núcleos 4GB con solo APIs| [Tutorial de inicio de código fuente local](https://www.bilibili.com/video/BV1wBJhz4Ewe) | 

> 💡 Nota: A continuación se muestra una plataforma de prueba desplegada con el código más reciente. Puede grabarla y probarla si es necesario. Usuarios concurrentes: 6, los datos se borrarán diariamente.

```
Dirección de la Consola de Control Inteligente: https://2662r3426b.vicp.fun
Dirección de la Consola de Control (H5): https://2662r3426b.vicp.fun/h5/index.html

Herramienta de Prueba de Servicio: https://2662r3426b.vicp.fun/test/
Dirección de Interfaz OTA: https://2662r3426b.vicp.fun/xiaozhi/ota/
Dirección de Interfaz Websocket: wss://2662r3426b.vicp.fun/xiaozhi/v1/
```

#### 🚩 Descripción de Configuración y Recomendaciones
> [!Note]
> Este proyecto ofrece dos esquemas de configuración:
> 
> 1. `Configuración Gratuita de Nivel de Entrada`: Adecuada para uso personal y doméstico, todos los componentes utilizan soluciones gratuitas.
> 
> 2. `Configuración de Streaming`: Adecuada para demostraciones, capacitación, escenarios con más de 2 usuarios concurrentes. Utiliza tecnología de streaming para una respuesta más rápida.
> 
> Desde la versión `0.5.2`, el proyecto soporta streaming. Comparado con versiones anteriores, la respuesta mejora en `2.5 segundos`.

| Módulo | Configuración Gratuita Nivel Entrada | Configuración de Streaming |
|:---:|:---:|:---:|
| ASR | FunASR (Local) | 👍 XunfeiStreamASR (讯飞流式) |
| LLM | glm-4-flash (智谱) | 👍 qwen-flash (阿里百炼) |
| VLLM | glm-4v-flash (智谱) | 👍 qwen2.5-vl-3b-instruct (阿里百炼) |
| TTS | ✅ LinkeraiTTS (灵犀流式) | 👍 HuoshanDoubleStreamTTS (火山流式) |
| Intención | function_call | function_call |
| Memoria | mem_local_short | mem_local_short |

#### 🔧 Herramientas de Prueba
| Herramienta | Ubicación | Uso | Función |
|:---:|:---|:---:|:---:|
| Prueba interacción audio | main > xiaozhi-server > test > test_page.html | Abrir con Chrome | Prueba reproducción y recepción de audio |
| Prueba respuesta modelo 1 | main > xiaozhi-server > performance_tester.py | `python performance_tester.py` | Prueba velocidad ASR, LLM, TTS |
| Prueba respuesta modelo 2 | main > xiaozhi-server > performance_tester_vllm.py | `python performance_tester_vllm.py` | Prueba velocidad VLLM |

---
## Características ✨
### Implementado ✅
| Módulo | Descripción |
|:---:|:---|
| Arquitectura | Basada en [puerta de enlace MQTT+UDP](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/mqtt-gateway-integration.md), WebSocket y HTTP |
| Interacción voz | ASR/TTS en streaming, VAD, soporte multilingüe |
| Huella de voz | Registro y reconocimiento de usuarios en tiempo real |
| Diálogo inteligente | Múltiples modelos LLM soportados |
| Percepción visual | Modelos VLLM para interacción multimodal |
| Intención | Reconocimiento por LLM y Function Call |
| Memoria | Corto plazo local e interfaz mem0ai |
| Conocimientos | Soporte RAGFlow para respuestas precisas |
| Comandos | Entrega de comandos MCP vía MQTT a ESP32 |
| Herramientas | Protocolos IOT, MCP y funciones personalizadas |
| Gestión | Interfaz web para configuración; soporta Chino, Inglés y Español |
| Despliegue | Docker y manual con gestión de configuraciones |
| Plugins | Extensión de funciones y carga en caliente |

### En Desarrollo 🚧
Para ver el progreso: [clic aquí](https://github.com/users/xinnan-tech/projects/3)

---

## Ecosistema 👬
Proyecto relacionado: [Excelente Ecosistema](https://github.com/78/xiaozhi-esp32?tab=readme-ov-file#related-open-source-projects)

---

## Plataformas y Componentes Soportados 📋
### Modelos de Lenguaje (LLM)
Soporta Alibaba Bailian, Volcano Engine, DeepSeek, Zhipu, Gemini, iFLYTEK, Ollama, Dify, FastGPT, Coze, Xinference, HomeAssistant, y cualquier plataforma compatible con la interfaz OpenAI.

### Modelos de Visión (VLLM)
Soporta Alibaba Bailian, Zhipu ChatGLMVLLM y cualquier plataforma compatible con OpenAI.

### Síntesis de Voz (TTS)
EdgeTTS, iFLYTEK, Volcano Engine, Tencent Cloud, Alibaba Cloud, CosyVoice, SiliconFlow, TTS302AI, CozeCnTTS, GizwitsTTS, ACGNTTS, OpenAI TTS, Minimax, FishSpeech, GPT_SOVITS, etc.

---

## Créditos 🙏
Agradecimientos especiales a Bailing, Tenclass, Xuanfeng Technology, huangjunsen, Huiyuan Design, Xi'an Qinren Information Technology y todos los colaboradores de código.
# xiaozhi-esp32-server_es_pt
