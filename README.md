# Pra Nana — projeto Android

Este projeto empacota o HTML original em um app Android usando WebView. O HTML fica local dentro do aplicativo, então a experiência principal funciona sem internet.

## Gerar o APK no Android Studio
1. Instale o Android Studio e o SDK Android 35.
2. Abra esta pasta (`PraNana`) no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de teste será criado em `app/build/outputs/apk/debug/app-debug.apk`.

## Gerar pelo GitHub Actions
Envie esta pasta para um repositório GitHub e abra **Actions > Build Pra Nana APK > Run workflow**. Ao terminar, baixe o artefato `Pra-Nana-APK`.

O APK debug serve para instalar e testar. Para distribuição mais ampla, gere uma versão release assinada.
