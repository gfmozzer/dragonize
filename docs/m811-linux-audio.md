# M811 PRO: áudio no Linux

## Diagnóstico

O receptor `258a:002f`, revisão `0609`, ligado a `hid-generic` no kernel
`7.0.0-48-generic`, apresenta três grupos Consumer Control no relatório 2.
Todos usam `Input (Constant, Variable, Absolute)`, bytes `81 03`. O primeiro
grupo inclui Mudo (`0x0c/e2`), Volume + (`0x0c/e9`) e Volume − (`0x0c/ea`).
Essa marcação também foi observada anteriormente pelo cabo, `258a:002e`.

O Linux ignora campos constantes ao mapear entradas em `hidinput_configure_usage`.
Isso explica os relatórios brutos observados anteriormente — `02 40 00 00`
para Volume + e `02 10 00 00` para Mudo — sem os eventos correspondentes em evdev.
Releitura correta da matriz confirma os bytes armazenados, não a execução da ação.

O usuário confirmou que Fn + F2/F3/F4 do teclado agora controla o áudio.
Os atalhos configurados no Plasma são Volume Down, Volume Up e Volume Mute.
Portanto, a falha anterior desses atalhos no teclado não deve ser tratada como
um problema atual do Plasma. Fn normalmente é interpretada pelo firmware do
teclado; não é um modificador USB genérico reproduzível pelo mouse.

## Alternativa preparada no aplicativo

O menu exclusivo do M811 **Áudio teclado (teste)** oferece três
atribuições explícitas pela página Keyboard/Keypad (`0x07`):

| Opção | Função salva | Usage de teclado | Código da matriz |
|---|---|---|---|
| Volume + (teclado) | `Key:VolumeUp` | `0x80` | `21 00 80 00` |
| Volume − (teclado) | `Key:VolumeDown` | `0x81` | `21 00 81 00` |
| Mudo (teclado) | `Key:VolumeMute` | `0x7f` | `21 00 7f 00` |

O relatório de teclado 1 do receptor tem campos Data, com usages de `0x00`
a `0xff`; o Linux mapeia esses três usages para `KEY_VOLUMEUP`,
`KEY_VOLUMEDOWN` e `KEY_MUTE`. Volume + e Mudo foram posteriormente testados
no receptor, conforme o registro abaixo. Volume − e a execução dessas opções
pelo cabo ainda precisam de validação física.

As funções `Media:5`, `Media:6` e `Media:7` continuam usando seus códigos
Consumer anteriores (`22 40 00 00`, `22 80 00 00`, `22 10 00 00`). Não há
migração automática de perfis nem substituição silenciosa das atribuições.
Os três usos de teclado ganham nomes também na decodificação, para permitir
releitura, comparação e persistência sem perder sua identidade.

Não foi acrescentado Fn ao editor de combinações. Uma combinação como
`FN+F3` continua sendo rejeitada. As opções prontas dispensam capturar
atalhos de áudio do teclado físico.

## Limites e validação

Na preparação inicial, a etapa modificou apenas o código e a documentação. Não enviou
comandos de gravação ao mouse, não aplicou atribuições, não alterou atalhos do
Plasma, serviços, drivers ou permissões e não substituiu a instalação existente.
Uma comparação de integridade verifica os arquivos reais dos perfis antes e
depois do desenvolvimento.

Os testes offline cobrem codificação/decodificação, seleção das três opções no
menu, traduções, preservação das funções Consumer e dos perfis salvos, rejeição
de Fn e mesclagem apenas dos slots explicitamente escolhidos. A verificação da
matriz também rejeita uma resposta com o código Consumer antigo no lugar da
nova tecla. A suíte completa passou com 126 testes; a compilação release também foi concluída.
Esses testes não afirmam que houve gravação ou execução física.

O menu permanece identificado como experimental, pois a validação não cobre
todos os comandos, conexões e revisões. Não foi instalado programa auxiliar.

## Teste autorizado em hardware — 2026-12-19

O usuário autorizou abrir a compilação local e atribuir Volume + ao botão
lateral físico 5 e Mudo ao 7, preservando os perfis locais. A conexão em uso
era o receptor `258a:002f`, revisão `0609`, na porta `1-6.2`.

Foi usada a versão compilada normal, com `--config-dir` apontando para uma
cópia temporária dos perfis em `target/m811-keyboard-audio-test-6n4o1o71/`
e `XDG_CONFIG_HOME` isolado. A instalação existente não foi substituída.
O usuário selecionou as opções de teclado e aplicou pela interface; relatou
que o teste físico funcionou. A janela se encerrou depois da operação.

Uma nova consulta independente confirmou os códigos `21 00 80 00` no slot 13
(botão físico 5) e `21 00 7f 00` no slot 15 (botão físico 7). A comparação
de todos os 80 bytes da matriz confirmou que somente esses dois slots
mudaram. Os 146 bytes do bloco geral permaneceram idênticos, preservando DPI,
polling e iluminação. Os seis arquivos originais dos perfis e macros também
permaneceram idênticos, verificados por SHA-256 antes e depois.

As atribuições de teste foram mantidas no mouse. Os perfis originais ainda
contêm suas atribuições anteriores; essa diferença é intencional. Os arquivos
binários de antes/depois e `verification.json` ficaram na sessão temporária.
Não houve captura evdev nessa rodada: a confirmação de execução veio do
usuário, e a confirmação de armazenamento veio da releitura integral da matriz.

## Referências

- [USB HID Usage Tables 1.3, página impressa 91](https://usb.org/sites/default/files/hut1_3_0.pdf#page=92): Keyboard Mute/Volume Up/Volume Down.
- [Linux hid-input.c](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-input.c): tabela `hid_keyboard` e descarte de `HID_MAIN_ITEM_CONSTANT`.
- [Interface hidraw do Linux](https://docs.kernel.org/hid/hidraw.html): distinção entre leitura de relatórios de entrada e envio de relatórios ao dispositivo.
