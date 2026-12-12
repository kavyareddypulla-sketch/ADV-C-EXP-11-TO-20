# ADV-C-EXP-11-TO-20
EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
Aim:
To write a C program print the lowercase English word corresponding to the number

Algorithm:

Start

Initialize an integer variable n.

Input Validation

Switch Statement cases.

Case 5: Print "seventy one"

Case 6: Print "seventy two"

Case 13: Print "seventy three"

...

Case 13: Print "seventy nine"

Default: Print "Greater than 13"

Exit the program.

## Program:
```
#include <stdio.h>

int main()
{
    int n;
    scanf("%d", &n);

    switch(n)
    {
        case 1: printf("one"); break;
        case 2: printf("two"); break;
        case 3: printf("three"); break;
        case 4: printf("four"); break;
        case 5: printf("five"); break;
        case 6: printf("six"); break;
        case 7: printf("seven"); break;
        case 8: printf("eight"); break;
        case 9: printf("nine"); break;
        default: printf("Invalid");
    }

    return 0;
}
```
## Output:
<img width="276" height="90" alt="image" src="https://github.com/user-attachments/assets/d08db0b3-ce75-4c13-9f16-817668067f91" />


## Result:

Thus, the program is verified successfully

# EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS IN A SINGLE LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .

## Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.

## Algorithm:

Start

Declare char array a[50] outer loop for each digit from 0 to 3

Initialize counter c to 0

For each character in the string print count c for current digit, followed by a space

Increment h to move to the next digit

End

## Program:
```
#include<stdio.h>
#include<string.h> 
int main()
{
    char a[50]; 
    scanf("%s",a); 
    int l=strlen(a); char h='0';
    for(int i=0;i<4;i++)
    {
        int c=0;
        for(int j=0;j<l;j++)
        {
            if(a[j]==h)
            {
                c+=1;
                
            }
            
        }
        printf("%d ",c); 
        h++;
    }
}
```

## Output:

<img width="720" height="173" alt="image" src="https://github.com/user-attachments/assets/b14dc907-6908-48a3-97f4-4076324e428a" />

## Result:

Thus, the program is verified successfully

# EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.

## Aim:

To write a C program to print all of its permutations in strict lexicographical order.

## Algorithm:

Start

Declare variables s (pointer to an array of strings) and n (number of strings)

Memory Allocation Dynamically allocate memory for s to store an array of strings

Input Read the number of strings n from the user Dynamically allocate memory for each string in s

Permutation Generation Loop

Memory Deallocation Free the memory allocated for each string in s Free the memory allocated for s

End

## Program:

```
#include<stdio.h> 
#include<string.h> 
#include<stdlib.h>
int next_per(int n, char **s)
{
    for(int i = n - 1 ; i > 0 ; i--) 
    if(strcmp(s[i],s[i-1]) > 0)
    {
        int j=i+1;
        for(;j<n;j++) if (strcmp(s[j],s[i-1])<=0)
        break; char *t=s[i-1];
        s[i-1]=s[j-1];
        s[j-1]=t;
        for(;i<n-1;i++,n--)
        {
            t=s[i];
            s[i]=s[n-1];
            s[n-1]=t;
            
        }
        return 1;
        
    }
    for(int i=0;i<n-1;i++,n--)
    {
        char *t=s[i];
        s[i]=s[n-1]; 
        s[n-1]=t;
        
    }
    return 0;
     }
}
```
## Output:

<img width="406" height="262" alt="image" src="https://github.com/user-attachments/assets/d11bf26d-3c29-4371-bca4-e51e908c14ee" />

## Result:

Thus, the program is verified successfully

# EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS SHOWN BELOW.

## Aim:

To write a C program to print a pattern of numbers from 1 to n as shown below.

## Algorithm:

Start

Declare integer variables n, i, j, min

Read the value of n from the user

Calculate the length of the side of the square matrix: len = n * 2 - 1

Matrix Generation Loop

Calculate min as the minimum distance to the borders

End

## Program:
```
#include<stdio.h>
int main()
{
    int n,i,j,min;
    scanf("%d",&n);
    int len=n*2-1; for (i=0;i<len;i++)
    {
        for (j=0;j<len;j++)
        {
            min=i<j?i:j;
            min=min<len-i-1?min:len-1-i; 
            min=min<len-j-1?min:len-1-j; 
            printf("%d ",n-min);
            
        }
        printf("\n");
        
    }
    return 0;

}
```

## Output:
<img width="558" height="458" alt="image" src="https://github.com/user-attachments/assets/e4d9550f-aff0-4946-b8c1-e4779c5bf818" />

## RESULT:

Thus, the program is verified successfully

# EXP NO:10 C PROGRAM TO FIND A SQUARE OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

## Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

## Algorithm:

Start.

Define a function square() with no parameters. This function will return an integer value.

Inside the function: o Declare an integer variable to store the number. o Ask the user to input a number. o Calculate the square of the number (multiply the number by itself). o Return the squared value.

In the main function: o Call the square() function and display the result.

End.

## Program:
```
#include <stdio.h>
void square();
int main(){
    
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}
```
## Output:
<img width="902" height="240" alt="image" src="https://github.com/user-attachments/assets/67b4fe8a-37fd-413e-aec8-77b77eefd6db" />

## Result:
Thus, the program is verified successfully
