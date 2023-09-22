Comenzamos a ver programación en c en un simulador llamado GDB online, es muy facil de usar y lo recomiendo si van iniciando aunque antes de todo deberían ver un poco de teoría para entender mejor la funcion de cada uno de los elementos, anexaré un ejemplo de nuestro primer codigo.

  #include <stdio.h>

void main(void)
{
    
//declaracion de variables
int edad; 
int años;

//cuerpo del programa

printf("hola \n\n");
printf("'¿cual es tu edad?");
scanf("%d", & edad);
printf("\n tienes %d años \n", edad);
años= edad *365 ;
printf("tienes %d  dias vividos", años);


return;
}