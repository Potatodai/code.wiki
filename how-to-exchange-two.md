//题目:给定两个整形变量值,将两个值的内容交换

//[1]:创建中间变量      适用于编程水平较低 者      难度系数一颗星
#include<stdio.h>
 int main()
 {
    int x=5,y=10,z=0;      //X,Y,的值为待交换数字,本文以X=5,Y=10为例 
z=x;
x=y;
y=z;
printf("x=%d   y=%d\n",x,y);
return 0;
 }
 //不添加中间变量    适用于编程水平中等者      难度系数三颗星
#include<stdio.h>


 #include<stdio.h>


 int main()
 {
int x=5,y=10;
x=x+y;
y=x-y;
x=x-y;
printf("x=%d   y=%d",x,y);
return 0;
 }
 //不添加中间变量    适用于编程水平较高者      难度系数五颗星
#include<stdio.h>
 #include<stdio.h>


 int main()
 {
int x=5,y=10;
x=x^y;
y=x^y;                   //注意:在这里,^为异或,而不是次方
x=x^y;
printf("x=%d   y=%d",x,y);
return 0;
 } # 