### Notion de caractère

* Le type char permet de stocker des nombres compris entre -128 et 127.
* Si l'on utilise le format %c il s'affichera le caractère associé (lettre ou symbole)
* Si l'on utilise le format %d il s'affichera le code ASCII correspondant à ce
caractère.
* Les apostrophes ' ...' sont utilisées pour les caractères.

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    int i;
    for(i-0; i<127; i++)
    {
        printf("ASCII %d : %c \n", i,i);
    }
    return 0;
}
```