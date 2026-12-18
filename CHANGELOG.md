# Changelog

Todas as mudanças notáveis do **Total-Apps** serão documentadas neste arquivo.

## [1.0.0] - 2026-12-18

### Adicionado
- Gerenciador de aplicativos completo, leve (~2 MB) e otimizado para **Android TV**, **Google TV** e **TV Boxes** com navegação fluida por D-Pad.
- Suporte a **11 idiomas** com detecção automática do sistema e troca em tempo real sem reiniciar ou piscar a tela (`pt-BR`, `pt-PT`, `en`, `es`, `fr`, `it`, `nl`, `ru`, `ja`, `zh`, `ko`).
- Backup/extração de APKs diretamente para `/sdcard/backup-total-apps/` com fallback seguro e indexação automática via `MediaScannerConnection`.
- Monitor em tempo real no topo com relógio digital, uso de CPU, RAM e IP local dinâmico.
- Painel de informações de dispositivo e hardware (modelo, Android, CPU, GPU via EGL14/GLES20, RAM, armazenamento, IP dinâmico e MAC real).
- Ordenação inteligente (Padrão, A-Z, Z-A, Mais Recentes, Mais Antigos, Menores e Maiores por tamanho de APK).
- Exibição modular de versão e tamanho nos cards com invalidação automática de cache via `lastUpdateTime`.
- Ações rápidas por app: abrir, desinstalar, limpar cache, limpar dados, extrair APK e detalhes técnicos.
- Deduplicação estrita de pacotes na grade.
- Tema escuro nativo (`#1a1d24`) com ícone moderno para Leanback.

### Segurança e Melhorias
- Definido `android:allowBackup="false"` no `AndroidManifest.xml` para evitar backup ADB não criptografado de preferências internas.
- Validação estrita de nomes de pacote (`isValidPackageName`) e execução de comandos sem shell interpolation (eliminando risco de command injection em `pm uninstall`, `pm clear`, `rm -rf` e `cp`).
- Proteção contra vazamento de descritores de arquivo e processos zumbis (`finally` com `close()` e `destroy()` em leituras de `/proc/stat` e `getprop`).
- Prevenção de vazamento de contexto/handler ao encerrar a Activity (`!activity.isDestroyed()` no loop do monitor).
- Correção de traduções que estavam fixas em PT-BR (toasts de cache/dados limpos, erros de extração de APK, detalhes técnicos do app e erro ao abrir configurações do app) para todos os 11 idiomas.
- Nomes nativos limpos no seletor de idiomas (sem parênteses em PT-BR) e pontuação consistente em chinês simplificado.
- Atualização da contagem correta de idiomas no diálogo "Sobre" (de `10+` para `11`).
