# M811 PRO: bateria e Print Screen

O indicador consulta o receptor em intervalos de 30 segundos enquanto a janela está aberta. O comando de ligação `0x80` e o de bateria `0x90` usam a interface de consulta por relatório HID 5; não enviam uma gravação de configurações. Respostas malformadas, desconhecidas ou com percentual fora de 0–100 são apresentadas como indisponíveis. O receptor sem ligação é identificado como desconectado. Pelo cabo, estados de carga conhecidos são identificados como **não confirmados** e não são convertidos para um percentual.

O formato foi investigado a partir das [notas do protocolo SinoWealth do projeto Wyrm](https://github.com/Maxwegy/wyrm/blob/main/docs/protocols/sinowealth-wireless.md), que descrevem o M811 PRO com firmware 2911 e sinalizam o caminho por cabo como não confirmado. A compatibilidade com a revisão deste projeto ainda precisa de teste real em leitura.

O menu Captura de tela permite selecionar Print Screen e combinações com Shift, Ctrl e Alt sem capturar a tecla física. Os testes offline verificam o código HID `0x46`, as combinações e a seleção no menu; a execução física após gravação ainda precisa de validação em hardware. A alteração de atribuições continua sujeita às proteções e à ação explícita Aplicar do aplicativo.

Em 2026-12-18, uma consulta de leitura pelo cabo ao dispositivo `258a:002e` retornou duas vezes `05 90 10 02 00 00 00 00`. O formato publicado associa `10 02` a bateria carregada, mas a interpretação ainda não foi confirmada independentemente para este exemplar; a resposta não contém uma porcentagem. Nenhuma configuração foi gravada nessa consulta.

Na mesma data, com o cabo de dados desconectado, o receptor `258a:002f` respondeu `05 80 01 01 00 00 00 00` à consulta de ligação e `05 90 11 64 00 00 00 00` / `05 90 11 63 00 00 00 00` às duas consultas de bateria. Isso corresponde a 100% e 99% segundo o formato publicado; a variação entre amostras partiu do dispositivo e a calibração não foi verificada. Os comandos foram consultas e não gravaram configurações.
