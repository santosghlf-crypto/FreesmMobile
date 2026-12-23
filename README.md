# Freesm Mobile — integração Android experimental (0.1-alpha)

Fork não oficial de DroidNative beta-0.1
(`fa591010d6e33adbf5a79178b874fd4abdc58931`) para Minecraft Java ARM64.
Freesm Launcher 3.0.0 original é baixado, não modificado, com SHA-256 fixado.
O APK tem ID separado `app.freesmmobile`; não substitui DroidNative nem outro
launcher e não importa/apaga mundos ou credenciais automaticamente.

## Alterações
- Instalação automática no Linux Void ARM64: OpenJDK 21, GLFW 3.4 do sistema,
  Freesm portable de origem oficial, Zink/Turnip e Wayland.
- Instâncias novas recebem preset leve: 6 chunks, simulação 5, VSync desligado, limite 120 FPS. Configurações existentes nunca sobrescritas.
- Perfil inicial Freesm configurado para Java 21 e GLFW nativo, wrapper para
  Wayland sem DISPLAY X11. Reinstalação não sobrescreve configuração/instâncias.
- Tela inicial dedicada a Minecraft; 50%, 75%, 100% de resolução de janela do
  jogo. Interface Qt mantém resolução nativa. A resolução efetiva depende do
  tamanho da janela do Android.
- Janela Java pede maior refresh rate físico disponível e mantém tela ligada
  enquanto aberta. Android decide a taxa efetiva; não altera overclock,
  temperatura, governador ou aceleração fora das opções existentes.
- Gamepad convertido para teclado/mouse Wayland diretamente em Android, somente
  na janela Java do Freesm. Sem root, sem precisar expor /dev/input ao Linux.
  Analógico esquerdo WASD, direito mira/mouse, A espaço (ou clique no menu), B/Start Esc, X E,
  Y Q, L3 Ctrl, R3 Shift, Select F5, L1/R1 roda, L2/R2 mouse direito/esquerdo.
  A velocidade de mira usa delta de tempo e zona morta; perda do foco e
  desconexão liberam teclas/gatilhos. Não equivale a passthrough SDL analógico.
- Ferramentas e opção de layout touch herdadas do DroidNative foram mantidas.

## Build
Dependências de SDK/Gradle conforme README upstream. Apenas ARM64.
O compilador nativo original continua como opção padrão:
```sh
native-host/build.sh arm64-v8a
./gradlew :app:testPlayDebugUnitTest :app:assemblePlayDebug
```

Alternativamente, os componentes C **inalterados** da versão upstream podem
ser reutilizados, com hash do APK upstream verificado:
```sh
tools/prepare-upstream-native.sh
./gradlew -PusePrebuiltNative=true :app:testPlayDebugUnitTest :app:assemblePlayDebug
```
O primeiro build instala o ambiente Linux pela internet, requer espaço para
Void, Java, launcher e arquivos do Minecraft. Não há instalação de arquivos
de jogo fora do mecanismo do launcher.

## Validação
- `tests/mobile/test-installer.sh ARCHIVE_ARM64.tar.gz`: confere instalação
  do arquivo real, a configuração, idempotência e recusa de arquivo corrompido
  com caminhos de Java/GLFW substituídos por fixtures.
- `MinecraftGamepadTest`: testa normalização dos eixos e zona morta.
- Necessário executar em um telefone ARM64 real: instalação, janela Java,
  identificação do controlador, botões, eixos, gatilhos, liberação ao desconectar,
  funcionamento em 50/75/100%, registro de FPS e estabilidade com o modpack.
  Não há garantia de 90 FPS; ganho só pode ser quantificado nesse teste.

## Créditos e licença
DroidNative e seu código correspondente, preservados neste fork, têm licença
GPL-3.0-or-later (COPYING). Veja README original para os demais componentes e
respectivas licenças. FreesmLauncher (GPL-3.0) é obtido diretamente do projeto:
https://github.com/FreesmTeam/FreesmLauncher/tree/3.0.0
Não há código extraído de Mojo ou DroidDeck nesta primeira versão.
