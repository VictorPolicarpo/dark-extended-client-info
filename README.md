# Dark Extended Client Info

Tema escuro para o **TeamSpeak 3** com paleta **Bronze & Stone**, cores de chat ajustadas para fundo escuro e o painel de informações do **ExtendedClientInfo** (Database ID, conexões, primeira conexão, tempo online etc.) já embutido.

> 🇬🇧 *English summary at the bottom.*

![Janela principal](images/janela-principal.png)

> **Sobre as imagens:** são previews renderizados a partir das cores e dos modelos reais do tema, com nomes e mensagens fictícios. Não são capturas de tela de um servidor de verdade.

## O que tem no tema

- **Visual escuro bronze e pedra:** fundo `#1f1d1b`, painéis `#2a2724`, destaque bronze `#d9a441`, seleção `#4d3b1c`.
- **Painel Client Info estendido** (baseado no addon ExtendedClientInfo): Nickname, Unique ID, **Database ID**, Description, Volume Modifier, Version (com ícone do sistema), **Connections**, **First Connected**, **Online Since**, Server Groups e Channel Group.
- **Cores do chat refeitas para fundo escuro**, mantendo o significado de cada uma:
  - nick em vermelho, canal e servidor em azul;
  - entrou em verde, saiu em azul, trocou de canal em azul-violeta;
  - kick, ban e queda em laranja; avisos de canal em azul-aço;
  - erros em vermelho forte.
- Funciona em Windows, Linux e macOS (`package.ini` declara todas as plataformas).

| Painel Client Info | Chat e paleta |
|---|---|
| ![Client Info](images/painel-client-info.png) | ![Chat e paleta](images/chat-e-paleta.png) |

## Instalação

**Jeito fácil (recomendado)**

1. Baixe `Dark-Extended-Bronze.ts3_style` em [Releases](../../releases) ou na pasta [`dist/`](dist).
2. Dê dois cliques no arquivo. O TeamSpeak abre e instala o tema.
3. No TeamSpeak: **Ferramentas → Opções → Aplicação → Design** (*Tools → Options → Application → Design*) e escolha **Dark Extended (Bronze & Stone)**.
4. Reinicie o TeamSpeak se ele pedir.

**Jeito manual**

1. Copie o conteúdo de [`theme/styles/`](theme/styles) para a pasta `styles` do seu TeamSpeak:
   - Windows: `%APPDATA%\TS3Client\styles\`
   - Linux: `~/.ts3client/styles/`
   - macOS: `~/Library/Application Support/TeamSpeak 3/styles/`
2. Selecione o tema em *Opções → Aplicação → Design*.

## Estrutura do repositório

```
dist/    pacote pronto para instalar (.ts3_style)
theme/   código-fonte do tema
  package.ini
  styles/
    dark_extended.qss         folha de estilo principal
    dark_extended_chat.qss    cores do chat
    dark_extended/*.tpl       painéis de info (cliente, servidor, canal)
    dark_extended/media/      ícones
images/  previews usados neste README
```

Para gerar o pacote você mesmo, compacte `package.ini` e a pasta `styles/` em um `.zip` e renomeie para `.ts3_style`.

## Créditos

- Base visual: tema `default_extended` / `dark` do TeamSpeak (TeamSpeak Systems GmbH). O cabeçalho do `dark_extended.qss` cita *Dark Theme / DieKautz*.
- `dark_extended_chat.qss`: estilos de chat originais de *dante696 (TeamSpeak Systems GmbH)*, adaptados para fundo escuro.
- Painel de informações: inspirado no addon **ExtendedClientInfo** do myTeamSpeak. Os modelos `.tpl` e alguns ícones vêm do TeamSpeak e desse addon; o autor original não foi identificado.
- Paleta Bronze & Stone, ajustes de cores e adaptação: **VepeOh**.

Este projeto não é afiliado à TeamSpeak Systems GmbH. Se você é o autor de alguma parte e quer crédito ou remoção, abra uma issue.

## Licença

As partes de terceiros acima mantêm as condições de seus autores. Ainda não há um arquivo de licença para os ajustes originais; até lá, vale o uso pessoal e o compartilhamento com amigos com os devidos créditos.

---

## English summary

Dark theme for **TeamSpeak 3** with a bronze & stone palette, dark-friendly chat colors, and the **ExtendedClientInfo** panel (Database ID, Connections, First Connected, Online Since, …) built in.

**Install:** download `Dark-Extended-Bronze.ts3_style` from Releases/`dist/`, double-click it, then pick *Dark Extended (Bronze & Stone)* under *Tools → Options → Application → Design*. Manual install: copy `theme/styles/` into your TS3 `styles` folder.

Screenshots are previews rendered from the theme's real colors and templates, using fictional names. Credits: TeamSpeak default theme, DieKautz (dark theme), dante696 (chat styles), ExtendedClientInfo addon; palette and adaptation by VepeOh.
