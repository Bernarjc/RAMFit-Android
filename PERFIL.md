# Perfil equilibrado do RAMFit

## Assistente guiado

A partir da 2.1, **Início → Otimizar meu celular** mostra um ajuste por vez, explica o motivo e abre a tela certa do Android. Não precisa de computador, modo desenvolvedor ou outro app. Ao voltar, o RAMFit confere apps de fábrica, espaço e animações. O limite em segundo plano do Facebook e do Instagram não pode ser conferido, então a pessoa confirma em **Já fiz**. Todo item pode ser pulado e revisto depois. Itens desmarcados no perfil equilibrado ficam fora do assistente. O perfil, o painel e o Shizuku ficam em **Avançado**.

## No celular

1. Atualize o RAMFit com o APK assinado. Não é preciso desinstalar a versão anterior.
2. Em **Início → Avançado → Perfil equilibrado**, veja os itens disponíveis. Desmarque tudo que deseja proteger. A seleção é salva imediatamente no celular e vale para a opção 7. Cada atalho de configurações abre uma tela do Android para ajuste manual.
3. Sem computador, use as opções que o Android disponibilizar. Por exemplo, em Bateria, prefira manter sem restrições adicionais os aplicativos cujos alertas são importantes. Para desfazer ajustes manuais, retorne à mesma tela do Android. A opção 8 só desfaz o que a opção 7 alterou.

## Aplicar com o painel

Extraia o pacote numa pasta gravável no Windows. Mantenha juntos RAMFit.apk, Painel.cmd e Painel.ps1. Use o ADB do Android SDK instalado no caminho padrão ou no PATH.

1. Conecte somente o celular desejado. Autorize a depuração USB num computador de confiança, usando o perfil principal do Android.
2. Execute Painel.cmd. A opção 1 instala o APK. Na opção **7**, leia o plano. Digite SIM para aplicar os ajustes listados. Para excluir itens, cancele e refaça a revisão no celular. As opções 5 e 6 são operações manuais independentes.
3. Se houver indicação de cache, a palavra LIMPAR autoriza uma solicitação separada. O Android decide quanto pode liberar. Os dados temporários não podem ser restaurados e alguns aplicativos podem demorar mais para abrir de início. Essa operação pode atingir caches de qualquer app. Não apaga intencionalmente os dados permanentes.
4. Guarde o arquivo perfil-equilibrado-*.json junto ao painel. Ele contém o identificador local do aparelho e os estados dos ajustes. Não o publique. O painel não sobrescreve um registro pendente.
5. Para voltar atrás, conecte o mesmo aparelho e use **8**. O painel verifica os valores antes de restaurar. Se a operação for interrompida, reconecte e use 8. Se um valor foi modificado por fora, o painel interrompe a restauração para preservar a decisão posterior. Não edite o arquivo de registro.
6. Ao concluir, revogue a autorização USB e desligue a depuração e as opções do desenvolvedor. O sistema pode redefinir as animações. Desinstalar o RAMFit não desfaz os demais ajustes do painel.

## Aplicar no celular com Shizuku · em teste

Opção avançada e opcional da versão 2.1. Foi testada em emulador. A ativação pela depuração sem fio ainda não foi confirmada em aparelhos reais. Em **Início → Avançado → Aplicar sem computador**, o RAMFit usa o [Shizuku](https://shizuku.rikka.app/), app gratuito de outro desenvolvedor, para aplicar o mesmo perfil sem computador.

1. Instale o Shizuku e ative pela depuração sem fio, conectado ao Wi-Fi. Depois de reiniciar o celular, é preciso ativar de novo para fazer mudanças.
2. No RAMFit, toque em **Autorizar o RAMFit** e depois em **Ver o plano**. Nada muda antes de **Aplicar**. A limpeza de cache tem confirmação própria e não pode ser desfeita.
3. **Desfazer ajustes** restaura o estado anterior. Itens modificados depois por outro meio são mantidos. O registro fica no celular. Limpar os dados ou desinstalar o RAMFit apaga esse registro, então desfaça antes.
4. Ao terminar, desligue a depuração e as opções do desenvolvedor.

O processo autorizado aceita apenas as operações do perfil e é encerrado ao fim de cada uma. O RAMFit continua sem acesso à internet. O registro do celular e o do painel são independentes. Desfaça pelo mesmo meio usado para aplicar.

## O que o perfil avalia

- Com alerta térmico moderado ou superior, o painel adia a aplicação.
- Reduz somente escalas de animação acima de 0,5×. Respeita animações já desligadas.
- Sugere limpeza se houver menos de 20% de espaço livre e faltarem pelo menos 256 MiB para a meta de 25% da partição, limitada a 6 GiB livres.
- Considera apenas auxiliares ativos de fábrica da Meta, de sugestões Samsung ou Motorola e a demonstração de loja da Motorola (a partir da 2.1). Desativá-los pode afetar integrações e atualizações.
- Quando a RAM utilizável é de até 4 GiB ou o Android sinaliza memória baixa, considera restringir as versões completas do Facebook e Instagram em segundo plano. Notificações podem atrasar. Se o app compartilha um identificador com outro pacote ou a autorização inicial não está clara, o painel pula essa restrição.
- WhatsApp, versões Lite, alarmes, bancos, teclado e VPN ficam fora da lista de desativação e restrição do perfil. O Android continua gerenciando os processos. Não há limpeza forçada de RAM, mudança na ZRAM ou alteração de economia de energia.

## Como testar

Repita a mesma sequência de uso antes e depois, com o mesmo brilho, temperatura semelhante e intervalos iguais. Registre o tempo para voltar à câmera, recarregamentos e chegada das notificações. Para testar o efeito sobre a RAM, não misture a comparação com uma limpeza de cache.
