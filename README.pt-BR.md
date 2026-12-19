<p align="center">
  <img src="assets/brand-src/dragonize.png" alt="Dragonize" width="320">
</p>

<h1 align="center">Dragonize</h1>

<p align="center">
  Configure mouses e teclados gamer Redragon no Linux.<br>
  <b>Projeto não oficial. Não é feito, endossado nem suportado pela Redragon.</b>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

> [!IMPORTANT]
> Esta é uma cópia de desenvolvimento de [Dragonize](https://github.com/vitormoreiradesenvolvedor/dragonize),
> com trabalho em andamento para o Redragon M811RGB-PRO / M811W. O suporte é
> experimental: faça backup dos perfis antes de aplicar configurações.

## Estado do M811RGB-PRO

- **Versão de referência: 1.1.20**, congelada na tag `v1.1.20` para o uso
  validado deste M811 PRO. A nova interface será desenvolvida separadamente em
  `codex/desktop-ui-redesign` e só substituirá esta versão após validação e merge.
  Consulte o [escopo da versão estável](docs/stable-1.1.20.md).
- A bateria aparece no cabeçalho quando o receptor responde; via cabo, o estado
  de carga é indicado como não confirmado. O protocolo foi consultado neste
  receptor; a interface ainda precisa de teste real. Respostas inválidas aparecem
  como indisponíveis.
- O menu **Captura de tela** oferece Print Screen e combinações sem precisar
  pressionar a tecla do teclado. O preset **Win + Shift + S** foi gravado,
  relido e confirmado pelo usuário abrindo o Spectacle; os demais presets
  ainda dependem de validação física.
- A interface apresenta vistas superior e lateral para configurar os botões.
  Ao aplicar no M811, somente as atribuições explicitamente editadas são
  mescladas com uma leitura atual; a gravação da matriz é verificada. Esta
  proteção foi validada pelo receptor para Volume + e Mudo, comparando a matriz
  inteira e o bloco geral após a gravação.
- O modo em segundo plano não reaplica automaticamente perfis do M811;
  os perfis locais continuam disponíveis na interface.
- O protocolo compacta os níveis de DPI ativos: alterações que podem perder
  a identidade dos níveis são bloqueadas. No X11, a aplicação integral de
  perfis também é bloqueada quando exige rolagem por dispositivo.
- A leitura da matriz de botões foi testada via cabo (`258a:002e`) e receptor
  sem fio (`258a:002f`). A interface mantém os perfis locais e mostra diferenças
  em relação à última leitura do dispositivo.
- Em um teste pelo cabo, atribuições de teclas simples, Copiar, Colar, Avançar
  e Voltar funcionaram. Outras teclas e combinações dependem de validação.
- As funções Volume + e Mudo foram gravadas e emitiram eventos HID, mas não
  produziram efeito no ambiente de teste. No exemplar cabeado, o descritor HID
  marca os campos multimídia como constantes (`81 03`), e o Linux os ignora ao
  mapear entradas; a mesma marcação foi confirmada no receptor. O menu
  **Áudio teclado (teste)** oferece Volume +, Volume − e Mudo
  por usages de teclado, sem migrar perfis existentes. Volume + e Mudo foram
  gravados, relidos e testados pelo usuário no receptor; Volume − e essa
  alternativa pelo cabo ainda precisam de teste físico.
  O usuário confirmou que os atalhos Fn do teclado funcionam atualmente.
  Veja o [diagnóstico e os limites da alternativa](docs/m811-linux-audio.md).
- A tela de iluminação apresenta dados da última leitura e cores de DPI;
  edição de iluminação e macros para este modelo ainda não estão implementadas.
- Há cinco perfis locais; o mouse apresenta uma configuração ativa por conexão.
  A verificação por releitura não garante a execução física de uma função.

Uma imagem experimental para Linux x86_64 está disponível nas [Releases](../../releases).
Ela foi compilada no Kubuntu 26.04 com glibc 2.43 e não foi validada em outras
distribuições ou versões mais antigas.

> [!IMPORTANT]
> **O Dragonize está em fase de testes.** Neste momento ele está sendo testado no
> **Redragon M711 Cobra**, **Redragon M801 Sniper** e **M811RGB-PRO**. A maioria dos outros modelos
> foram adicionados estudando o próprio software de Windows da Redragon e **ainda
> não** foram experimentados em hardware real. O seu feedback é o que faz cada
> modelo funcionar: por favor [abra uma issue](../../issues/new/choose) contando o
> que funcionou e o que não funcionou, e nós vamos resolver caso a caso, aqui
> mesmo no projeto.

> [!WARNING]
> **Use por sua conta e risco.** O Dragonize grava configurações na memória do
> dispositivo, do mesmo jeito que o software oficial. Danos ao mouse ou teclado
> (como queimar o aparelho) são muito improváveis, mas não impossíveis, e os
> autores não se responsabilizam por nenhum problema, perda de dados ou falha de
> hardware. Este software não tem nenhum tipo de garantia.

## Capturas de tela

| Mouses | Teclados |
|---|---|
| ![M801 Sniper, botões](docs/screenshots/m801-main.png) | ![K552 Kumara, teclas](docs/screenshots/kumara-main.png) |
| ![M711 Cobra, botões](docs/screenshots/m711-main.png) | ![K552 Kumara, iluminação](docs/screenshots/kumara-lighting.png) |

## O que ele faz

A Redragon só disponibiliza software de configuração para Windows. O Dragonize é
um aplicativo nativo para Linux que conversa direto com o dispositivo via USB
(hidraw), sem Wine.

**Mouses**
* Função de cada botão: cliques, teclas, combinações, teclas de mídia, atalhos
  de escritório e de navegador, troca de DPI, tecla de disparo, macros
* Editor de macros com gravação de teclas, modificadores (Ctrl, Shift, Alt,
  Super) e atrasos
* Níveis e cores de DPI, taxa de polling, efeitos de iluminação
* Até cinco perfis salvos em arquivos; o suporte a perfis no dispositivo varia por modelo
* O botão de perfil embaixo do mouse troca de perfil como no Windows: um pequeno
  modo em segundo plano percebe o toque e aplica aquele perfil
* Velocidade do ponteiro, aceleração e velocidade da rolagem por perfil,
  aplicadas só neste mouse (KDE Plasma e X11; a velocidade do clique duplo é uma
  configuração geral do desktop e não é alterada)

**Teclados**
* Remapeamento de teclas (nos modelos que suportam)
* Efeitos de iluminação, cores, brilho e velocidade

**Geral**
* Interface em English, Português, Русский, 繁體中文 e 简体中文
* Detecta o dispositivo conectado e escolhe o modelo certo sozinho; quando
  vários modelos usam o mesmo id USB, ele deixa você escolher
* Acompanha dispositivos sendo conectados e desconectados com o app aberto, e
  mostra uma tela de espera quando nenhum dispositivo compatível está conectado

## Dispositivos suportados

O registro conhece **374 modelos** (171 mouses e 203 teclados) dos downloads de
Windows da Redragon. Rode `dragonize --list-models` para ver todos.

| Situação | Dispositivos |
|---|---|
| Testado em hardware | M801 Sniper (M801 RGB) |
| Em teste agora | M711 Cobra |
| Implementado, aguardando testadores | todo o resto de `--list-models` |

Algumas famílias têm suporte parcial (por exemplo só iluminação, ou só escrita,
porque o aparelho não informa a configuração atual). O aplicativo avisa quando
for o caso. Se o seu modelo está na lista mas se comporta mal, ou não está na
lista, abra uma issue.

## Instalação

1. Baixe `Dragonize-x86_64.AppImage` da
   [página de releases](../../releases).
2. Torne executável e rode:
   ```sh
   chmod +x Dragonize-x86_64.AppImage
   ./Dragonize-x86_64.AppImage
   ```
3. Na primeira vez, o Linux não deixa usuários comuns falarem direto com
   dispositivos USB. O Dragonize oferece instalar uma pequena regra udev que dá
   ao seu usuário acesso aos dispositivos Redragon; o desktop pede a senha de
   administrador uma vez. Também dá para fazer pelo terminal:
   ```sh
   ./Dragonize-x86_64.AppImage --install-udev-rule
   ```

Abrir o Dragonize também inicia o modo em segundo plano e o adiciona aos
programas de login (`~/.config/autostart/dragonize-daemon.desktop`). Ele só lê o
mouse até você apertar o botão de perfil, e usa apenas os perfis que você salvou
no Dragonize. Para não iniciar no login: `./Dragonize-x86_64.AppImage --autostart off`.

Algo não funciona? Rode `./Dragonize-x86_64.AppImage --diagnose` e cole a saída
numa issue.

## Relatando problemas e feedback

Este projeto cresce com quem usa. Ao abrir uma issue, inclua:

* o nome exato do modelo (impresso na caixa ou embaixo do aparelho)
* sua distribuição e desktop (por exemplo Fedora, KDE Plasma)
* a saída de `dragonize --diagnose`
* o que você fez, o que aconteceu e o que esperava

Avisar que algo **funciona** é tão útil quanto: assim marcamos o modelo como
testado.

## Compilando do código fonte

Requer Rust 1.85 ou mais novo.

```sh
cargo build --release
./target/release/dragonize
cargo test --release
```

Opções úteis (`dragonize --help` mostra todas):

| Opção | O que faz |
|---|---|
| `--diagnose` | Explica por que o dispositivo pode ou não ser usado |
| `--daemon` | Roda o modo em segundo plano (botão de perfil, ponteiro) |
| `--autostart on\|off` | Inicia o modo em segundo plano no login, ou deixa de iniciar |
| `--list-models` | Lista os modelos suportados |
| `--device-dump` | Mostra a configuração gravada no mouse conectado |
| `--no-device --model CHAVE` | Abre o editor de um modelo sem o aparelho |
| `--lang en\|pt\|ru\|tc\|sc` | Escolhe o idioma da interface |
| `--screenshot ARQUIVO --scene NOME` | Renderiza uma tela em PNG e sai |

Para gerar o AppImage: `sh tools/build_appimage.sh /caminho/do/appimagetool`
(usa podman).

## Documentação (em inglês)

* [README.md](README.md): página principal, em inglês
* [MECHANICS.md](MECHANICS.md): protocolo, mapa de memória, renderização e
  notas de marca/legais
* [tools/re/fleet/NOTES.md](tools/re/fleet/NOTES.md): notas de cada família de
  dispositivos e de como o suporte foi obtido
* [tools/re/rdcfg/README.md](tools/re/rdcfg/README.md): como os dados de modelo
  do driver universal de mouses da Redragon foram extraídos
* [vendor/egui-winit/PATCHED.md](vendor/egui-winit/PATCHED.md): por que uma cópia
  modificada do egui-winit acompanha o projeto

## Licença

O Dragonize é software livre, licenciado sob a
[GNU Affero General Public License v3.0](LICENSE). A cópia do egui-winit em
`vendor/egui-winit/` mantém sua licença original MIT ou Apache 2.0, e as fontes
incluídas mantêm as delas (veja abaixo).

## Aviso legal

O Dragonize é um projeto independente e não oficial. Não tem vínculo com a
Redragon nem com sua empresa controladora, nem é endossado ou suportado por elas.
"Redragon" e os nomes dos produtos são marcas de seus donos e aparecem aqui só
para indicar quais dispositivos são compatíveis. As fotos de produto exibidas no
app pertencem ao seu dono. O suporte foi obtido por pesquisa de
interoperabilidade no software oficial de Windows; nenhum código do fabricante
está incluído. Fontes incluídas: Wine Tahoma (LGPL) e subconjunto da Noto Sans
CJK TC (OFL), licenças em `assets/fonts/`.
