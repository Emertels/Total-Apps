# 📺 Total-Apps • Android TV

<p align="center">
  <b>🇧🇷 Português</b> | <a href="README.en.md">🇺🇸 English</a>
</p>

<p align="center">
  <a href="https://github.com/Emertels/Total-Apps/releases"><img src="https://img.shields.io/badge/Release-v1.0.0-4caf50?style=for-the-badge" alt="Versão v1.0.0"></a>
  <a href="https://developer.android.com/tv"><img src="https://img.shields.io/badge/Android_TV-API_26+-2196f3?style=for-the-badge&logo=android&logoColor=white" alt="Android TV"></a>
  <img src="https://img.shields.io/badge/i18n-11%20Idiomas-success?style=for-the-badge" alt="11 Idiomas">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-brightgreen?style=for-the-badge" alt="Licença MIT"></a>
</p>

> **Gerenciador de aplicativos completo, ultraleve, multilíngue e 100% responsivo para Android TV, Google TV e TV Boxes.**

---

## 📋 Sobre o Projeto

**Total-Apps** é um gerenciador de aplicativos moderno, rápido e otimizado para **Android TV**, **Google TV** e **TV Boxes**, desenvolvido por **Emerson Teles**. Com foco total na **experiência via controle remoto (D-Pad)**, oferece inicialização instantânea, internacionalização completa em 11 idiomas com detecção automática e uma interface escura limpa e intuitiva.

### Evolução e Origem

Partindo da base do *Mix-Apps*, o **Total-Apps 1.0.0** foi reconstruído e aprimorado em Java puro:
- **Zero Flickering / Sem Piscar de Tela**: Alternância de idiomas em tempo real sem fechar ou reiniciar o app.
- **11 Idiomas Suportados (+ Auto)**: Detecção automática do idioma do sistema e tradução completa de menus, diálogos e notificações.
- **Detecção Dinâmica de Rede e Hardware**: IP local e endereço MAC detectados dinamicamente (compatível com Android 8 até Android 14+), além de detecção real de GPU via EGL14/GLES20.
- **Backup de APKs Preciso na Raiz**: Extração direta para `/sdcard/backup-total-apps/` com indexação automática.
- **Cache Inteligente com Auto-Atualização**: Invalidação automática de versão/tamanho nos cards via `lastUpdateTime` quando um app é atualizado externamente.
- **Hardening de Segurança**: `allowBackup="false"`, validação estrita de pacotes e comandos sem interpolação insegura de shell.
- **Deduplicação de Pacotes**: Garante que cada aplicativo apareça exatamente uma única vez na grade.
- **Ultraleve**: APK de apenas **~2,0 MB** com consumo mínimo de memória RAM.

---

## ✨ Funcionalidades Principais

| Funcionalidade | Descrição |
|---|---|
| 🌐 **Sistema Multilíngue (11 Idiomas)** | Detecção automática do sistema e troca dinâmica em tempo real sem recarregar ou piscar a tela. |
| 📦 **Backup de APK na Raiz** | Extrai o APK do aplicativo diretamente para `/sdcard/backup-total-apps/` com fallback seguro e indexação imediata. |
| 🔀 **Ordenação Inteligente** | Ordene por Padrão Original, A → Z, Z → A, Mais Recentes, Mais Antigos, Menores ou Maiores (tamanho do APK). |
| 📊 **Monitor em Tempo Real** | Relógio digital, uso de CPU, memória RAM e endereço IP local dinâmico exibidos no topo da tela. |
| 🗑️ **Desinstalação em 1 Clique** | Diálogo de confirmação elegante (Sim / Não) com suporte a desinstalação direta ou nativa do Android. |
| 🧹 **Limpeza de Cache e Dados** | Ações rápidas para limpar cache ou dados de qualquer aplicativo diretamente pelo menu. |
| 📱 **Painel de Hardware e Sistema** | Diagnóstico completo: fabricante/modelo, Android, CPU, GPU, uso de CPU, RAM, armazenamento, IP e MAC. |
| 👁️ **Visualização Modular nos Cards** | Exiba ou oculte versão e tamanho nos cards dos aplicativos com 1 toque. |
| 🎮 **Navegação D-Pad 100% Suave** | Controle remoto completo: navegação ↑ ↓ ← → com retenção de foco inteligente. |
| ⚙️ **Configurações Rápidas** | Acesse facilmente pressionando ↑ (D-Pad Cima) ou o botão ⚙️ no canto superior direito. |

