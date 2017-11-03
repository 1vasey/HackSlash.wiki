#include <stdio.h>  
#include <string.h>  
  
int main(void) {  
　　　printf ("Please enter your password: \n")  
　　　char password[100];  
　　　scanf("%", password);  
　　　{  
　　　　　if (strcmp(password,"dontknow123")) {  
　　　　　　printf("The Matrix is Real. \n);  
　　　　　}  
　　　　　else {  
　　　　　printf("The password you have entered is invalid. \n),  
　　　　　}  
　　　　};  
return(0);  
  
____________________________________  
  
We had to switch "The Matrix is Real" and "The password you have entered is invalid." because the wrong message would pop up for each wrong and correct answer, so although the code used to be correct but wrong on the output, we've switched them around so the problem is corrected it so it would run fine, although it doesn't read well.