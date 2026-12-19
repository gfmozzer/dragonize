# Dragonize 1.1.20 — referência funcional do M811 PRO

Esta versão congela o código funcional validado antes da reformulação da
interface. A referência é a tag `v1.1.20`, com release e AppImage próprios.
Essa tag não deve ser movida para incluir mudanças posteriores.

## Comportamentos preservados

- Leitura da matriz pelo cabo e pelo receptor, com erros explícitos e
  preservação dos perfis locais quando a leitura falha.
- Aplicação somente dos botões explicitamente editados, mesclados com uma
  leitura atual, e verificação integral da matriz após a gravação.
- Seleção física de botões nas vistas lateral e superior existentes.
- Modificadores WIN, CTRL, SHIFT e ALT selecionáveis no diálogo de combinação.
- Preset Captura de tela → Win + Shift + S, confirmado pelo usuário abrindo o
  Spectacle no botão lateral 6; matriz `21 0a 16 00`.
- Áudio teclado (teste) → Volume + no botão lateral 5 e Mudo no 7,
  confirmados pelo usuário no receptor; matrizes `21 00 80 00` e `21 00 7f 00`.
- Consulta de bateria pelo receptor, com percentual validado e tratamento de
  respostas inválidas; indicação de carga pelo cabo continua não confirmada.
- Ausência de reaplicação automática de perfis M811 pelo daemon.

O teste de áudio verificou os 80 bytes da matriz e os 146 bytes do bloco geral:
somente os slots 13 e 15 mudaram, e DPI, polling e iluminação permaneceram
idênticos. Os seis arquivos originais dos perfis e macros foram preservados.
O [registro de áudio](m811-linux-audio.md) descreve o teste em detalhes.

Os perfis locais podem diferir da matriz do mouse: os testes usaram cópias
temporárias para não substituir os arquivos do usuário. A instalação desta
versão não migra esses perfis nem reaplica suas atribuições ao mouse.

## Limites da validação

O congelamento define uma referência funcional para este ambiente, não uma
garantia de compatibilidade universal. Volume − pela via de teclado e áudio
pela conexão cabeada ainda não foram testados fisicamente. Os comandos de
áudio Consumer antigos permanecem disponíveis, mas o descritor deste mouse os
declara constantes e o Linux os ignora; use o submenu de áudio por teclado.
Edição de iluminação e macros do M811 e alterações ambíguas de estágios DPI
continuam sujeitas às limitações documentadas no README.

A compilação local usa Kubuntu 26.04, Linux x86_64 e glibc 2.43. O AppImage
não foi validado em distribuições mais antigas. O arquivo BUILDINFO publicado
na release identifica o commit e o compilador utilizados.

## Separação da próxima interface

`main` recebe a versão consolidada por PR. A branch
`codex/desktop-ui-redesign` parte dessa base e recebe a futura interface.
Os protótipos visuais não fazem parte do executável 1.1.20.

Até a interface nova ser validada e aprovada para merge, a instalação em uso
permanece no pacote da tag `v1.1.20`. Compilar ou testar a branch de interface
deve usar diretórios de configuração isolados e não substituir esse pacote.
Uma futura atualização requer validação dos botões, atalhos, leitura/gravação,
perfis, bateria e limitações de DPI/iluminação antes de publicar outra versão.

O atalho de aplicativo existente continua apontando para
`~/Applications/Dragonize/AppRun`; esse caminho executa o binário da versão
instalada. A AppImage no diretório Applications acompanha a mesma versão.
Uma cópia anterior do aplicativo é guardada no projeto para permitir retorno.
