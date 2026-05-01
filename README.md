# Bubble_-sort
sorting technique
#include<stdio.h>
int main()
{
    int i,j,n,a[10],temp;
    printf("enter the size of elements");
    scanf("%d",&n);
    printf("enter the elements for sorting");
    for(i=0;i<n;i++)
    scanf("%d",&a[i]);
    for(i=0;i<n-1;i++)
    {
        for(j=0;j<n-1;j++)
        {
            if(a[j]>a[j+1])
            {
            temp=a[j];
            a[j]=a[j+1];
            a[j+1]=temp;
            }
        }
    }
    printf("sorted elements");
    for(i=0;i<n;i++)
    printf("%d",a[i]);
}
