# Privacidade do RAMFit 2.1 Beta 1

O aplicativo não pede permissão de internet, não tem anúncios ou telemetria e não exige cadastro. Não envia a lista de apps ao desenvolvedor.

## No celular

A análise local usa indicadores de memória, estado térmico, temperatura da bateria e informações dos aplicativos que o Android torna visíveis. A seleção da aba, do jogo, da escala e do app para compilação é guardada nas preferências locais. A análise não lê conversas, fotos ou senhas.

O assistente **Otimizar meu celular** guarda no aparelho quais itens você pulou ou confirmou. Os ajustes são feitos por você nas telas do Android.

Em **Revisar espaço**, o RAMFit consulta as permissões sensíveis dos apps visíveis. Se você autorizar o acesso especial às estatísticas de uso (PACKAGE_USAGE_STATS), a tela consulta os últimos 365 dias para identificar o último uso em primeiro plano e solicita ao Android o tamanho dos apps, dos dados e do cache. A disponibilidade dos registros varia. O RAMFit não salva nem envia esse histórico. Você pode revogar o acesso em **Gerenciar acesso ao uso** e continuar consultando permissões.

O perfil equilibrado salva localmente as escolhas e exclusões. Para aplicar o plano, o painel consulta a seleção, a meta de espaço livre e o nível térmico. A revisão de espaço funciona sem o painel.

A opção **Aplicar sem computador** está em teste e só funciona se você instalar o Shizuku, app de outro desenvolvedor, e autorizar o RAMFit nele. Com essa autorização, um processo temporário lê e altera apenas os itens do perfil: escalas de animação, estado dos componentes de fábrica listados e uso em segundo plano do Facebook e do Instagram. Com uma confirmação separada, também pede ao Android a limpeza de cache. O processo é encerrado ao fim de cada operação. O registro para desfazer fica no aparelho e é apagado se você limpar os dados ou desinstalar o RAMFit. Você pode retirar a autorização no Shizuku.

A permissão REQUEST_DELETE_PACKAGES solicita ao Android a desinstalação de apps comuns. O Android pede confirmação. Desinstalar pode excluir dados locais do app escolhido.

O painel consulta as seleções usando um provedor protegido pela permissão de sistema DUMP. As opções de copiar gravam o endereço de contato ou a chave Pix na área de transferência apenas quando você toca no botão.

## No computador

O painel opcional usa ADB e lê informações técnicas do aparelho conectado. Os arquivos de perfil podem incluir o número de série no nome e o pacote selecionado. O CSV de medições contém dados de jogo, data e desempenho. Eles ficam na pasta do painel. Guarde os perfis para restauração e não publique esses arquivos. Desinstalar o RAMFit não reverte ajustes aplicados pelo painel.

## Serviços externos

A Play Store, o navegador, o aplicativo de e-mail, o Shizuku e o banco tratam dados segundo suas próprias políticas. Uma contribuição no Ko-fi ou via Pix é voluntária e pode identificar o doador para o recebedor. O RAMFit não processa pagamentos.

Issues do GitHub são públicas. Remova dados pessoais, números de série e notificações de capturas. Para tratar de privacidade ou pedir exclusão de correspondência enviada ao desenvolvedor, escreva para deskbuds.app@gmail.com.
