#### A: Indentation is wrong.  Indentation should be done so that the contents of each code block is further indented.  Once that block ends, content reverts to previous level of indentation.  Example below

```
...
int a=5;
int b=6;
while (b > 10){ 
    if (a > 10){
        a = 5;
        b = 6;
    }
    else{
        a = 6; 
        b = 5;
    }
    a = a+b;
}
```
#### B: You were suppose to use a constant not hard code the number 20 into your program:
```
const int numToPrint = 20;
...
for (i=0;i<numToPrint;i++){
   ...
}
```
#### C: Global variables are a bad idea.  These are variables declared outside of a function.  They lead to bad code.
```
int thisIsGlobal;
int main(void){
    int thisIsNotGlobal;
     ....
}
```
#### E: Program needs a comment describing what it does.  It is better to do that than to document extensively in code. 

#### F: variable names should follow camel casing rules:
* generally lower case
* capitalize first letter of each word except the first
```
int camelCaseVariable;
int NotCamelCaseBecauseFirstWordWasUpperCase;
int alsonotcamelcasebecausewordsafterfirstarenotcapitals;
```