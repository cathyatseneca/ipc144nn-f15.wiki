### Question 1: Programming
Complete the following function.
The function aboveBelow is passed:
* an integer (value)
* an array (data)
* the size of the array (size)  
* 3 integer pointers (above,below,and equal). 

It will count the number of values in the array that are higher than value, lower than value and equal to value and pass those values back through the pointers above, below and equal respectively.

Sample main:  This is just an example showing how the function could be used.  It is not the only way that it may be used, your program must work to spec and not just on the data below.
<pre>
int main(void){
   int small,big,same;
   int array[10]={1,2,3,4,5,6,9,10,8,7};
   aboveBelow(5,array,10,&small,&big,&same);
   printf("small is %d, big is %d, same is %d\n",small,big,same);
}
</pre>

above main program, along with your aboveBelow () function will result in the following output:
small is 4, big is 5, same is 1
<pre>
void aboveBelow(int value, int data[],int size, int* above, int* below, int* equal){














}
</pre>

### Question 2

What is the EXACT output of the following program? 
```
#include <stdio.h>
#include <string.h>

void sunlight(char rose[],char clover[],int red){
    int i;
    int j=red-1;
    for(i=red+1;i<red*2+1;i++){
        rose[i]=clover[j--];
    }
    rose[red*2+1]='\0';
}

int main(void){
    char leaf[5]="abcd";
    char flower[8];
    int numPetals=8;
    if(numPetals % 2){
        numPetals=2;
    }
    else{
        numPetals=3;
    }

    printf("%d - %s\n",numPetals,leaf);

    strcpy(flower,leaf);
    printf("%s\n",flower);

    sunlight(flower,leaf,numPetals);
    printf("%s\n",flower);
    return 0;
}
```
### Question 3:

What is the EXACT output of the following program? 
```
#include <stdio.h>	
void show(int butterfly[],int sz){
    int i;
    for(i=0;i<sz;i++){
        printf("%d ",butterfly[i]);
    }
    printf("\n");
}

void fly(int* a,int* b){
   int tmp=*a;
   *a=*b;
   *b=tmp;
}

void flutter(int butterfly[],int sz){
   int i,j;
   for(i=0;i<sz-1;i++){
       for(j=0;j<sz-1;j++){
           if(butterfly[j] < butterfly[j+1]){
               fly(&butterfly[j], &butterfly[j+1]);
           }
       }
       show(butterfly,sz);
   }          
}

int main(void){
    int data[4]={23, 15, 36, 1000};
    int i=0;
    while(i<4){
        show(data,i+1);
        i++;
    }                             
    flutter(data,4);
    show(data,4);
    return 0;
}
```

### Question 4:

What is the EXACT output of the following program?

```
#include <stdio.h>

void brew(int drink[], int liquid, int* sugar){
    drink[*sugar]=liquid;
    *sugar = *sugar + 1;
}
void show(int array[],int size){
    int i;
    for(i=0;i<size;i++){
        printf("%d ",array[i]);
    }
    printf("\n");
}
int main(void){
    int tea[4] = {6,9,4,3};
    int cream = 0;
    int coffee[6];
    int i;
    int v;
    printf("cream: %d\n",cream);
    show(tea,4);

    v = tea[0] * tea[1] + tea[2] / tea[3];
    printf("%d\n",v);

    brew(coffee,v,&cream);
    printf("cream: %d\n",cream);
    show(coffee,cream);

    for (i = 3;i>=0;i--){
        brew(coffee,tea[i],&cream);
        printf("cream: %d\n",cream);
        show(coffee,cream);
    }

    brew(coffee,tea[0]%3,&cream);
    printf("cream: %d\n",cream);
    show(coffee,cream);
    return 0;
}
```

### Question 5

#### Part 1 (10 marks): Write the following function

```
int countChar(const char string[], char letter);
```
This function is passed a null terminated character string and a single character.  It will return the number times letter occurs in string.  If letter is alphabetic, then both an upper case and lower case version of letter is considered a match.  If it is not alphabetic, then it must be an exact match to be considered a match. .  Note that the string is const, meaning that you will not be able to alter the string in any way.

For example:
```
countChar("Glunk! glunk! went the little green frog!",'g');  //will return 4 because there are 4 g's in the string

countChar("Glunk! glunk! went the little green frog!",'!');  //will return 3 because there are 3 g's in the string
```
#### Part 2 (10 marks): Write the following function:
```
char mostCommon(const char string[]);
```
This function is passed a null terminated character string.  It returns the lower case version of the most common alphabetic character in the string.  Note that the string is const, meaning that you will not be able to alter the string in any way.
```
mostCommon("Glunk! glunk! went the little green frog!");// returns the character 'e' because there are more 'e's than any 
other alphabetic character in that string.
```

