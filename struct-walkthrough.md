What is the exact output of the following program?

```c
#include <stdio.h>
struct Flower{
  int colour_[10];
  int petals_;
};

void makeFlower(int data[],int petals, struct Flower* f){
  int i;
  for(i=0;i<petals;i++){
    f->colour_[i]=data[i];
  }
  f->petals_=petals;
}
void display(struct Flower* f){
  int i;
  for(i=0;i<f->petals_;i++){
    printf("%d ",f->colour_[i]);
  }
  printf("\n");
} 
void swim(struct Flower* f){
  int i;
  int tmp=f->colour_[0];
  for(i=0;i<f->petals_-1;i++){
    f->colour_[i]=f->colour_[i+1];
  }
  f->colour_[f->petals_-1] = tmp;
}

int main(void){
    int data[5]={6,3,4,1,2}; 

    struct Flower orchid;
    int i;

    makeFlower(data,5,&orchid);
    display(&orchid);
    for(i=0;i<3;i++){
      swim(&orchid);
      display(&orchid);
    }
}
```