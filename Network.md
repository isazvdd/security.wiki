# Network

Relatório sobre os Scripts de Verificação de Rede

1. **`discovery.py`**:
    - O script em quetão tem como finalidade verificar o status dos hosts em uma determinada rede. Para isso, ele recebe um argumento da linha de comando que representa a rede a ser verificada. Em seguida, o script gera uma lista de endereços IP dentro dessa rede e tenta estabelecer uma conexão TCP com a porta 80 em cada um desses endereços. Os resultados da verificação são exibidos no console, indicando quais endereços IP estão "up" (acessíveis na porta 80) e quais estão "down" (inacessíveis ou com erro).
    - Para executar: O usuário precisa fornecer o argumento <net> ao executar o script para especificar a rede a ser verificada.
    
2. **`itraceroute.py`**:
    - Esse script é utilizado para verificar o estado de uma porta TCP em um host específico, utilizando o protocolo de rastreamento de pacotes ICMP. Ao ser executado, o script espera receber três argumentos da linha de comando: o host (URL ou endereço IP), a porta TCP e o valor do tempo de vida (TTL). Ele cria um soquete de recebimento que aguarda pacotes ICMP retornarem do host. Em seguida, envia um pacote UDP vazio com o TTL especificado para o host e aguarda a resposta. Com base na resposta recebida, o script imprime no console se a porta está "open" (aberta), "closed" (fechada) ou "filtered" (filtrada).
    - Para executar: O usuário precisa fornecer os argumentos <host>, <port> e <ttl> ao executar o script para verificar o estado da porta TCP no host especificado.
    
3. **`portscan.py`**:
    - é utilizado para verificar o estado de uma porta TCP em um host específico. Ele recebe dois argumentos da linha de comando: o host (URL ou endereço IP) e a porta TCP a ser verificada. O script cria um soquete e tenta estabelecer uma conexão com o host na porta TCP especificada. Dependendo do resultado da conexão, o script imprime no console se a porta está "open" (aberta), "closed" (fechada) ou "filtered" (filtrada).
    - Para executar: O usuário precisa fornecer os argumentos <host> e <port> ao executar o script para verificar o estado da porta TCP no host especificado.
    
4. **`traceroute.py`**:
    - Esse script tem como objetivo verificar a rota para um host específico usando o protocolo de rastreamento de pacotes ICMP. Ao ser executado, o script espera receber um argumento da linha de comando que representa o host (URL ou endereço IP) para o qual a rota será verificada. Ele envia pacotes UDP vazios para o host com valores de tempo de vida (TTL) crescentes. Cada pacote passa por roteadores intermediários, e o script imprime no console o número TTL e o endereço IP do roteador intermediário em cada etapa da rota até chegar ao host de destino.
    - Para executar: O usuário precisa fornecer o argumento <host> ao executar o script para verificar a rota para o host especificado.
    

Em resumo, esses scripts fornecem funcionalidades distintas para verificar o status de uma rede, verificar portas TCP específicas e rastrear a rota para hosts. Eles podem ser úteis para fins de solução de problemas de rede, auditoria de segurança ou monitoramento de disponibilidade de hosts. Eles podem ser úteis para solucionar problemas de rede, realizar auditorias de segurança ou monitorar a disponibilidade de hosts. É importante ter em mente que esses scripts utilizam recursos de rede de baixo nível e requerem privilégios administrativos para funcionar corretamente. Além disso, é essencial compreender as implicações legais e éticas do uso desses scripts, especialmente em redes ou hosts que não sejam de sua propriedade.