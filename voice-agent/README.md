# 🎙️ VoiceAgent — Agente de Voz Conversacional Mínimo

> Python puro · asyncio · Sin frameworks de voz · Arquitectura observable

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-En%20Desarrollo-yellow.svg)]()

---

## 🎯 Objetivo

Construir un agente de voz conversacional **desde cero en Python puro** para entender
la arquitectura interna de frameworks como Pipecat y LiveKit Agents.

```
Micrófono → VAD → STT → LLM → TTS → Altavoz
```

Cada etapa es un módulo independiente conectado mediante **colas asyncio**,
lo que hace el sistema completamente observable y modificable.

---

## 🏗️ Arquitectura

```
voice-agent/
├── src/
│   ├── core/
│   │   ├── pipeline.py      # Orquestador principal del loop
│   │   └── state.py         # Estado compartido de la conversación
│   ├── audio/
│   │   ├── capture.py       # Captura micrófono + VAD
│   │   └── playback.py      # Reproducción de audio
│   ├── stt/
│   │   └── whisper_stt.py   # Speech-to-Text (Whisper local)
│   ├── llm/
│   │   └── chat.py          # Cliente LLM (OpenAI / Ollama)
│   ├── tts/
│   │   └── synthesizer.py   # Text-to-Speech
│   └── api/
│       └── server.py        # FastAPI + WebSockets (frontend)
├── frontend/
│   └── index.html           # Panel de monitoreo en tiempo real
├── tests/
│   ├── test_pipeline.py
│   ├── test_stt.py
│   └── test_tts.py
├── issues/                  # Backlog del agente (metodología AFK)
├── ralph/                   # Scripts del agente autónomo
│   ├── prompt.md
│   └── once.sh
├── .qwen/
│   └── skills/
│       └── tdd/             # Skill de TDD para Qwen Code
├── pyproject.toml
└── README.md
```

---

## 🤖 Flujo de Trabajo con Qwen Code (AFK Agent Methodology)

Este proyecto sigue la metodología **AFK Agent** descrita por Matt Pocock en
[AI Hero](https://www.aihero.dev/running-your-afk-agent-a9l1u).

### ¿Qué es el flujo AFK?

En lugar de escribir código directamente, el desarrollador:

1. **Escribe issues** claras en `issues/` (el backlog)
2. **Ejecuta el agente** con `bash ralph/once.sh`
3. **Observa** cómo el agente elige una tarea, escribe tests, implementa y hace commit
4. **Interviene** (Human-in-the-Loop) cuando el agente se equivoca
5. **Refina** los prompts e issues según lo observado

### Adaptación a Qwen Code (gratuito)

Dado que **Claude Code es de pago**, este proyecto usa **Qwen Code** (gratuito)
como herramienta principal. Las adaptaciones son:

| Componente Original | Adaptación Qwen |
|--------------------|-----------------|
| `.claude/skills/` | `.qwen/skills/` |
| `claude` CLI | `qwen` CLI |
| `--permission-mode acceptEdits` | `--auto-approve` |
| Issues en `issues/*.md` | Mismo formato ✅ |
| `ralph/prompt.md` | Mismo formato ✅ |

### Cómo ejecutar el agente

```bash
# Instalar Qwen Code
npm install -g @qwen-ai/qwen-code

# Correr el agente en una issue
bash ralph/once.sh

# Ver qué hizo
git log --oneline -5
```

### Skills configuradas

- **`/tdd`** — Test-Driven Development: escribe el test primero, luego implementa
- **`/explore`** — Exploración del repo antes de tocar código

---

## ⚡ Instalación

```bash
# Clonar
git clone https://github.com/TU_USUARIO/voice-agent.git
cd voice-agent

# Instalar dependencias
pip install -e ".[dev]"

# Configurar variables de entorno
cp .env.example .env
# Edita .env con tus API keys
```

### Variables de entorno

```env
OPENAI_API_KEY=sk-...          # Para LLM y STT en la nube
OLLAMA_BASE_URL=http://localhost:11434  # Para LLM local
TTS_ENGINE=pyttsx3             # pyttsx3 | coqui | elevenlabs
STT_ENGINE=whisper             # whisper | deepgram
```

---

## 🚀 Uso

```bash
# Iniciar el agente de voz
python -m src.core.pipeline

# Iniciar con panel web de monitoreo
python -m src.api.server
# Luego abrir http://localhost:8000
```

---

## 🧪 Tests

```bash
# Correr todos los tests
pytest

# Con cobertura
pytest --cov=src --cov-report=html
```

---

## 📋 Backlog (Issues)

Las tareas están en `issues/`. El agente las procesa en este orden de prioridad:

1. 🐛 **Bugfixes**
2. 🏗️ **Infraestructura** (tests, tipos, CI)
3. 🎯 **Tracer bullets** (prueba de concepto end-to-end)
4. ✨ **Features**
5. 🧹 **Refactors / Polish**

Ver issues abiertas en GitHub → [Issues](../../issues)

---

## 📚 Referencias

- [AI Hero — Running Your AFK Agent](https://www.aihero.dev/running-your-afk-agent-a9l1u)
- [Pipecat — Voice AI Framework](https://github.com/pipecat-ai/pipecat)
- [LiveKit Agents](https://github.com/livekit/agents)
- [Whisper — OpenAI STT](https://github.com/openai/whisper)

---

## 📄 Licencia

MIT — Ver [LICENSE](LICENSE)
