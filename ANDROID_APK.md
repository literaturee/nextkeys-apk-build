# APK do NEXT Keys

O diretório `android/` contém um wrapper nativo Android que abre o NEXT Key Manager público em WebView. O workflow `.github/workflows/build-apk.yml` compila automaticamente os artefatos `app-debug.apk` e `app-release-unsigned.apk`.

Para compilar: abra a aba **Actions** do repositório no GitHub, escolha **Build NEXT Keys APK**, clique em **Run workflow** e aguarde o job. Ao terminar, baixe o artefato **next-keys-apks**. O `app-debug.apk` é instalável para testes; o `app-release-unsigned.apk` precisa ser assinado antes de distribuição ampla pela Play Store.

O APK precisa de internet porque carrega o endereço público do painel. A senha administrativa não é incluída no APK; ela continua armazenada no servidor.
