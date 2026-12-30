# ROTA DE AÇO — Projeto Android

Este arquivo contém o projeto-fonte Android Studio; não é um APK já compilado.

## Requisitos
- Android Studio recente
- Android SDK Platform 35 e Build Tools instalados pelo SDK Manager
- JDK 17
- Internet durante a execução do jogo (Three.js é carregado do jsDelivr)

## Gerar o APK de teste
1. Abra o Android Studio e escolha **Open**.
2. Selecione a pasta `ROTA_DE_ACO_Android`.
3. Aguarde a sincronização do Gradle e instale os componentes SDK solicitados.
4. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração será criado em `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar no Redmi Note 8
Copie `app-debug.apk` para o telefone, abra-o e autorize a instalação desta fonte quando o Android solicitar.

## Limitações conhecidas
- O jogo ainda é um protótipo 3D inicial, não um simulador comercial final.
- Física, tráfego, modelos e sistemas precisam de mais desenvolvimento e testes reais.
- Three.js é carregado pela internet; sem conexão, o jogo não inicia a cena 3D.
- O APK não foi compilado nem testado aqui: este ambiente não possui Android SDK/Build Tools e não consegue baixar os componentes necessários.

## Compilar pela nuvem (sem Android Studio no celular)

O projeto inclui o workflow `.github/workflows/android-apk.yml` para GitHub Actions. Depois de enviar o conteúdo desta pasta para um repositório GitHub:
1. Abra a aba **Actions** do repositório.
2. Se solicitado, habilite workflows.
3. Selecione **Build ROTA DE AÇO APK** e toque em **Run workflow** (ou aguarde o build automático após um push).
4. Quando terminar com sucesso, abra a execução e baixe o artefato **ROTA-DE-ACO-APK**.
5. Extraia o ZIP do artefato e instale `app-debug.apk` no Redmi Note 8.

A compilação ocorre nos servidores do GitHub; o celular não precisa ter Android SDK nem Android Studio.
