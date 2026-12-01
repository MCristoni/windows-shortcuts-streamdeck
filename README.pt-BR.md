# Deck Controls: plugin de Windows e Micup para Stream Deck e StreamDock

[![Licença: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Última versão](https://img.shields.io/github/v/release/MCristoni/windows-shortcuts-streamdeck)](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest)

Plugin nativo que coloca controles do Windows e do [Micup](https://micup.gg) no seu deck. Cada tecla mostra o estado **real**, lido do Windows ou ao vivo do Micup, então ela continua certa quando você muda algo pelo app, por um botão do headset ou por outro dispositivo.

Feito e testado em decks baseados em StreamDock, como a linha **Fifine AmpliGame**; também roda no Elgato Stream Deck 7.1+.

<p>
  <img src="docs/images/dnd-off.png" width="96" alt="Imagem da tecla com o Não Perturbe desligado">
  &nbsp;
  <img src="docs/images/dnd-on.png" width="96" alt="Imagem da tecla com o Não Perturbe ligado">
</p>

> 🇬🇧 [Read in English](README.md)

## Ações

**Windows**

| Ação | O que faz |
| --- | --- |
| **Do Not Disturb Toggle** | Liga ou desliga o Não Perturbe do Windows 11. A tecla acompanha mudanças feitas na Central de Notificações ou nas Configurações. |

**Micup**

| Ação | O que faz |
| --- | --- |
| **Mute** | Muta ou desmuta o microfone. A tecla mostra se você está mutado. |
| **Deafen** | Liga ou desliga o áudio. |
| **Status** | Define seu status: online, ausente, não perturbe ou invisível. A tecla acende quando aquele status é o atual. |
| **Voice Channel** | Entra num canal de voz que você escolhe. Apertar estando já naquele canal sai da chamada. |
| **Camera** | Liga ou desliga a câmera. |
| **Micup Volume** | Ajusta, sobe/desce ou muta o volume do Micup no mixer do Windows, sem mexer no volume do sistema. |
| **Performance mode** | Liga ou desliga o modo de performance do Micup. |

As teclas podem mostrar informação ao vivo no título. Escreva um marcador como `{state}` ou `{volume}` no campo **Title** da tecla e o plugin preenche.

## Configuração

A ação do Windows funciona direto. As do Micup precisam de duas coisas.

### 1. Ligar os atalhos globais do Micup

Várias teclas funcionam apertando o atalho do próprio Micup, então o atalho precisa responder com o Micup em segundo plano. O Micup já traz esses atalhos, mas por padrão eles só funcionam com a janela dele em foco.

No Micup, vá em **Configurações → Atalhos de teclado** e ligue o **Atalho global** no menu de cada linha que você quiser usar pelo deck — por exemplo *Mutar ou desmutar microfone* (`Ctrl+Shift+M`) e *Ligar ou desligar áudio* (`Ctrl+Shift+D`). As configurações de cada tecla no app do deck mostram qual atalho ela envia, e você pode trocar ali para bater com o seu.

### 2. Conectar sua conta do Micup

Arraste qualquer ação do Micup para uma tecla e aperte **Connect** nas configurações dela. Abre uma aba do navegador com um código para aprovar. O plugin nunca vê sua senha: o login é feito pelo seu próprio navegador, pelo fluxo de entrada por navegador do Micup.

Conectar é opcional. Sem isso as teclas ainda agem, mas não conseguem ler o estado real, então só alternam a própria imagem.

## Compatibilidade

- ✅ Windows 11 (testado no 25H2). Windows 10 não foi testado. macOS não é suportado.
- ✅ Fifine AmpliGame (testado no AmpliGame D6) com Fifine Control Deck 3.10.
- ⚠️ Mirabox StreamDock e outros apps baseados no StreamDock: devem funcionar.
- ✅ Elgato Stream Deck 7.1+.

A [página na Elgato Marketplace](https://marketplace.elgato.com/product/shortcuts-for-windows-9ac4f217-bfaa-49c2-bcff-eca3f61d9ca3) é a versão 1.0.0.0 antiga, publicada com o nome *Shortcuts for Windows*, e tem só a ação de Não Perturbe. Para as ações do Micup, instale pela [página de releases](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest).

## Instalação

**Fifine AmpliGame / Fifine Control Deck / StreamDock**
1. Baixe o pacote `com.mcristoni.windows-shortcuts.sdPlugin` na [página de releases](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest).
2. Abra o pacote no app. As ações aparecem na categoria **Deck Controls**.

Se o seu app não oferecer abrir o pacote, instale à mão — o pacote é um zip:
1. Feche o app, inclusive na bandeja do sistema.
2. Renomeie o arquivo baixado para `com.mcristoni.windows-shortcuts.sdPlugin.zip`.
3. Extraia em `%APPDATA%\HotSpot\StreamDock\plugins\`. O arquivo `manifest.json` precisa ficar em `...\plugins\com.mcristoni.windows-shortcuts.sdPlugin\manifest.json`.
4. Abra o app de novo.

**Elgato Stream Deck**
- Baixe `com.mcristoni.windows-shortcuts.streamDeckPlugin` na [página de releases](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest) e dê dois cliques no arquivo.

## Uso

1. Na lista de ações, abra a categoria **Deck Controls**.
2. Arraste a ação que quiser para uma tecla.
3. A tecla já mostra o estado atual.

Ligar o Não Perturbe ativa o modo **Somente prioridade** do Windows, igual ao botão da Central de Notificações. Notificações marcadas como prioritárias em *Configurações → Sistema → Notificações* continuam aparecendo.

## Problemas comuns

- **A tecla mostra um ícone de alerta**: o plugin não conseguiu falar com o Windows ou com o Micup. Em PCs corporativos, o PowerShell pode estar bloqueado por política. Veja os logs em `...\com.mcristoni.windows-shortcuts.sdPlugin\logs\` e [abra uma issue](https://github.com/MCristoni/windows-shortcuts-streamdeck/issues).
- **As teclas do Micup não fazem nada**: confira se o **Atalho global** está ligado no Micup para aquele atalho (passo 1 da configuração).
- **As teclas do Micup não mostram o estado certo**: aperte **Connect** nas configurações da tecla.
- **O plugin não aparece ou não reage no Fifine Control Deck**: confira se a pasta chegou no lugar certo e reinicie o app. O log do app fica em `%APPDATA%\HotSpot\StreamDock\logs\`.

## Privacidade

O plugin fala com o Windows e com a instância do Micup que você escolher. Sem telemetria, sem contas próprias, sem serviços de terceiros. O token da sua sessão do Micup fica nas configurações globais do app do deck e serve para uma coisa só: ler seu estado ao vivo. Você pode revogá-lo quando quiser na lista de sessões do Micup, ou apertar **Sign out**.

Mais detalhes em inglês: [How to use](docs/how-to-use.md) · [How it works](docs/how-it-works.md) · [Development](docs/development.md)
