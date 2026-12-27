# Como instalar o RAMFit no Android

**Android 12 ou superior.** Você só precisa do celular. O RAMFit funciona sem internet, anúncios, cadastro, root ou modo desenvolvedor. O download e os links externos precisam de conexão.

O Android pode chamar o navegador ou o gerenciador de arquivos de **fonte desconhecida** quando você abre um APK fora da Play Store. A autorização vale para o aplicativo que abriu o arquivo e permite que ele tente instalar outros APKs no futuro. Por isso, retire a autorização assim que terminar.

> [!WARNING]
> Mantenha o **Google Play Protect** ativado. Se o navegador ou o Android identificar uma ameaça, bloquear o arquivo ou indicar que o app é nocivo, interrompa a instalação. Não desative as proteções para prosseguir.

<img src="docs/instalacao.svg" width="420" alt="Confira RAMFit.apk. Se necessário, autorize a fonte. Instale com o Play Protect ativo e desative a autorização em seguida.">

*Ilustração das etapas. Os nomes e a posição dos botões variam conforme o aparelho.*

## 1. Confira a origem

Abra a [página oficial do RAMFit](https://github.com/Bernarjc/RAMFit-Android) e confira o endereço **github.com/Bernarjc/RAMFit-Android**. Escolha **[Baixar RAMFit.apk](https://github.com/Bernarjc/RAMFit-Android/releases/latest/download/RAMFit.apk)**. Se o navegador avisar sobre o tipo de arquivo, confira se você iniciou o download nessa página. Em caso de dúvida, cancele. O celular não precisa dos arquivos do Windows nem do ZIP “Source code”.

## 2. Autorize apenas se o Android pedir

Abra **Downloads** e toque em **RAMFit.apk**. Se aparecer um pedido de autorização para instalar apps desconhecidos, toque em **Configurações**. Confira se o nome exibido é o aplicativo usado para abrir o arquivo, por exemplo, Chrome ou Files. Ative **Permitir desta fonte** e volte. Se outra fonte aparecer, cancele.

## 3. Confira o nome e instale

Se o Play Protect oferecer uma verificação, permita a análise e aguarde o resultado. Confira se o instalador mostra **RAMFit** e toque em **Instalar** ou **Atualizar**. Para atualizar, mantenha o app anterior instalado. Se houver um erro de incompatibilidade, pare e [entre em contato](mailto:deskbuds.app@gmail.com) antes de remover a versão anterior.

## 4. Retire a autorização

Mesmo se tiver cancelado a instalação, abra **Configurações → Apps → Acesso especial a apps → Instalar apps desconhecidos**. Selecione a mesma fonte do passo 2 e desligue **Permitir desta fonte**. Se não encontrar o menu, pesquise por **instalar apps desconhecidos** nas configurações. O RAMFit continuará funcionando.

## Preciso permitir acesso ao uso?

É opcional. Em [Revisar espaço e permissões](ESPACO.md), o acesso permite consultar tamanhos e último uso. Você pode recusar e continuar vendo as permissões dos apps. Veja [como o RAMFit trata esses dados](PRIVACY.md).

## Posso usar um cabo sem depuração USB?

Sim, para copiar o APK. No Windows, baixe o arquivo oficial. Desbloqueie o celular, conecte um cabo de dados e selecione **Transferência de arquivos** na notificação USB. Pelo Explorador de Arquivos, copie o APK para **Download** no armazenamento interno do celular. Abra o arquivo no celular e siga os passos 2 a 4. O Android ainda pode solicitar autorização para o gerenciador de arquivos.

A instalação direta pelo [painel do Windows](PAINEL.md) usa ADB e exige depuração USB autorizada. Ela é opcional.

[Ajuda do Android sobre instalação](https://support.google.com/pixelphone/answer/7391672?hl=pt-BR) · [Google Play Protect](https://support.google.com/googleplay/answer/2812853?hl=pt-BR) · [Transferência de arquivos por USB](https://support.google.com/android/answer/9064445?hl=pt-BR)