---

## 🖼️ Capturas de Tela

| Grade Principal | Seletor de Idiomas | Configurações |
|:---:|:---:|:---:|
| ![Grade Principal](docs/screenshots/screen_main.png) | ![Seletor de Idiomas](docs/screenshots/screen_languages.png) | ![Configurações](docs/screenshots/screen_settings.png) |

---

## 🌐 Idiomas Suportados (Internacionalização)

O Total-Apps conta com seletor visual nativo, permitindo troca imediata ou sincronização automática com o sistema:

1. 🌐 **Padrão do Sistema (Auto)** — Detecta automaticamente o idioma da TV / TV Box
2. 🇧🇷 **Português (Brasil)**
3. 🇵🇹 **Português (Portugal)**
4. 🇺🇸 **English**
5. 🇪🇸 **Español**
6. 🇫🇷 **Français**
7. 🇮🇹 **Italiano**
8. 🇳🇱 **Nederlands**
9. 🇷🇺 **Русский**
10. 🇯🇵 **日本語**
11. 🇨🇳 **简体中文**
12. 🇰🇷 **한국어**

---

## 🔒 Segurança e Confiabilidade

- **`android:allowBackup="false"`**: Impede backups ADB não criptografados das preferências internas do app.
- **Validação de Pacotes (`isValidPackageName`)**: Rejeita caracteres inválidos ou sequências `..` antes de executar ações de desinstalação ou limpeza.
- **Execução Segura de Comandos**: Chamadas diretas com array de argumentos (`pm uninstall`, `pm clear`, `cp`) e *single-quote escaping* no fallback `su`, eliminando riscos de *command injection*.
- **Gestão Segura de Recursos**: Fechamento garantido de streams e destruição de processos em blocos `finally` (evitando vazamentos de descritores em `/proc/stat` e `getprop`).
- **Prevenção de Vazamento de UI**: O loop de atualização do cabeçalho verifica `isFinishing()` e `isDestroyed()`.

---

## 💾 Precisão de Backup (Extração de APK)

- **Destino na Raiz**:
  ```
  /sdcard/backup-total-apps/
  /storage/emulated/0/backup-total-apps/
  ```
- **Nomenclatura Limpa**: `<NomeDoApp>_v<Versão>.apk` (caracteres especiais sanitizados automaticamente).
- **Indexação Imediata**: Aciona `MediaScannerConnection` para que o arquivo apareça imediatamente em gerenciadores de arquivos.

---

## ⚙️ Menu de Configurações

Pressione **D-Pad Cima (↑)** na primeira linha de cards ou clique no botão ⚙️ no topo direito:

1. 🌐 **Idioma da Interface** — Seleção entre os 11 idiomas disponíveis ou Automático.
2. 🔀 **Ordenar Aplicativos** — Padrão, A-Z, Z-A, Mais Recentes, Mais Antigos, Menores ou Maiores.
3. 👁️ **Versão & Tamanho nos Cards** — Liga ou desliga a exibição de detalhes nos cartões.
4. 📊 **Monitor no Topo (CPU/RAM/IP)** — Exibe ou oculta a barra de métricas do sistema.
5. ⚙️ **Configurações do Android TV** — Atalho direto para as definições nativas do sistema.
6. 📱 **Informações do Dispositivo & Sistema** — Diagnóstico de hardware, GPU, memória e rede.
7. ℹ️ **Sobre o Total-Apps** — Versão `1.0.0` e resumo de funcionalidades.
8. 🚪 **Sair do Total-Apps** — Fecha o aplicativo de forma limpa.

