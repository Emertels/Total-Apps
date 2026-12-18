# 🤖 AGENTS.md — Desenvolvimento do Total-Apps com IA

> Documentação do processo de desenvolvimento assistido por IA do projeto Total-Apps.

---

## Visão Geral

O projeto **Total-Apps** foi desenvolvido através de uma extensa colaboração de programação em par com IA usando o **Google Antigravity (AGY)** — um assistente de codificação agêntico. Todo o pipeline de modificação, desde a engenharia reversa até o deploy e testes em hardware real, foi executado através de conversação em linguagem natural com testes iterativos contínuos em uma TV Box conectada via ADB.

---

## 🧠 Agente de IA

| Propriedade | Valor |
|---|---|
| **Plataforma** | Google Antigravity (AGY) |
| **Modelos Utilizados** | Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini 3.8 Flash, Claude Opus 4.6 |
| **Função** | Engenharia reversa, refatoração em Java puro, arquitetura de UI e deploy |
| **Modo de Interação** | Conversação em linguagem natural em Português Brasileiro |
| **Ambiente de Testes** | TV Box Android TV real em `192.168.1.227:5555` via rede local |

---

## 🔧 O Que o Agente de IA Fez

### 1. Engenharia Reversa e Análise de Bytecode
- Decompilou o APK original com Apktool.
- Analisou o bytecode Dalvik (`smali`) para mapear fluxos de execução, fragmentos Leanback e IDs de recursos (`public.xml`).
- Migrou rotinas críticas do `smali` para classes Java dedicadas, eliminando erros de verificação do Dalvik (`VerifyError`).

### 2. Sistema Multilíngue em Tempo Real (Zero Flickering)
- **11+ Idiomas Implementados**: Detecção automática (Auto), Português (Brasil), Português (Portugal), Inglês, Espanhol, Francês, Italiano, Holandês, Russo, Japonês, Chinês e Coreano.
- **Eliminação de Reinicialização de Tela**: Substituiu chamadas disruptivas como `activity.recreate()` por atualização dinâmica in-place (`applyLocale()`, `updateTitleWithCount()`, `refreshGrid()`). O app não pisca a tela, não fecha e atualiza a interface imediatamente ao selecionar um idioma.

### 3. Correção de Ícones Duplicados
- Identificou a causa-raiz da duplicação de emojis nas opções de Configurações (`⚙️ ⚙️`, `📱 📱`, `ℹ️ ℹ️`, `🚪 🚪`).
- Removeu prefixos redundantes de emoji das tabelas de tradução em `AppMenuHelper.java`, garantindo que cada item do menu apresente exatamente um único ícone uniforme.

### 4. Precisão do Sistema de Backup na Raiz
- Padronizou a extração de APKs para o diretório raiz absoluto:
  `/sdcard/backup-total-apps/` e `/storage/emulated/0/backup-total-apps/`.
- Adicionou fallback resiliente com criação de diretórios via Shell (`mkdir -p`, `chmod 777`).
- Implementou indexação com `MediaScannerConnection` para que os APKs apareçam de imediato nos gerenciadores de arquivos da TV Box.

### 5. Deduplicação Rigorosa de Aplicativos na Grade
- Implementou filtragem com `HashSet` de nomes de pacote durante a ordenação, impedindo que aplicativos duplicados fossem renderizados na tela inicial.

### 6. Pipeline de Compilação e Assinatura
- Desenvolveu scripts em PowerShell (`build_all_4.ps1`) para orquestrar compilação Java (`javac`), reconstrução Smali (`apktool`), fusão de DEX (`D8`) e assinatura digital moderna (`uber-apk-signer` v2 + v3).
- Geração automática das 4 variantes visuais organizadas na pasta `releases/`.

### 7. Testes e Validação em Hardware Real
- Conexão e streaming de instalação direto na TV Box física via ADB (`192.168.1.227:5555`).
- Envio automatizado de eventos de D-Pad (`adb shell input keyevent`) e captura de telas (`screencap`) para verificação visual e comportamental em tempo real.

---

## 📊 Estatísticas do Projeto

| Métrica | Valor |
|---|---|
| **Versão Final** | 1.0.0 |
| **Tamanho Médio do APK** | ~2.0 MB |
| **Tempo de Resposta ao D-Pad** | Instantâneo (< 16ms / 60 FPS) |
| **Idiomas Nativamente Integrados** | 12 opções (Auto + 11 idiomas) |
| **Pasta de Backup Padronizada** | `/sdcard/backup-total-apps/` |

---

<p align="center">
  <b>Total-Apps</b> • Documentação de Desenvolvimento Agêntico IA
</p>
