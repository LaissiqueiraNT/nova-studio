# Nova Studio

> Seu navegador, do seu jeito.

**Versão 1.6.1** · Google Chrome · Manifest V3

O Nova Studio é uma extensão que transforma a página de nova guia do Google Chrome em um espaço totalmente personalizável. Inspirada na tela de bloqueio do iPhone, permite mudar o papel de parede, o relógio, a data, as fontes, a barra de pesquisa e os atalhos, além de organizar os elementos livremente pela tela.

Tudo pode ser configurado pelo painel da extensão, sem precisar editar código.

## Prévia

Exemplo real de uma nova guia personalizada com o Nova Studio: wallpaper do Homem-Aranha(gif), relógio e data com efeito de transparência, barra de pesquisa e atalhos para Gmail, Drive e Agenda.

![Exemplo de nova guia personalizada no Nova Studio](assets/nova-studio-preview.jpg)

## Sumário

- [Prévia](#prévia)
- [Instalação](#instalação)
- [Primeiros passos](#primeiros-passos)
- [Personalização](#personalização)
- [Sugestões de pesquisa do Google](#sugestões-de-pesquisa-do-google)
- [Organização dos elementos](#organização-dos-elementos)
- [Atalhos de teclado](#atalhos-de-teclado)
- [Backup e restauração](#backup-e-restauração)
- [Atualização da extensão](#atualização-da-extensão)
- [Solução de problemas](#solução-de-problemas)
- [Privacidade e permissões](#privacidade-e-permissões)
- [Informações técnicas](#informações-técnicas)

## Instalação

### Requisitos

- Google Chrome atualizado em um computador.
- Arquivo `Nova-Studio-v1.6.1.zip`.
- Uma pasta para armazenar os arquivos da extensão.

Não é necessário instalar Node.js, npm ou qualquer outra dependência. Também não é necessário criar uma conta, executar comandos ou manter um servidor ligado.

### Passo a passo

1. Baixe o arquivo `Nova-Studio-v1.6.1.zip` e extraia seu conteúdo.
2. Mova a pasta `nova-studio` para um local permanente, como a pasta Documentos.
3. Abra o Google Chrome e digite o seguinte endereço na barra de endereços:

   ```text
   chrome://extensions/
   ```

4. Ative o **Modo do desenvolvedor**, no canto superior direito da página.
5. Clique em **Carregar sem compactação**.
6. Selecione a pasta `nova-studio`, que contém o arquivo `manifest.json`.
7. Abra uma nova guia com `Ctrl + T` (ou `Command + T` no macOS).
8. Se o Chrome perguntar se deseja manter a nova página, confirme a alteração.

Pronto! A nova guia será substituída pelo Nova Studio.

> **Importante:** selecione a pasta extraída, não o ZIP. Não exclua nem mova essa pasta após a instalação, pois o Chrome precisa dos arquivos para executar a extensão. A instalação é local e não exige publicação na Chrome Web Store. Em navegadores administrados por uma empresa ou instituição, políticas podem impedir a instalação.

## Primeiros passos

1. Abra uma nova guia.
2. Clique no pequeno ícone de ajustes, localizado no canto inferior direito.
3. Escolha uma categoria no painel lateral.
4. Faça as alterações desejadas. A prévia é atualizada conforme você modifica as configurações.
5. Clique em **Concluir** para voltar ao modo normal.

As preferências são salvas automaticamente no navegador. Não é necessário clicar em um botão de salvar a cada alteração.

| Categoria | O que permite configurar |
| --- | --- |
| Temas | Combinações prontas de cores e fundos. |
| Fundo | Papel de parede, vídeo, GIF, cor sólida e efeitos. |
| Relógio | Horário, data, fontes e efeitos de texto. |
| Logo | Texto do logotipo e mensagem pessoal. |
| Pesquisa | Barra de pesquisa, buscador e sugestões automáticas. |
| Atalhos | Sites favoritos, links superiores e menu Google Apps. |
| Layout | Posição dos elementos, alinhamento e animações. |
| Ajustes | Cor do painel, importação de fonte, backup e restauração. |

## Personalização

### Temas e aparência do painel

Em **Temas**, escolha uma das seis combinações prontas: Aurora, Meia-noite, Carmesim, Lavanda, Dunas ou Floresta. Um tema altera o fundo e as cores principais, sem redefinir os textos, fontes, posições ou atalhos.

Para alterar somente os detalhes da interface de configuração, acesse **Ajustes → Aparência do painel → Cor de destaque**. Escolha azul, vermelho, verde ou branco/monocromático.

### Papel de parede

1. Abra o painel e selecione **Fundo**.
2. Em **Meu wallpaper**, clique em **Escolher wallpaper**.
3. Selecione uma imagem, GIF ou vídeo do computador.
4. Ajuste o preenchimento, zoom e posição conforme desejar.
5. Em **Efeitos do fundo**, personalize escurecimento, desfoque, luminosidade e saturação.

| Tipo | Formatos aceitos | Limite |
| --- | --- | --- |
| Imagem | PNG, JPEG/JPG, WebP, GIF, AVIF e BMP | 50 MB |
| Vídeo | MP4, WebM e Ogg | 50 MB |

Os vídeos são reproduzidos em loop, sem som, e pausados quando a guia fica inativa. A reprodução depende dos codecs compatíveis com o navegador. Também é possível usar uma cor sólida ou um degradê de três cores sem importar arquivos.

**Dica:** se o relógio e a pesquisa estiverem difíceis de ler sobre a imagem, aumente um pouco o escurecimento do fundo.

### Relógio e data

Em **Relógio**, personalize o horário e a data separadamente. É possível:

- Escolher o formato de 12 ou 24 horas, mostrar segundos e AM/PM.
- Utilizar o fuso horário do dispositivo ou selecionar outro fuso.
- Alterar o formato da data e exibi-la em letras maiúsculas.
- Ajustar fonte, peso, tamanho, cor, opacidade, espaçamento, alinhamento e itálico.
- Aplicar sombras, brilho, degradê e efeito de vidro.
- Ocultar o relógio ou a data sem remover suas configurações.

O relógio acompanha a hora real do dispositivo ou do fuso selecionado. Ele não altera o horário do computador.

### Efeito de vidro nas fontes

O efeito de vidro pode ser aplicado individualmente ao relógio, à data, ao logotipo e à mensagem pessoal.

1. Abra as configurações do elemento desejado.
2. Clique no botão **Vidro** ou localize a seção correspondente ao elemento.
3. Ative **Ativar modo vidro**.
4. Ajuste a intensidade da cor, o desfoque dentro das letras, o reflexo de luz, o contorno e a saturação.

Para um resultado semelhante ao da tela de bloqueio do iPhone, experimente uma fonte seminegrito ou negrito, com transparência e reflexos suaves.

O efeito é uma aproximação visual em CSS e Canvas, inspirada no Liquid Glass. Sua aparência varia de acordo com a fonte, o wallpaper e a renderização do navegador. Quando ativado, tem prioridade sobre o degradê de texto convencional.

### Fontes personalizadas

1. Acesse **Ajustes → Minha fonte → Importar fonte**.
2. Selecione um arquivo TTF, OTF, WOFF ou WOFF2 de até 10 MB.
3. A fonte importada será aplicada inicialmente ao relógio.
4. Para usá-la nos demais elementos, abra a configuração de fonte de cada um e selecione **Minha fonte (upload)**.

É possível manter uma fonte importada por vez. As demais opções de fontes dependem das fontes disponíveis no dispositivo.

### Logotipo e mensagem pessoal

Em **Logo**, substitua o texto Google por qualquer palavra, nome ou frase. Também é possível esconder o logotipo e manter somente o relógio, a data e a pesquisa.

A seção **Mensagem pessoal** permite adicionar um texto independente, com as mesmas opções de tipografia e efeitos.

### Barra de pesquisa

Em **Pesquisa**, configure a aparência e o comportamento da barra:

- Largura, altura e arredondamento.
- Cor, transparência, fonte e texto de dica.
- Cor e espessura da borda, sombra e desfoque de vidro.
- Exibição da lupa e do botão de pesquisa.
- Buscador: Google, Bing, DuckDuckGo, Brave, Yahoo ou personalizado.

Para um buscador personalizado, informe uma URL HTTP ou HTTPS que contenha `{query}` no lugar do termo pesquisado. Exemplo:

```text
https://www.google.com/search?q={query}
```

Digite o que deseja pesquisar e pressione Enter para abrir os resultados.

### Atalhos favoritos

Em **Atalhos → Meus sites**, adicione até 24 sites favoritos no grupo central da tela.

1. Clique em **+ Adicionar atalho**.
2. Informe um nome, endereço e um emoji, letra ou símbolo como ícone.
3. Use a seta para subir um atalho na lista ou o botão `×` para removê-lo.
4. Em **Aparência**, ajuste tamanho, espaçamento, cor, opacidade, arredondamento, nomes e abertura em outra guia.

Caso prefira uma tela minimalista, desative **Exibir atalhos**.

### Links do canto superior direito

Em **Atalhos → Links do canto superior**, personalize até oito links de texto, independentemente dos atalhos centrais.

Gmail, Drive e Agenda são os links padrão. Você pode adicionar outros aplicativos do catálogo, criar links próprios, editar nomes e URLs, mudar a ordem ou remover todos os links. Há também uma opção para restaurar os três links padrão.

Em **Atalhos → Google Apps**, altere a cor, opacidade, tamanho e espaçamento dos links superiores.

### Google Apps

O botão de nove pontos, no canto superior direito, abre um menu com 21 aplicativos e um link para outros produtos do Google, incluindo Gmail, Drive, Agenda, YouTube, Gemini, Maps e Documentos.

Em **Atalhos → Google Apps**, é possível exibir ou ocultar o menu, escolher o estilo escuro, claro ou vidro e definir se os links abrem em outra guia.

O menu é uma recriação local do seletor de aplicativos do Google. Os links usam a sessão já existente no site de destino, mas não são sincronizados com a conta Google.

## Sugestões de pesquisa do Google

O preenchimento automático (autocomplete) mostra sugestões enquanto você digita na barra de pesquisa. A funcionalidade é opcional e está desativada por padrão.

### Como ativar

1. Abra **Personalizar → Pesquisa** (pelo ícone de ajustes no canto inferior direito).
2. Na seção **Pesquisa**, selecione **Google** como buscador.
3. Na seção **Sugestões de pesquisa**, ative **Ativar sugestões do Google**.
4. Aceite a autorização solicitada pelo Chrome, caso concorde com o acesso.
5. Clique em **Testar conexão** para verificar se o serviço está respondendo.
6. Clique em **Concluir** e digite, por exemplo, `homem aranha` na barra de pesquisa.

As sugestões são consultadas a partir de dois caracteres, após uma breve pausa na digitação. Se houver resultados, eles aparecerão em uma lista próxima à barra de pesquisa. Use as setas para selecionar uma sugestão, Enter para pesquisar ou Esc para fechar a lista.

### Aparência das sugestões

| Configuração | Opções |
| --- | --- |
| Aparência da lista | Vidro, escuro ou claro |
| Quantidade de sugestões | 3 a 10 |
| Opacidade da lista | 65% a 100% |

### Caso as sugestões não apareçam

- Confira se o buscador selecionado é o Google e se as sugestões estão ativadas.
- Clique em **Autorizar acesso** e depois em **Testar conexão**. O teste consulta o termo `homem aranha` e informa se recebeu sugestões ou encontrou algum erro.
- Se o servidor principal não responder, experimente **Permitir servidor alternativo (www.google.com)**, conceda a permissão adicional caso concorde e repita o teste.
- Se ainda houver falha, consulte a mensagem apresentada e verifique a conexão com a internet ou possíveis bloqueios de rede.

A extensão usa um serviço não documentado de sugestões do Google, que pode mudar, ficar indisponível ou não retornar resultados. A busca comum por Enter continua funcionando mesmo quando as sugestões falham.

> **Privacidade:** com as sugestões ativadas, o texto digitado é enviado ao Google antes de você pressionar Enter. Não ative a função caso prefira enviar somente as pesquisas confirmadas. Consulte a seção [Privacidade e permissões](#privacidade-e-permissões).

## Organização dos elementos

Você pode posicionar livremente o relógio, a data, o logotipo, a barra de pesquisa, os atalhos centrais e a mensagem pessoal.

1. Abra o painel de personalização para entrar no modo de edição.
2. Clique diretamente no elemento desejado e arraste-o com o mouse.
3. Ao aproximar o elemento do centro da tela ou do centro de outro elemento, as guias inteligentes ajudam no alinhamento.
4. Solte o mouse na posição desejada.
5. Clique em **Concluir**.

### Edição em tela cheia

Para visualizar a composição usando toda a largura da nova guia, clique no botão de expandir no cabeçalho do painel ou em **Layout → Mover em tela cheia**. Isso evita que a largura do painel lateral influencie a prévia de posicionamento.

### Alinhamento inteligente

Em **Layout → Movimento**, você pode ativar ou desativar o encaixe no centro, o alinhamento com outros elementos e ajustar a distância de encaixe. Segure Shift enquanto arrasta para mover sem encaixe.

Para um ajuste ainda mais preciso, use os controles de posição horizontal e vertical de cada elemento ou as setas do teclado com o elemento focado durante a edição.

### Personalização por duplo clique

Dê dois cliques no relógio, data, logotipo ou mensagem para abrir diretamente a seção de configuração correspondente. A barra de pesquisa e os atalhos também permitem esse atalho durante o modo de edição.

### Animações

Em **Layout → Movimento → Animação ao abrir**, escolha entre nenhuma animação, desvanecer, subir suavemente ou aproximar. Use **Visualizar animação** para conferir o efeito.

## Atalhos de teclado

| Atalho | Ação |
| --- | --- |
| `Ctrl + T` / `Command + T` | Abrir nova guia. |
| `Alt + Shift + P` | Abrir ou fechar o painel, com a página da extensão focada. |
| `Esc` | Fechar a lista de sugestões, o menu Google Apps ou sair da edição, conforme o contexto. |
| `↑` / `↓` na pesquisa | Navegar pelas sugestões disponíveis. |
| `Enter` na pesquisa | Pesquisar o texto ou a sugestão selecionada. |
| Setas direcionais na edição | Mover o elemento focado com precisão. |
| `Shift + seta` na edição | Mover o elemento em passos maiores. |
| `Shift` durante o arraste | Desativar temporariamente o encaixe magnético. |
| `Enter` no elemento focado durante a edição | Abrir suas configurações. |

## Backup e restauração

As configurações são armazenadas no perfil local do navegador. Não há sincronização automática com outros computadores.

### Exportar backup

1. Acesse **Ajustes → Backup e restauração**.
2. Clique em **Exportar backup completo**.
3. Guarde o arquivo `nova-studio-backup.json` em um local seguro.

O backup inclui preferências, posições, atalhos, wallpaper e fonte importada, quando presentes. Como pode conter arquivos pessoais, evite compartilhá-lo sem conferir seu conteúdo.

### Importar backup

1. Acesse **Ajustes → Backup e restauração**.
2. Clique em **Importar backup**.
3. Selecione o arquivo JSON exportado pelo Nova Studio.
4. Confirme a substituição das configurações atuais.

As permissões opcionais do Chrome não são transferidas pelo backup. Se necessário, autorize novamente as sugestões do Google no navegador de destino.

### Restaurar configurações originais

Em **Ajustes → Restaurar padrão**, clique em **Restaurar todas as configurações** e confirme. Essa ação apaga os ajustes personalizados e os arquivos importados. Exporte um backup antes de restaurar.

## Atualização da extensão

Se já tiver o Nova Studio instalado, não é necessário desinstalá-lo para atualizar.

1. Exporte um backup completo em **Ajustes**.
2. Extraia o ZIP da versão 1.6.1.
3. Substitua os arquivos na pasta da extensão que já está carregada no Chrome, mantendo o mesmo caminho.
4. Acesse `chrome://extensions/`.
5. Localize o Nova Studio e clique no ícone de recarregar.
6. Abra uma nova guia e confira a versão e suas personalizações.

A atualização mantém as mesmas chaves de armazenamento e deve preservar as preferências locais quando feita na pasta original. Se necessário, restaure o backup. Não remova a extensão antes de atualizar, pois isso pode apagar os dados locais.

## Solução de problemas

| Problema | O que fazer |
| --- | --- |
| Não consigo carregar a extensão | Extraia o ZIP, ative o Modo do desenvolvedor e selecione a pasta que contém `manifest.json`. |
| A nova guia continua igual | Confirme se o Nova Studio está ativado em `chrome://extensions/` e se aceitou manter a nova página. |
| Não aparece o autocomplete | Selecione Google como buscador, ative as sugestões, autorize o acesso e teste a conexão. |
| O wallpaper ou vídeo não carrega | Confira o formato e o limite de 50 MB. Para vídeo, experimente outro arquivo compatível. |
| Não consigo arrastar os elementos | Abra o painel ou entre no modo de edição em tela cheia. |
| A pesquisa ou os atalhos não abrem | Clique em **Concluir** para sair da edição. Durante a edição, a navegação dos elementos é bloqueada. |
| Minha fonte não aparece | Confira o formato e o limite de 10 MB e selecione **Minha fonte (upload)** no elemento desejado. |
| A hora está incorreta | Confira o horário do sistema e o fuso selecionado nas configurações do relógio. |
| As alterações do código não aparecem | Recarregue a extensão em `chrome://extensions/` e abra uma nova guia. |

### Como esconder o rodapé do Chrome

A faixa inferior com o nome da extensão e o botão **Personalizar o Chrome** pertence ao navegador, não ao Nova Studio.

Se a sua versão do Chrome oferecer essa configuração, clique com o botão direito sobre o rodapé e escolha a opção de ocultá-lo, ou procure **Rodapé** em **Personalizar o Chrome**. A extensão não pode alterar essa configuração diretamente.

### Como voltar para a nova guia original

Acesse `chrome://extensions/` e desative o Nova Studio. Se desejar removê-lo definitivamente, exporte primeiro o backup, pois a desinstalação pode apagar os dados locais.

## Privacidade e permissões

- Preferências ficam no `localStorage` e arquivos importados no `IndexedDB` do perfil local.
- A extensão não possui telemetria nem solicita acesso ao histórico, favoritos, e-mails ou conta Google.
- Para a personalização e a busca comum, não é necessário conceder permissões de domínio opcionais.
- As sugestões online podem solicitar acesso a `https://suggestqueries.google.com/*` e, opcionalmente, a `https://www.google.com/*` para o servidor alternativo. O Chrome autoriza o domínio; o código utiliza o endpoint de sugestões, sem cookies nem referenciador.
- O texto digitado com as sugestões ativadas é enviado ao Google, que pode registrar essas solicitações conforme suas políticas. Desative o recurso e o servidor alternativo se não quiser utilizá-los; a extensão tenta revogar as permissões correspondentes.

O Nova Studio substitui apenas a página de nova guia. Não altera a barra de endereços, o tema geral do Chrome ou a página Google.com. Não oferece Google Lens, pesquisa por voz ou as sugestões nativas personalizadas pelo histórico do Chrome.

## Informações técnicas

O projeto utiliza HTML, CSS e JavaScript puro, com Manifest V3. Não requer compilação ou dependências externas para instalação.

```text
nova-studio/
├── manifest.json       # Configuração da extensão
├── index.html          # Estrutura da nova guia
├── styles.css          # Aparência, layout e efeitos
├── app.js              # Funcionalidades e personalização
├── icons/              # Ícones da extensão (16, 32, 48 e 128 px)
├── google-icons/       # Ícones ilustrativos do menu Google Apps
└── README.md           # Guia de instalação e utilização
```

**Status da versão 1.6.1:** os testes anteriores do projeto verificaram a interface e o diagnóstico do autocomplete com permissões e respostas simuladas no Chromium. A conexão real com o serviço do Google não pôde ser validada naquele ambiente. Por isso, use **Testar conexão** para conferir o funcionamento no seu navegador.

---

**Nova Studio — Seu navegador, do seu jeito.**