---

## 🛠️ Especificações Técnicas

```yaml
Nome do Pacote:   com.totalapps.androidtv
Versão:           1.0.0 (versionCode 10000)
SDK Mínimo:       26 (Android 8.0 Oreo)
SDK Alvo:         29 (Android 10)
SDK Compilação:   33 (Android 13)
Arquitetura:      Universal (armeabi-v7a, arm64-v8a, x86, x86_64)
Tamanho do APK:   ~2.0 MB
Orientação:       Paisagem (Landscape 16:9)
Tema:             Dark Slate (#1a1d24)
Framework Base:   AndroidX Leanback + Java Puro Otimizado
```

### Permissões Principais

| Permissão | Finalidade |
|---|---|
| `REQUEST_INSTALL_PACKAGES` | Permitir instalação de APKs da pasta de backup |
| `REQUEST_DELETE_PACKAGES` | Desinstalação rápida de aplicativos da lista |
| `READ_EXTERNAL_STORAGE` | Leitura de armazenamento externo |
| `WRITE_EXTERNAL_STORAGE` | Gravação na pasta `/sdcard/backup-total-apps/` |
| `MANAGE_EXTERNAL_STORAGE` | Suporte completo de armazenamento em Android 11–14+ |
| `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` | Leitura dinâmica do IP local e interface de rede ativa |

---

## 🎮 Controles e Navegação (D-Pad)

| Comando | Ação |
|---|---|
| **D-Pad Esquerda / Direita** | Navegar horizontalmente entre os cards |
| **D-Pad Baixo** | Rolar a grade de aplicativos |
| **D-Pad Cima (linha 1)** | Focar no botão de Configurações ⚙️ no topo |
| **D-Pad Baixo (do botão ⚙️)** | Retornar ao último card focado |
| **OK / Enter (Card)** | Iniciar o aplicativo imediatamente |
| **Pressão Longa / Menu** | Abrir menu rápido do aplicativo (Abrir, Desinstalar, Cache, Dados, APK, Detalhes) |
| **Voltar (Back)** | Fechar diálogos abertos ou sair da barra superior |

---

## 📲 Instalação via ADB

Conecte-se à sua TV Box ou Android TV na rede local e instale:

```bash
# 1. Conectar via ADB (substitua pelo IP da sua TV)
adb connect <IP_DA_TV>:5555

# 2. Instalar o APK v1.0.0
adb -s <IP_DA_TV>:5555 install -r -d -g "Total-Apps-1.0.0.apk"

# 3. Abrir o Total-Apps
adb -s <IP_DA_TV>:5555 shell am start -n com.totalapps.androidtv/com.himedia.applications.activity.AppsGridActivity
```

---

## 📂 Estrutura do Repositório

```text
Total-Apps/
├── docs/
│   └── screenshots/             # Capturas de tela da interface
├── releases/                    # APK oficial compilado (v1.0.0)
├── AGENTS.md                    # Diretrizes do projeto (EN)
├── AGENTS.pt-BR.md              # Diretrizes do projeto (PT-BR)
├── CHANGELOG.md                 # Registro histórico de alterações
├── LICENSE                      # Licença de código aberto MIT
├── README.md                    # Documentação principal (PT-BR)
└── README.en.md                 # Documentação em inglês (EN)
```

---

## 👨‍💻 Sobre o Autor & Redes Oficiais

Desenvolvido e mantido por **Emerson Teles** (conhecido na comunidade como **Emertels**).

Entusiasta de tecnologia, informática, eletrônica, jogos, manutenção avançada de sistemas e tradução/localização técnica de softwares para Português do Brasil (PT-BR). Desenvolvedor focado em utilitários práticos, ferramentas de produtividade, automação inteligente e correções de sistema para a comunidade.

### 🌐 Conecte-se comigo & Comunidades Oficiais

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Apoiar%20Projeto-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.
