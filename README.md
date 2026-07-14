# Open Manus Mix 3

Agente de IA autônomo estilo Open Manus, empacotado como um único APK Android nativo (Kotlin + Jetpack Compose), otimizado para o **Xiaomi Mi Mix 3** (Snapdragon 845, 6/8/10 GB RAM).

## Recursos

- **Auto-setup**: na primeira execução, baixa um modelo local (Phi-3-mini-4k Q4_K_M GGUF) automaticamente do HuggingFace. Sem intervenção manual.
- **Backend duplo** com fallback automático:
  - **xAI (Grok)** quando há chave configurada e rede disponível.
  - **llama.cpp local** (compilado via JNI) quando o xAI falha ou está sem chave.
- **Tools estilo Manus** (loop ReAct):
  - `shell` (com `su -c` se o Mi Mix 3 estiver com Magisk)
  - `file` (ler/escrever/listar dentro do sandbox)
  - `web` (search via DuckDuckGo HTML + fetch HTTP)
  - `memory` (notas persistentes em JSON)
  - `device_info` (Build, SoC, RAM, bateria)
  - `app_builder` (gera apps web e jogos completos)
  - `code_writer` (cria arquivos a partir de blocos de código)
  - `package_installer` (instala APKs via Intent)
- **Produção de apps e jogos** (auto-contida no APK):
  - **WebApps HTML/CSS/JS** servidos em WebView local
  - **PWAs** com manifest e service worker
  - **Jogos 2D Canvas** (snake, pong, plataforma, etc.)
  - **Jogos 3D Three.js** (FPS leve, simuladores)
  - Exporta **specs Flutter/React Native/Unity** (código gerado pelo agente que pode ser compilado no PC)
  - Compartilha o app gerado como URL file:// ou instala como app via `am start`
- **UI Compose** com 3 tabs: Chat, Meus Apps, Configurações.

## Requisitos

- Xiaomi Mi Mix 3 com **Android 9 ou superior** (testado em MIUI 12 baseado em Android 10).
- **~2 GB livres** para o APK + modelo local (Phi-3-mini-4k Q4 = ~2.3 GB; recomendado 6 GB de RAM).
- Para modo root: **Magisk** instalado.
- Para usar o backend xAI: chave da API xAI (cole na aba Configurações).

## Build

O projeto é Kotlin/AGP padrão. Requer JDK 17 + Android SDK 34 + NDK 26.

```bash
unzip open-manus-mix3.zip
cd open-manus-mix3
./gradlew assembleDebug
# APK sai em app/build/outputs/apk/debug/app-debug.apk
```

## Instalação no Mi Mix 3

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.fagner.openmanus/.ui.MainActivity
```

Ou copie o APK pro telefone e toque nele (ative "Fontes desconhecidas" nas configs).

## Primeira execução

1. Abre o app → tela de **Setup**.
2. Escolhe o modelo (recomendado: `Phi-3-mini-4k-instruct-q4.gguf`, ~2.3 GB).
3. Toca em **Baixar** — progresso aparece em tempo real. Pode demorar 5-20 min dependendo da rede.
4. (Opcional) Cola a chave xAI na aba **Configurações** para usar Grok como backend primário.
5. Pronto — vai direto pra aba **Chat**.

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│ UI (Jetpack Compose)                                        │
│  ├─ SetupActivity (download wizard)                         │
│  ├─ MainActivity (3 tabs)                                   │
│  │   ├─ ChatView (stream + tool calls inline)               │
│  │   ├─ AppsView (lista de apps/jogos gerados)             │
│  │   └─ SettingsView (chave, modelo, root, etc.)            │
│  └─ WebAppActivity (WebView local p/ apps gerados)          │
├─────────────────────────────────────────────────────────────┤
│ Agent Loop (ReAct)                                          │
│  ├─ Planner (LLM decide próxima ação)                       │
│  ├─ Executor (roda tool, captura resultado)                 │
│  └─ Fallback xAI → llama.cpp                                │
├─────────────────────────────────────────────────────────────┤
│ Tools                                                       │
│  shell │ file │ web │ memory │ device_info │                │
│  app_builder │ code_writer │ package_installer             │
├─────────────────────────────────────────────────────────────┤
│ LLM Backends                                                │
│  ├─ XaiClient (OkHttp + SSE)                                │
│  └─ LocalLlmClient (JNI llama.cpp, GGUF streaming)          │
├─────────────────────────────────────────────────────────────┤
│ Native (CMake + llama.cpp)                                  │
│  app/src/main/cpp/llama_jni.cpp + llama.cpp (FetchContent)  │
└─────────────────────────────────────────────────────────────┘
```

## Modelo local

Por padrão, baixa: **Phi-3-mini-4k-instruct-q4.gguf** (~2.3 GB) do repositório `microsoft/Phi-3-mini-4k-instruct-gguf` no HuggingFace.

Alternativas pré-configuradas:
- `Llama-3.2-1B-Instruct-Q4_K_M.gguf` (~750 MB) — mais rápido, menos capaz
- `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf` (~1.1 GB) — bom equilíbrio
- `Phi-3-mini-4k-instruct-q4.gguf` (~2.3 GB) — **recomendado** para o Mix 3

Todos os modelos rodam **CPU-only** (o SD 845 não tem driver OpenCL/Vulkan estável pra inferência). Espere 2-8 tokens/s em modelos 1-3B Q4.

## Limitações conhecidas

- O shell tool sem root fica restrito a `app_process`, `cmd`, e utilitários Android padrão.
- O WebView local não roda Web Bluetooth, WebUSB, ou Web MIDI (limitações do Android WebView).
- Apps gerados são **web apps** servidos localmente. Para gerar APKs Android nativos ou builds Unity, o agente exporta a árvore de arquivos e spec — você compila no PC.
- O download inicial do modelo pode falhar se a rede do Mi Mix 3 bloquear HuggingFace. Solução: baixe o `.gguf` manualmente e coloque em `/sdcard/Download/`, depois aponte o app pra esse arquivo na aba Configurações.

## Licença

MIT.
