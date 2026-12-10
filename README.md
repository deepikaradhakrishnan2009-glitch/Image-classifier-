#include <stdio.h>
int main()
{
    int choice;
    printf("1 - Pen\n");
    printf("2 - Book\n");
    printf("3 - Bottle\n");
    printf("Enter number: ");
    scanf("%d", &choice);

    if(choice == 1)
        printf("This is Pen");
    else if(choice == 2)
        printf("This is Book");
    else if(choice == 3)
        printf("This is Bottle");
    else
        printf("Not Found");

    return 0;
}
