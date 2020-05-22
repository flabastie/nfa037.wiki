### printf est remplacé par cout <<

```
// c
printf ("la variable A vaut %d \n" , A);

// c++
cout << "la variable A vaut : "<< A << endl ;

// ou bien
cout << "la variable A vaut:"<< A << "\n";
```

### scanf est remplacé par cin>>

```
// c
scanf ("%d " , &A) ;

// c++
cin >> A ;
```

### malloc remplacé par new

```
// c
Maillon *P = malloc (sizeof(*P));

// c++
Maillon *P = New (Maillon);

// allocation d'un tableau de 100 entiers
int *Tab= new int [100];
```

### free remplacé par delete

```
// c
free(P);

// c++
delete P ;

// destruction d'un tableau Tab de 100 entiers
delete [ ] Tab;

```

### Exemple 1 - do while

```
#include <iostream>
#include <cstdio>
#include <cstdlib>
using namespace std;

int main(int argc, const char * argv[]) {
    int nb;
    
    do{
        cout << "Quel entier voulez-vous saisir ? " << endl;
        cin >> nb;
    } while (nb<0);
    cout << "Vous avez saisi l'entier : " << nb << endl;
    
    return 0;
}
```

