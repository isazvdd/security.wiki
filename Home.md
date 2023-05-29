# Tarefa 01 - Breaking Cryptography
Usando o seguinte código abaixo, referente ao programa chamado "histograma", é possível descobrir a chave dos arquivos `3CWp9sI1` e `SgTAPSra`, além da frequência dos caracteres.

```
#include <stdio.h>
#include <stdlib.h>

#define SIZE 256
#define USAGE                                                           \
    "Prints the amount of occurrences of each byte on a given file.\n" \
    "The result is printed to standard output.\n\n"                     \
    "%s <min> <file>\n"                                                 \
    "  <min>  - Minimum amount of occurrences.\n"                      \
    "  <file> - File to read.\n"

int main(int argc, char **argv)
{
    unsigned int i, h[SIZE];
    unsigned char c;
    FILE *f;
    int k;

    if (argc == 3)
    {
        k = atoi(argv[1]);

        for (i = 0; i < SIZE; i++)
            h[i] = 0;

        f = fopen(argv[2], "r");

        if (f)
        {
            while (fread(&c, 1, 1, f))
                h[c] += 1;
        }

        for (i = 0; i < SIZE; i++)
            if (h[i] >= k)
                printf("%.2x %d\n", i, h[i]);
    }
    else
        printf(USAGE, argv[0]);

    return 0;
}
```

## 3CWp9sI1
Usando o código acima, é possível compilar usando gcc através do seguinte comando:


``` 
gcc src/histogram.c -o src/histogram 
```


Execute o histograma, informando o tamanho e o arquivo a ser usado:

``` 
./src/histogram 256 encrypted/3CWp9sI1 
```

Como resultado, teremos a seguinte saída:

```
...
5d 339
73 3097
75 16
7a 13
7b 24
...
```

Observando a linha 73 (em hexadecimal), ou 115 (em decimal), podemos notar que é o caractere que se repete com mais frequência, ocorrendo 3097 vezes. Portanto, podemos dizer que a chave usada para o arquivo `3CWP9sI1` é `115`.

Usando essa chave para decifrar o arquivo com o algoritmo `caesar.c`, obtemos o arquivo `decrypted/3CWp9sl1.decrypted`. 
Esse arquivo é uma cópia da licença pública geral **GNU (GNU General Public License)**.


## SgTAPSra

Seguindo os mesmos passos acima, teremos a seguinte saída:

```
...
60 8421
61 40511
62 2737
70 2734
81 4187
a9 5016
ea 2853
...
```

Observando a linha 61 (em hexadecimal) e convertendo para decimal, obtemos 97, podemos ver, então, que esse é o caractere que mais se repete. Portanto, é possível dizer que a chave para o arquivo será 97.

Usando essa chave para decifrar o arquivo com o algoritmo do arquivo `ceaser.c`, obtemos o arquivo decrypted/3CWp9sl1.decrypted, que é o programa `"ls"`.

## vevxaYL8
Para encontrar a chave deste arquivo, precisaremos usar outro método. Usando o seguinte script, é possível verificar quais chaves resultam em algum conteúdo:

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        printf("<file>");
    }
    else
    {
        char *file = argv[1];
        char command[255];
        for (int i = 0; i < 257; i++)
        {
            sprintf(command, "./src/caesar -%d %s > out.out", i, file);
            system(command);
            sprintf(command, "file out.out | grep -ve data$ && echo 'key: %d' && ./src/caesar -148 encrypted/vevxaYL8 > decrypted/vevxaYL8_%d", i, i);
            system(command);
        }
    }
    return 0;
}
```

Executando o código acima, obteremos a seguinte saída:

```
out.out: bzip2 compressed data, block size = 900k
key: 24
out.out: SysEx File - Fender
key: 106
out.out: DOS executable (COM)
key: 111
out.out: DOS executable (COM)
key: 113
out.out: OpenPGP Public Key
key: 148
out.out: OpenPGP Secret Key
key: 149
out.out: COM executable for DOS
key: 162
out.out: OpenPGP Public Key
key: 191
out.out: OpenPGP Public Key
key: 192
out.out: OpenPGP Public Key
key: 193
out.out: OpenPGP Public Key
key: 194
out.out: PGP Secret Sub-key -
key: 195
out.out: OpenPGP Secret Key
key: 196
out.out: OpenPGP Secret Key
key: 197
out.out: OpenPGP Secret Key
key: 198
out.out: DOS executable (COM, 0x8C-variant)
key: 206
```

Testando a primeira opção e descomprimindo com o seguinte comando:

```
bzip2 -dk [arquivo]
```

Como resultado, obteremos um arquivo [arquivo].out. Lendo o conteúdo desse arquivo, podemos ver que se trata de um arquivo **XML** .
