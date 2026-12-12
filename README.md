# Transcrição com Locutores

Transcreva áudios, vídeos e gravações do microfone diretamente no navegador. O aplicativo gera texto com marcações de tempo e pode agrupar as falas por locutor. Você pode revisar o resultado na própria página e baixar o texto ou as legendas.

## Recursos

- Entrada por seleção de arquivo, arrastar e soltar ou gravação pelo microfone.
- Transcrição em 18 idiomas, incluindo português, inglês e espanhol.
- Dois modelos de transcrição. **Whisper Base** tem download menor e **Whisper Small** prioriza a precisão.
- Diarização opcional, com detecção automática ou seleção manual de 1 a 8 locutores.
- Reprodução do áudio com destaque do trecho atual e navegação pelas marcações de tempo.
- Edição do texto, renomeação dos locutores e reatribuição de trechos a outro locutor.
- Cópia do texto e exportação em TXT, SRT e WebVTT.
- Recuperação da última transcrição no mesmo navegador.

## Como executar

Use um navegador atualizado. O projeto é uma página estática e dispensa instalação de pacotes, backend, banco de dados e chave de API.

1. Salve o código HTML original como `index.html`. Se estiver usando a cópia colada em Markdown, extraia o HTML primeiro para remover a formatação da tabela e os escapes do Markdown.
2. Coloque o `index.html` e este `README.md` na raiz do repositório.
3. Para testar localmente com Python 3, abra o terminal nessa pasta e execute:

   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```

   No Windows, use `py` no lugar de `python` se esse for o comando disponível.
4. Abra [http://localhost:8000](http://localhost:8000). Ao transcrever pela primeira vez, mantenha a conexão com a internet para baixar a biblioteca e os modelos.

Para publicar uma demonstração no **GitHub Pages**, abra **Settings → Pages**, selecione **Deploy from a branch** e escolha a branch que contém o `index.html` com a pasta **/ (root)**. Depois do deploy, use a URL exibida pelo GitHub Pages. A gravação pelo microfone precisa de permissão do navegador e deve ser usada em HTTPS ou em `localhost`.

## Como usar

1. Selecione um áudio ou vídeo, ou clique em **Gravar pelo microfone** e encerre a gravação quando terminar.
2. Escolha o idioma falado no arquivo e o modelo Whisper. Para entrevistas e podcasts, mantenha **Identificar locutores** ativado. Se já souber quantas pessoas falam, informe a quantidade.
3. Clique em **Transcrever** e aguarde. A interface mostra o progresso e exibe os trechos à medida que ficam prontos.
4. Clique em uma marca de tempo para ouvir a fala correspondente. Corrija o texto e ajuste os locutores antes de exportar.

| Formato | Uso |
| --- | --- |
| TXT | Texto com marcações de tempo para leitura, revisão ou arquivamento |
| SRT | Legendas para editores e players que aceitam SubRip |
| VTT | Legendas WebVTT para uso na web |

A abertura de MP3, WAV, M4A, OGG, MP4 e WebM depende dos codecs que o navegador consegue decodificar. Se um arquivo falhar, tente uma versão em MP3 ou WAV.

## Como funciona

| Componente | Função |
| --- | --- |
| HTML, CSS e JavaScript | Interface, controle de reprodução, edição e exportação |
| Web Audio API | Decodifica o arquivo e prepara o áudio mono a 16 kHz |
| Web Worker | Executa o processamento dos modelos fora da thread da interface |
| Transformers.js 4.3.2 | Carrega e executa os modelos ONNX no navegador |
| Whisper Base ou Small | Converte fala em texto com marcações de tempo |
| pyannote segmentation 3.0 | Detecta atividade de fala e segmenta a gravação |
| WeSpeaker | Extrai representações das vozes para agrupar trechos do mesmo locutor |

O Whisper tenta usar WebGPU quando disponível e recorre a WebAssembly se a inicialização na GPU falhar ou se o navegador não tiver suporte. Os modelos de diarização são executados em WebAssembly.

## Privacidade e limitações

- O áudio é processado no próprio dispositivo. A página faz requisições externas para carregar a biblioteca via jsDelivr, os modelos via Hugging Face e as fontes via Google Fonts. O navegador pode reaproveitar os modelos do cache enquanto eles estiverem disponíveis.
- O navegador guarda a última transcrição e as preferências em `localStorage`. Para voltar a ouvir o áudio junto com o texto após recarregar a página, selecione novamente o arquivo original. O botão **Limpar** remove a transcrição salva.
- A diarização estima **quem fala em cada trecho** e usa rótulos como “Locutor 1”. Falas simultâneas, ruído e vozes parecidas podem afetar a atribuição. Clonagem de timbre e síntese de voz exigem um modelo dedicado e estão fora do escopo desta versão.
- O tempo de processamento depende da duração da gravação, do modelo e do hardware. Se o navegador ficar lento ou atingir o limite de memória, tente um trecho menor ou o modelo Whisper Base.

## Autor

[skylinenando](https://github.com/skylinenando)
