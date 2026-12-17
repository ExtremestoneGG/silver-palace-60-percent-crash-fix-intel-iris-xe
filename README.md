# Silver Palace trava em 60% na Intel Iris Xe? Correção para o Fatal Error

**Português (Brasil)** · [English guide](README.en.md) · [Ver Engine.ini](Engine.ini) · [Baixar Engine.ini](https://raw.githubusercontent.com/ExtremestoneGG/silver-palace-60-percent-crash-fix-intel-iris-xe/main/Engine.ini)

Depois de escolher o servidor, o carregamento do mundo para em **60%**, aparece **Fatal Error** e o jogo fecha. O launcher da Epic continua aberto. Foi o que aconteceu em três tentativas com uma Intel Iris Xe de 11ª geração. Com o arquivo abaixo, o jogador conseguiu entrar no mundo.

> Ajuste da comunidade para a versão de PC. Testado em uma máquina em 17/12/2026. O resultado pode variar conforme o driver, a GPU e a versão do jogo. A Iris Xe fica abaixo da GPU mínima publicada pela [Elementa](https://silverpalace.elementagames.com/pt-pt/newsDetail?id=250).

## Como aplicar pela Epic Games

1. **Feche o jogo e o launcher do Silver Palace.** Abra o Explorador de Arquivos e ative **Exibir → Mostrar → Extensões de nomes de arquivos**.
2. Localize a instalação do Silver Palace pela biblioteca da Epic ou pelo atalho do jogo. Na instalação testada, partimos da pasta `SilverPalaceLauncherEpic` e seguimos este caminho até o arquivo do jogo.

   ```text
   epic\Game\Silver Palace Epic\SilverPalaceClient.exe
   ```

3. **A partir da pasta que contém `SilverPalaceClient.exe`**, abra a subpasta abaixo. O arquivo `GameUserSettings.ini` já estava lá. Mantenha esse arquivo como está.

   ```text
   SilverPalace\Saved\Config\WindowsClient\
   ```

   Se encontrar apenas `Launcher.exe`, procure `SilverPalaceClient.exe` dentro da instalação. Se a pasta de configurações ainda não existir, abra o jogo até o menu uma vez e feche. Confira o caminho antes de continuar.

4. **Se ainda não existe `Engine.ini`**, [abra o arquivo de texto](https://raw.githubusercontent.com/ExtremestoneGG/silver-palace-60-percent-crash-fix-intel-iris-xe/main/Engine.ini) e salve com **Ctrl+S** nessa pasta. Outra opção é copiar o bloco abaixo no Bloco de Notas e escolher **Salvar como → Todos os arquivos**. Use o nome exato `Engine.ini`. Confira se o Windows não acrescentou `.txt`.
5. **Se já existe `Engine.ini`**, salve uma cópia fora da pasta do jogo. Abra o original e mescle as linhas abaixo nas seções correspondentes. Atualize as chaves existentes, adicione as ausentes e preserve o restante. Cada seção e chave deste exemplo deve aparecer só uma vez.
6. Abra o jogo normalmente pela Epic, escolha o mesmo servidor e tente entrar no mundo. O teste usou janela, **1280 × 720** e **30 FPS**. Essas opções já estavam ativas antes da correção.

## Conteúdo exato de Engine.ini

```ini
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
DefaultGraphicsRHI=DefaultGraphicsRHI_DX11

[SystemSettings]
r.ShadowQuality=0
r.UniformBufferPooling=0
r.FidelityFX.FI.Load=0
r.XeFG.Load=0
r.Streamline.DLSSG.Load=0
```

Não é preciso baixar programas, alterar o registro, reinstalar o jogo, mexer no anticheat ou marcar o arquivo como somente leitura.

## Por que esse ajuste?

O jogo registrou `DXGI_ERROR_DEVICE_REMOVED` e `DXGI_ERROR_DRIVER_INTERNAL_ERROR` ao tentar criar um buffer em `D3D11UniformBuffer.cpp:150`. Um buffer uniforme guarda dados usados pelos shaders. A falha foi **detectada** nessa chamada. Como a GPU trabalha de forma assíncrona, o problema pode ter começado antes.

| Opção | Efeito pretendido |
| --- | --- |
| `DefaultGraphicsRHI_DX11` | Solicita o renderizador Direct3D 11. Os três crashes já usavam D3D11. |
| `r.UniformBufferPooling=0` | Desativa o reaproveitamento de buffers uniformes. É a opção mais diretamente ligada ao ponto da falha. |
| `r.ShadowQuality=0` | Desativa sombras dinâmicas controladas por essa opção. Pode reduzir a qualidade visual. |
| `r.FidelityFX.FI.Load`, `r.XeFG.Load`, `r.Streamline.DLSSG.Load` | Pedem que as respectivas integrações de geração de quadros não sejam carregadas. O jogo pode ignorar opções que não usa. |

O teste mudou o conjunto de opções de uma vez. Não isolamos qual delas resolveu. Desativar o reaproveitamento de buffers pode aumentar o custo de criar recursos.

**Preciso colocar `-dx11` na Epic?** No teste, não foi preciso. A opção da Unreal é [`-dx11`](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-command-line-arguments-reference?lang=en-US). O argumento digitado antes, `-dxx11`, tinha um X a mais. Ele ficou inalterado durante a tentativa que funcionou e não faz parte da correção.

## Se continuar travando

- Confira a extensão, a pasta e se o jogo manteve o conteúdo após abrir. Evite colar vários pacotes de ajustes por cima.
- Se entrar com engasgos, experimente fechar aplicativos em segundo plano que você não está usando. A GPU integrada compartilha a RAM com o Windows. No teste de 16 GB, a memória disponível chegou a ficar abaixo de 300 MB.
- Se o erro voltar, confira o relatório **logo após a falha**. O arquivo do SDK pode ser regravado na tentativa seguinte. Veja [como comparar os registros e o resultado do teste](DIAGNOSTICO.md).
- Se o erro for diferente ou o jogo continuar instável, desfaça o ajuste e procure o [suporte do jogo](https://silverpalace.elementagames.com/ko-kr/newsDetail?id=244). Se abrir uma issue, informe versão do jogo, GPU, driver, etapa da falha e códigos de erro. **Nunca publique dumps, logs completos, IDs de conta ou dados de login.**

## Como desfazer

Feche o jogo e seu launcher. Se criou o arquivo neste tutorial, mova apenas `Engine.ini` para fora da pasta `WindowsClient`. Se editou um arquivo existente, restaure a cópia original. Abra o jogo novamente. Após uma atualização oficial, vale testar sem o ajuste.

## Créditos

A comunidade compartilhou a configuração nos tópicos [How to Play the game on Intel iGPUs](https://www.reddit.com/r/SilverPalaceOfficial/comments/1ym0gp0/how_to_play_the_game_on_intel_igpus/) e [Fatal Error Crashed at 60%](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yn3ypf/fatal_error_crashed_at_60_bright_red_and_white/). O segundo tópico credita `@t3nth`, `@hoshlko`, `@brentkang`., `@pizza` e `@InventoXtar`. Este guia independente documenta o teste na versão da Epic. Não há vínculo com a Elementa, Epic Games ou Intel.
