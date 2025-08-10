BulkingBR — Kit Completo v7

O que vem pronto:
- app_pro/  → App Electron PRO com voz, configs, diagnóstico, tray, autostart (pronto p/ build).
- launcher_drive/ → Launcher de updates com conversor de link do Google Drive.
- tools/ →
   - Publisher_Wizard.html → calcula SHA256 local e gera manifest.json automaticamente (sem programar).
   - GERAR_TUDO.bat (dentro de app_pro/) → build em 1 clique: instala Node (via winget se faltar), compila, gera portable.zip, calcula SHA256 e cria manifest.json base.

Como usar SEM programar (passo a passo):
1) Abra a pasta app_pro/ e dê 2 cliques em GERAR_TUDO.bat.
   - Ele instala o que faltar, compila e coloca tudo em app_pro/dist/ (installer .exe, portable.zip, manifest.json com SHA256).
2) Suba para o Google Drive:
   - app_pro/dist/installer.exe
   - app_pro/dist/portable.zip
   - app_pro/dist/manifest.json
   - compartilhe tudo como “Qualquer pessoa com o link”.
3) Abra o launcher (pasta launcher_drive/) → use o painel “Ajuda: Google Drive” para converter os links.
4) Cole o link direto do manifest no launcher → Checar atualização → Baixar e instalar.

Pronto. Se quiser, depois eu travo a URL do manifest dentro do launcher para nem precisar colar.
