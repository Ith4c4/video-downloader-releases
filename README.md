# Video Downloader

Baixe vídeos e músicas de mais de mil sites no Windows, sem linha de comando: cole o link, escolha o formato e clique em
**Baixar agora**.

![Tela principal do Video Downloader](docs/img/principal-dark.png)

**[⬇ Baixar a versão mais recente](../../releases/latest)** · Windows 10 e 11 (64 bits) · tema escuro e claro

## O que ele faz

- **Vídeo em MP4** (com áudio) na qualidade que você escolher, de 360p até 4K, ou **só o áudio em MP3**.
- **Transcrição (legenda) que o site oferece:** ao buscar, mostra se há legenda, em quais idiomas e se é do autor
  ou automática. Baixa junto com o vídeo ou o MP3, ou só a transcrição, em **.txt** (texto corrido, para ler) ou
  **.srt** (com os tempos), ao lado do arquivo e com o mesmo nome. A legenda automática do YouTube vem limpa, sem
  os trechos repetidos. O app **não transcreve** vídeos sem legenda: só baixa a que o site já oferece.
- **Playlists:** cole o link da playlist (ou de um vídeo dentro dela e clique em **Playlist inteira**), marque o que
  quer e baixe em vídeo, MP3 ou só a transcrição. Tudo vai para uma pasta com o nome da playlist, e o que você já
  tem é pulado. A playlist precisa ser **pública ou não listada** (a privada o site não mostra ao app), o app
  baixa **um vídeo por vez** e mostra **até 1000 vídeos** de cada playlist.
- Mostra título, canal, duração e miniatura antes de baixar.
- Progresso com velocidade e tempo restante; dá para cancelar a qualquer momento.
- Ao abrir, mostra uma tela de carregamento na hora; abrir de novo só traz a janela que já está aberta.
- **Histórico** com busca: abrir o arquivo, abrir a pasta, baixar de novo ou remover.
- **Se atualiza sozinho:** uma vez por dia confere se há versão nova do app e do yt-dlp (o motor de download,
  que mantém os downloads funcionando quando os sites mudam). Se houver, baixa sem perguntar e a atualização
  entra quando você fecha o app, mantendo configurações e histórico. Em Configurações → Sobre, **Verificar
  atualizações** aplica na hora (o app reabre sozinho).
- Tudo já vem junto (FFmpeg incluído): não precisa instalar mais nada.

![Lista de uma playlist, com os vídeos marcados para baixar](docs/img/playlist-dark.png)

| Baixando | Histórico | Configurações |
|---|---|---|
| ![Download em andamento](docs/img/baixando-light.png) | ![Histórico](docs/img/historico-dark.png) | ![Configurações](docs/img/configuracoes-light.png) |

## Como instalar

Baixe na [página de downloads](../../releases/latest) (em **Assets**). Há duas opções:

- **Instalador** (`VideoDownloader-…-instalador.exe`): dois cliques e pronto. Instala só para o seu usuário, sem
  pedir senha de administrador, e cria atalhos no menu Iniciar e (se quiser) na área de trabalho.
- **Versão portátil** (`VideoDownloader-…-portatil.zip`): descompacte onde quiser (até num pendrive) e abra
  `VideoDownloader.exe`. Configurações e histórico ficam na pasta `data`, ao lado do programa.

**Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador".** Isso acontece porque o app não tem
uma assinatura digital paga. Clique em **Mais informações** e depois em **Executar assim mesmo**.

**Bloqueado sem a opção "Executar assim mesmo"?** É o **Controle Inteligente de Aplicativos** (Smart App Control), que
vem ligado em alguns PCs com Windows 11 e bloqueia todo programa sem assinatura digital paga. Ele pode ser desligado
em **Segurança do Windows → Controle de aplicativos e navegador → Controle Inteligente de Aplicativos**. É uma
proteção do Windows: a decisão de desligar é sua.

## Como usar

1. Copie o link do vídeo (no navegador) e clique em **Colar**, ou cole com `Ctrl+V`.
2. Clique em **Buscar**: aparecem a miniatura e as informações.
3. Escolha **Vídeo**, **Somente áudio** ou **Só transcrição** e a qualidade. Para levar a transcrição junto,
   marque **Incluir** na linha Transcrição e escolha o idioma e o formato (TXT ou SRT).
4. Clique em **Baixar agora**. Ao terminar, use **Abrir arquivo** ou **Mostrar na pasta**.

**Para uma playlist:** cole o link dela e clique em **Buscar**. Se o link for de um vídeo dentro de uma playlist,
escolha entre **Só este vídeo** e **Playlist inteira**. Desmarque o que não quiser e clique no botão, que diz quantos
itens vão ser baixados. Se algo falhar ou a internet cair, **Tentar de novo** continua de onde parou.

A pasta de destino e as qualidades padrão mudam em **Configurações** (ícone de engrenagem).

## Onde ficam seus dados e como desinstalar

- Instalado: o programa fica em `%LOCALAPPDATA%\Programs\Video Downloader` e as configurações, o histórico e os
  logs em `%APPDATA%\Video Downloader` (mantidos ao atualizar).
- Para desinstalar: **Configurações do Windows → Aplicativos → Aplicativos instalados → Video Downloader →
  Desinstalar**. O desinstalador pergunta se você quer apagar também configurações e histórico. Os vídeos e músicas
  que você baixou **nunca** são apagados.
- Versão portátil: basta apagar a pasta.

## Uso responsável

Baixe apenas conteúdo que você tem direito de baixar (seu próprio conteúdo, domínio público, licenças livres ou com
autorização do autor) e respeite os termos de uso de cada site.

## Conferir o download (opcional)

Cada arquivo tem um `.sha256` ao lado. No PowerShell:

```powershell
Get-FileHash .\VideoDownloader-<versão>-instalador.exe
```

O valor deve ser igual ao do arquivo `.sha256` correspondente.

## Componentes

Usa [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) (LGPL 2.1, build de
BtbN), [deno](https://deno.com) (MIT), CustomTkinter (MIT), Python (PSF) e outras bibliotecas. Os textos das
licenças vão junto com o programa, em `_internal\bin\licenses`.

Este repositório contém apenas os arquivos para download.
