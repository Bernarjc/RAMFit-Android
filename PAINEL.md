# Painel para Windows

Este recurso é opcional. Para as análises do celular basta instalar o APK.

Para copiar o APK pelo cabo sem depuração USB, siga o [guia ilustrado de instalação](INSTALAR.md). Você conclui a instalação no celular. A instalação direta pela opção 1 do painel exige depuração USB autorizada.

1. Instale o [ADB das ferramentas oficiais do Android](https://developer.android.com/tools/releases/platform-tools) no PATH ou na pasta padrão do Android SDK.
2. Em [Releases](https://github.com/Bernarjc/RAMFit-Android/releases/latest), baixe RAMFit.apk, Painel.cmd e Painel.ps1 para a mesma pasta. Compare os hashes com SHA256SUMS.txt usando Get-FileHash no PowerShell. Se a política do Windows impedir a execução, não desative as proteções do computador.
3. Conecte um único celular pelo perfil principal e autorize a depuração USB apenas nesse computador de confiança. Execute Painel.cmd e escolha a operação.
4. A opção 1 instala ou atualiza o app. As opções 2 a 4 tratam dos jogos. A opção 5 solicita a compilação do app escolhido em Início → Revisar um aplicativo. O Android pode aproveitar uma compilação existente.
5. A opção 6 permite desativar ou reativar um componente de fábrica do catálogo. Confira o nome do pacote e a função antes de digitar SIM. Integrações e notificações podem parar. Preserve os arquivos locais de perfil para desfazer. Desinstalar o RAMFit não desfaz essas alterações.
6. A opção 7 mostra o [perfil equilibrado](PERFIL.md) e pede confirmação antes de aplicar. Restrições em segundo plano podem atrasar notificações. A opção 8 usa o registro salvo para desfazer os ajustes do perfil. A limpeza de cache exige confirmação separada e não pode ser desfeita.
7. Ao terminar, revogue as autorizações de depuração USB e desligue a depuração e as opções do desenvolvedor. Não compartilhe os arquivos de perfil, que podem conter o identificador do dispositivo.

## Comparar um jogo

- Selecione um título classificado como jogo na aba Jogos. Salve o progresso. A seleção não muda a resolução por si só.
- Abra o jogo, aguarde o carregamento e escolha 4 no painel. Mantenha a mesma cena em movimento por cerca de 20 segundos. A leitura depende dos timestamps de apresentação de uma SurfaceView. A captura pode falhar ou selecionar outra superfície em jogos com várias camadas.
- Feche o jogo e escolha 2 no painel. Comece com 80%. O painel evita sobrescrever configurações game_overlay externas. Ele registra o valor que controla em perfil-*.json. Preserve esse arquivo. Não há alteração da resolução global.
- Reabra o jogo e repita a opção 4. Compare três pares com mesmo brilho, cena, limite de quadros, carga e temperatura parecida. Em medicoes.csv, FPS maior e P95ms menor indicam melhora. P95ms é o intervalo que 95% dos quadros não excederam. Verifique também a nitidez e os controles.
- Para remover a escala, selecione o mesmo jogo e use 3. O painel pede o modo padrão, mesmo se antes você usava o modo bateria. Nesse caso, restaure manualmente sua preferência. Remover o APK não desfaz o ajuste de jogo. Atualizações do sistema podem substituir configurações.
- Uma escala de 80% em cada eixo representa até 36% menos pixels no alvo alterado. O desempenho depende do gargalo. O jogo pode ignorar a intervenção.
