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

### Purge du flux d'entrée

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, const char * argv[]) {
    char L1;
    char L2;
    char buffer; // pour élimination de la fin de chaine
    
    printf("Saisissez une lettre : ");
    scanf("%c",&L1);
    scanf("%c",&buffer); // caractère résiduel mis ds variable buffer
    
    printf("Saisissez une 2ème lettre : ");
    scanf("%c",&L2);
    scanf("%c",&buffer);
    
    printf("Lettre 1: %c\n",L1);
    printf("Lettre 2: %c\n",L2);
    
    return 0;
}
```

### Notion de chaîne de caractères

* Une chaîne de caractères est un tableau de caractères,
* La chaîne de caractères est composé de symboles    
  et se termine par le symbole de fin de chaîne "\0".   
* Les guillemets " " sont utilisés pour les chaînes de caractères.

