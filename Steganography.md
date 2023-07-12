# Scripts de esteganografia

Os scripts **`hide.py`** e **`show.py`** são projetos relacionados que envolvem a ocultação e extração de dados de um arquivo secreto em uma imagem. O objetivo desses scripts é fornecer um método de esteganografia, que é a prática de ocultar informações sensíveis dentro de outros arquivos, como imagens, sem que isso seja facilmente perceptível. Vamos analisar cada um dos scripts em detalhes.

1. **`hide.py`**

O script **`hide.py`** é responsável por ocultar o arquivo secreto dentro de uma imagem. Ele utiliza a biblioteca OpenCV (Open Source Computer Vision) para manipular as imagens. O processo de ocultação começa lendo o nome do arquivo de imagem e do arquivo secreto como argumentos de linha de comando. A imagem é carregada usando o OpenCV e é armazenada como uma matriz numpy.

Em seguida, o arquivo secreto é aberto em modo de leitura binária. O script lê os bytes do arquivo secreto um a um e substitui os bits menos significativos de cada componente de cor (vermelho, verde, azul e alfa) dos pixels da imagem pelos bits do arquivo secreto. Esse processo é repetido até que todos os bytes do arquivo secreto sejam ocultados na imagem.

Após ocultar todos os bytes do arquivo secreto, o tamanho do arquivo é calculado e armazenado. Os bits do tamanho do arquivo são divididos em quatro partes de dois bits cada, utilizando uma função auxiliar. Os oito bytes do tamanho do arquivo são então substituídos pelos componentes de cor dos pixels da imagem.

Por fim, a imagem modificada, agora contendo o arquivo secreto oculto, é salva em um novo arquivo chamado 'secret.png'. O resultado é uma imagem que aparenta ser normal, mas que contém dados secretos incorporados em seus componentes de cor.

1. **`show.py`**

O script **`show.py`**, por sua vez, é responsável por extrair o arquivo secreto de uma imagem ocultada. Ele também utiliza a biblioteca OpenCV. Ao receber o nome do arquivo de imagem como argumento de linha de comando, o script carrega a imagem usando o OpenCV e a armazena como uma matriz numpy.

Em seguida, o código percorre todos os pixels da imagem e extrai os dois bits menos significativos de cada componente de cor. Os bytes são combinados novamente para reconstruir o arquivo secreto original. Esse arquivo é então salvo em um arquivo de saída especificado pelo usuário ou em um nome padrão, caso nenhum nome de arquivo de saída seja fornecido.

Os scripts **`hide.py`** e **`show.py`** fornecem uma maneira de ocultar e extrair arquivos secretos dentro de imagens usando a técnica de esteganografia. Esses scripts podem ser úteis em situações em que é necessário transmitir informações sensíveis de forma discreta. No entanto, é importante observar que o uso de esteganografia pode ser considerado ilegal ou antiético em certos contextos.

Portanto, é fundamental que o usuário desses scripts garanta que as técnicas de ocultação e extração sejam usadas de maneira legal e ética. O uso indevido ou irresponsável desses métodos pode resultar em consequências legais e prejudicar a privacidade e a segurança de terceiros.