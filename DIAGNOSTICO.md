# Diagnóstico do crash em 60% no Silver Palace

[Voltar ao tutorial](README.md) · [English guide](README.en.md)

## Resultado em 17/12/2026

O jogador confirmou que conseguiu entrar no mundo após a criação de `Engine.ini`. O cliente permaneceu aberto durante os seis minutos monitorados, sem gerar um quarto relatório. A estabilidade em outras fases e em sessões longas ainda precisa de testes.

| Ambiente do teste | Versão ou configuração |
| --- | --- |
| Jogo | Silver Palace pela Epic Games, versão local 1.0.1.11, Unreal Engine 5.4.1 |
| Windows | Windows 11 Pro 25H2, 64 bits |
| Hardware | Core i5-1145G7, 16 GB de RAM, SSD NVMe |
| GPU | Intel Iris Xe integrada, driver [32.0.101.7095 WHQL](https://www.intel.com/content/www/us/en/download/864990/intel-11th-14th-gen-processor-graphics-windows.html) |
| DirectX | Windows informou nível de recurso máximo 12_1 para D3D11 e D3D12. O cliente registrou D3D11 e SM5 nas falhas. |
| Vídeo | Janela, 1280 × 720, limite de 30 FPS |

A [Epic Games Store](https://store.epicgames.com/p/silver-palace-9c18fb?lang=pt-BR) lista DirectX 12 e 12 GB de RAM como mínimos. A [Elementa](https://silverpalace.elementagames.com/pt-pt/newsDetail?id=250) cita 6 GB de VRAM e a Arc A580 como referência mínima da Intel. A Iris Xe do teste tinha 128 MiB de memória dedicada reportada pelo Windows e até cerca de 7,86 GiB de RAM compartilhável. Essa memória compartilhada concorre com os programas por RAM.

## Onde procurar a mensagem que o pop-up esconde

Abra a pasta `SilverPalace\Saved` a partir do diretório que contém `SilverPalaceClient.exe`. Antes de iniciar outra tentativa, examine os registros locais. Os números de linha abaixo são da cópia examinada e podem mudar.

**1. `HeSDKCrashDir\CrashReportLogs`** é um arquivo sem extensão. Abra com o Bloco de Notas. Nas linhas 224 e 225 da última falha, a mensagem apontava para este trecho.

```text
Device->CreateBuffer(&Desc, NULL, UniformBufferResource.GetInitReference()) failed with error DXGI_ERROR_DEVICE_REMOVED DXGI_ERROR_DRIVER_INTERNAL_ERROR
D3D11UniformBuffer.cpp:150
```

A linha 226 informou que o cliente de relatórios de erro da Unreal não pôde ser iniciado. Isso ajuda a explicar por que a pasta global de logs do CrashReportClient não tinha uma entrada recente. O arquivo do SDK mudou quando o jogo foi aberto de novo.

**2. `Crashes\UECC-Windows-…\CrashContext.runtime-xml`** guarda o contexto de cada falha. Ordene as pastas por data. Compare os seguintes campos.

| Linhas no teste | Evidência comum às três falhas |
| --- | --- |
| 10–11 | `GPUCrash` e `GPU Crash dump Triggered` |
| 15, 21 e 30 | Tempo desde a abertura, executável `SilverPalaceClient-Win64-Shipping` e versão da Unreal |
| 66–74 | 3,67 a 3,81 GiB de RAM disponível e `bIsOOM=0` |
| 77–93 | Mesma sequência de chamadas e mesmo `PCallStackHash` |
| 418–421 | A thread marcada com falha foi a `RHIThread`, que envia comandos gráficos |
| 648–656 | D3D11, Intel Iris Xe, driver 32.0.101.7095, SM5 e perfil WindowsClient_D3D11RHI |

**3. `UEMinidump.dmp`** fica ao lado do XML. Nos três arquivos, a pilha da thread de renderização continha o valor `0x887A0005`, a chamada a `CreateBuffer` e a referência a `D3D11UniformBuffer.cpp`. A exceção capturada foi `0x00008000` em `KERNELBASE.dll+0xC408A`. Os primeiros deslocamentos da pilha portátil do executável foram `+0x2F5D7A6`, `+0x2F5F793` e `+0x2F46D38`. Sem os símbolos privados da compilação, não atribuímos nomes a essas funções.

## Como interpretar

A [documentação da Microsoft](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-error) identifica `0x887A0005` como perda do dispositivo gráfico e `0x887A0020` como erro interno do driver. O segundo código corresponde ao nome registrado pelo SDK na última falha. [A Unreal explica](https://dev.epicgames.com/documentation/en-us/unreal-engine/dealing-with-a-gpu-crash-when-using-unreal-engine) que a pilha da CPU pode apontar para o local de detecção de uma falha assíncrona da GPU.

A hipótese principal é uma incompatibilidade entre a renderização D3D11 do jogo e o driver da Iris Xe nessa cena. Não há dados suficientes para responsabilizar exclusivamente o driver, apontar um shader específico ou concluir que a GPU está com defeito. Nenhum evento de timeout de vídeo coincidiu com os três horários. Não encontramos evidência direta de esgotamento de VRAM.

## O que mais foi verificado

- As tentativas falharam após **56, 75 e 49 segundos**. Havia mais de 5 GiB de margem de memória comprometida nos três relatórios. O arquivo de paginação era automático.
- Os módulos do Visual C++ x64 estavam carregados. Os 2.259 arquivos do índice local de verificação rápida estavam presentes, com datas compatíveis. Essa checagem não valida o conteúdo por hash.
- O ajuste adicionou apenas o [Engine.ini](Engine.ini). Não houve troca de driver, reinstalação, alteração da paginação, do registro ou de `GameUserSettings.ini`.
- Durante o teste bem-sucedido, a memória gráfica compartilhada do processo chegou a cerca de 2,47 GiB e a RAM disponível do sistema caiu a cerca de 190 MiB em uma amostra. Isso pode causar engasgos mesmo depois de passar dos 60%.

Não envie arquivos de dump ou registros completos a um repositório público. Eles podem conter identificadores ou dados da sessão.
