### Écriture dans un fichier texte : fputc

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    FILE* fic = NULL;
    fic = fopen("Fichier1.txt","a");
    
    if(fic != NULL)
    {
        fputc('1',fic);
        fclose(fic);
        printf("Ecriture ok\n");
    }
    else
        printf("Ouverture impossible\n");
    return 0;
}
```

### Instruction d'écriture fputs

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    FILE* fic = NULL;
    fic = fopen("Fichier1.txt","w");
    
    if(fic != NULL)
    {
        fputs("Premiere ecriture dans un fichier",fic);
        fclose(fic);
        printf("Ecriture ok\n");
    }
    else
        printf("Ouverture impossible\n");
    return 0;
}
```