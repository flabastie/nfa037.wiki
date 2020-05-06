* [Home](https://github.com/flabastie/nfa037/wiki)

**Déclaration et affectation pointeur**
```
int VAR1;
int *P = NULL;
P = &VAR1;
```

**Afficher l'adresse d'une variable**
```
printf("%p",&VAR1);
```
%p :  pour afficher l'adresse en hexadécimal   
%ld : pour afficher en entier long (génère un warning)   

**Contenu stocké à une adresse donnée par un pointeur**

```
int *P1;
// affiche l'adresse pointée
printf("%p",P1);
// affiche le contenu stocké à cette adresse
printf("%d",*P1);
```
