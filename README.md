# ABHINAV-SINHA-SOC-14-ROLL-NO.3-POINTERS-
for Nov 28


#include <stdio.h>
int main()
{
    int a=10;
    int *p=&a;

    printf("\n\t a=%d",a);
    printf("\n\t a=%p",&a);
    printf("\n\t *p=%d",*p);
    printf("\n\t p=%p",p);
    printf("\n\t &p=%p",&p);

    return 0,
}

#include <stdio.h>
int main()
{
    int a=10;
    int *p=&a;
    int *** ptr =&p;

    printf("\n\t a=%d",a);
    printf("\n\t p=%p",&p);
    printf("\n\t ptr=%p",ptr);
    printf("\n\t &a=%p",&a);
    printf("\n\t &p=%p",&p);
    printf("\n\t ptr=%p",ptr);
    printf("\n\t p=%d",&p);
    printf("\n\t *ptr=%p",*ptr);
    printf("\n\t ptr=%d",ptr);
}

return 0;
