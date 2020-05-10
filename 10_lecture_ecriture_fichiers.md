### Écriture dans fichier texte : fputc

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

### fputs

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

### fprintf

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    int Annee;
    FILE* fic = NULL;
    fic = fopen("Fichier1.txt","w");
    
    if(fic != NULL)
    {
        printf("Quelle est l'année en cours ? ");
        scanf("%d",&Annee);
        // écriture dans le fichier
        fprintf(fic, "Annee actuelle : %d", Annee);
        
        fclose(fic);
        printf("Ecriture ok\n");
    }
    else
        printf("Ouverture impossible\n");
    return 0;
}
```

### Lecture dans fichier texte : fgetc

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    int caract;
    FILE* fic = NULL;
    fic = fopen("en.lproj/Fichier1.txt","r");
    
    if(fic != NULL)
    {
        do{
            caract = fgetc(fic);
            printf("%c",caract);
        } while (caract != EOF);
        
        printf("\n\n");
        fclose(fic);
    }
    else
        printf("Ouverture impossible\n");
    return 0;
}
```

### fscanf

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    double V1,V2;
    FILE* fic = NULL;
    fic = fopen("Fichier1.txt","r");
    
    if (fic != NULL)
    {
        fscanf(fic, "%lg %lg", &V1,&V2);
        fclose (fic);
    } else
        printf("Ouverture impossible\n");
    
    printf("%lg\t%lg \n", V1,V2);
    return 0;
}
```

### Modes d'ouverture des fichiers

* r (mode lecture ; le fichier doit exister)
* a (mode écriture ; on écrit à la fin du fichier ; le fichier peut ne pas exister)
* w (mode écriture ; efface contenu fichier + écrit; le fichier peut ne pas exister)
* r+ (mode lecture / écriture ) en effaçant l'existant

### Position curseur dans fichier texte

* ftell : position actuelle du curseur      
  long ftell (FILE* file);
* fseek : permet de déplacer le curseur à une position connue   
  int fseek (FILE* file, long décalage, int postionDebut);
* seek_set : indique le début du fichier
* seek_end : indique la fin du fichier
* seek_cur : indique la position courante dans le fichier

### Notion de fin de fichier avec EOF et feof

La fin d'un fichier est marquée par le symbole EOF (End Of File)   
La fonction feof permet de rechercher la fin d'un fichier   
feof(fic) renvoie vraie si fin de fichier atteinte   
Exemple : while (!feof(fic)) ...    

### Notion de chemin d'accès

Si l'on ne précise pas son chemin d'accès,    
le fichier texte devra être placé sur le même disque    
et dans le même dossier que le programme exécutable.

### Renommer et supprimer des fichiers sur un disque

* int rename(const char* ancienNom, const char* nouveauNom);
* int remove(const char* fichierASupprimer);