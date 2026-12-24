# CARNE VIVA — Android APK

Este repositório contém o fluxo de compilação Android para o jogo CARNE VIVA.

## Passo necessário antes da primeira compilação

Anexe o arquivo `CARNE-VIVA-ANDROID-SOURCE.zip` à publicação GitHub com a tag `source-v1`:
https://github.com/maiconissoeoquee-cmd/CARNE-VIVA-ANDROID/releases/tag/source-v1

O ZIP preparado contém o projeto Android completo, a capa aprovada e uma cópia byte a byte do HTML original.

## Gerar o APK

Depois de anexar o ZIP, abra **Actions → Build CARNE VIVA APK → Run workflow**. Quando a execução terminar com sucesso, baixe o artefato **CARNE-VIVA-APK**.

## Conteúdo e comportamento

- O HTML original é copiado sem alterações para os assets do aplicativo.
- A capa aparece em uma tela inicial nativa com o botão **ENTRAR NO JOGO**.
- O jogo abre em WebView, em orientação horizontal.
- O jogo carrega Three.js e GLTFLoader de CDNs públicos; portanto, precisa de internet para carregar esses scripts.
- A saída é um APK de depuração, adequado para instalação e teste, ainda não assinado para publicação na Play Store.
