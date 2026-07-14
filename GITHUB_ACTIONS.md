# Build automático via GitHub Actions

Você está sem PC. Este projeto vem com um workflow pronto que **compila o APK na nuvem do GitHub de graça**. Você só precisa de:

- Conta no GitHub (criar pelo app ou navegador do celular)
- Navegador do celular (Mi Mix 3)

## Passo a passo (tudo pelo celular)

### 1. Criar repositório no GitHub
- Acesse https://github.com/new pelo navegador do Mi Mix 3
- Nome: `open-manus-mix3`
- Visibilidade: **Public** (necessário para Actions grátis em conta pessoal)
- **Não** marque "Add a README", "Add .gitignore" ou "Choose a license"
- Toque em "Create repository"

### 2. Subir os arquivos
- Na página do repositório recém-criado, toque em **"uploading an existing file"** (link abaixo do botão de arquivos)
- No celular, isso abre o gerenciador de arquivos
- **Extraia o zip do projeto** que você recebeu em `/sdcard/Download/` (use o app "Files" do Mi Mix 3 ou o ZArchiver)
- Selecione **todos os arquivos e pastas** da pasta `open-manus-mix3/` extraída
  - ⚠️ Não selecione a pasta `open-manus-mix3` em si, mas **seu conteúdo** (vai aparecer a estrutura `app/`, `gradle/`, `README.md` etc. na lista de upload)
- Aguarde o upload completar (pode demorar uns 2-3 min dependendo da conexão)
- Toque em **"Commit changes"**

### 3. Rodar o workflow
- Toque na aba **"Actions"** do repositório
- Toque no workflow **"Build Open Manus Mix 3 APK"** na lista à esquerda
- Toque no botão **"Run workflow"** → **"Run workflow"** (verde)
- Aguarde 3-8 min enquanto compila (a primeira vez baixa SDK + NDK + llama.cpp, ~700 MB total)

### 4. Baixar o APK
- Quando aparecer ✓ verde no run, toque nele
- Role até o final → seção **"Artifacts"**
- Toque em **"open-manus-mix3-apk"** para baixar (o GitHub empacota em .zip)
- Extraia o zip → o `open-manus-mix3-debug.apk` está dentro
- Toque no APK no gerenciador de arquivos → o Android pergunta se permite instalar de fonte desconhecida → autorize e instale

## Limites da conta gratuita

- 2.000 min/mês de build (cada build consome ~8-10 min, então dá ~200 builds/mês)
- Armazenamento de artifacts: 500 MB
- Você pode re-rodar o workflow quantas vezes quiser

## O que o workflow faz

1. Instala JDK 17, Android SDK 34, NDK 26
2. Cacheia Gradle para builds mais rápidos
3. Roda `./gradlew assembleDebug` → gera `app/build/outputs/apk/debug/app-debug.apk`
4. Renomeia para `open-manus-mix3-debug.apk` (mais amigável)
5. Publica como artifact para download
