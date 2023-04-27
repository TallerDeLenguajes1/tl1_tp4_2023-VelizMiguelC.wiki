Welcome to the tl1_tp4_2023-VelizMiguelC wiki!
#include <stdio.h>
#include <stdlib.h>

struct Tarea{
    int TareaID; //Numerado en ciclo iterativo
    char *Descripcion; //
    int Duracion; // entre 10 – 100
}typedef Tarea;
struct Nodo{
    Tarea T;
    Nodo *Siguiente;
}typedef Nodo;

Nodo* creartarea();

int main (){
    Nodo
}

Nodo* creartarea(){
    Nodo* tarea=(Nodo)malloc(sizeof(Nodo));
    int aux,i=0;
    printf("Desea crear una tarea nueva");
    scanf("%d",&aux);
    while (aux=0)
    {
        tarea->T.TareaID=i+1;
         
    }
    
}
