# CSCI124-CH05-DATABASE
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik  
## CH05PE04 Instructions  
To make telephone numbers easier to remember, some companies use letters to show their telephone number. For example, using letters, the telephone number **438-5626** can be shown as **GET LOAN**. 

In some cases, to make a telephone number meaningful, companies might use more than seven letters. For example, **225-5466** can be displayed as **CALL HOME**, which uses eight letters. 

Write a program that prompts the user to enter a telephone number expressed in letters and outputs the corresponding telephone number in digits. 

If the user enters more than seven letters, then process only the first seven letters. 

Also output the - (hyphen) after the third digit. 

Allow the user to use both uppercase and lowercase letters as well as spaces between words. 

Moreover, your program should process as many telephone numbers as the user wants.

Use the dialpad below for reference:  
![phoneDialpad.jpg](assets/phoneDialpad.png)

The program should accept input and produce output similar to the example program execution below.
```
Enter Y/y to convert a telephone number from
letters to digits.
Enter any other letter to terminate the program.
Y
Enter a telephone number using letters: Hello world

The corresponding telephone number is:
435-5696
To process another telephone number, enter Y/y
Enter any other letter to terminate the program.
z
```
### CH05PE04 Test 1  
**Input:**  
y  
Hello world  
z    
**Output:**    
435-5696
### CH05PE04 Test 2  
**Input:**  
Y  
Now What   
z  
**Output:**  
669-9428
## CH05PE20 Instructions
When you borrow money to buy a house, a car, or for some other purpose, you repay the loan by making periodic payments over a certain period of time. 

Of course, the lending company will charge interest on the loan. Every periodic payment consists of the interest on the loan and the payment toward the principal amount. 

To be specific, suppose that you borrow **$1,000** at an interest rate of **7.2%** per year and the payments are monthly. Suppose that your monthly payment is **$25**. Now, the interest is **7.2%** per year and the payments are monthly, so the interest rate per month is *7.2/12* = **0.6%**. The first month’s interest on **$1,000** is *1000 X 0.006* = **6**. 

Because the payment is **$25** and the interest for the first month is **$6**, the payment toward the principal amount is *25 - 6* = **19**. This means after making the first payment, the loan amount is *1,000 - 19* = **981**. 

For the second payment, the interest is calculated on **$981**. So the interest for the second month is *981 X 0.006* = **5.886**, that is, approximately **$5.89**. This implies that the payment toward the principal is *25 - 5.89* = **19.11** and the remaining balance after the second payment is *981 - 19.11* = **961.89**. This process is repeated until the loan is paid. 

Write a program that accepts as input:
1. The loan amount
2. The interest rate per year
3. The monthly payment. 

(Enter the interest rate as a percentage. For example, if the interest rate is 7.2% per year, then enter 7.2.) 

The program then outputs the number of months it would take to repay the loan. 

(Note that if the monthly payment is less than the first month’s interest, then after each payment, the loan amount will increase.)

In this case, the program must warn the borrower that the **Monthly payment is too low. The loan cannot be repaid.**

> Since your program handles currency, make sure to use a data type that can store decimals with a decimal precision of 2.
### CH05PE20 Test 1  
**Input:**  
1000   
7.2  
25    
**Output:**  
It will take 46 months to repay the loan.  
### CH05PE20 Test 2  
**Input:**  
1000   
7.2  
10    
**Output:**  
It will take 154 months to repay the loan.  
### CH05PE20 Test 3  
**Input:**  
1000   
7.2  
5      
**Output:**  
Monthly payment is too low. The loan cannot be repaid.   
## CH05PE24 Instructions  
Write a program to test the code in *Example 5-23* (provided here in the *CH05PE24.cpp* file). The program should read in the each line of *CH05PE24.txt* file in the assets folder and calculate the total value for each line.  

You may want to use the following line of code  
```infile.open("assets/CH05PE24.txt"); ```  
to access the file  

In order to complete the program, you will need to declare the following variables: 
1. `counter`
2. `sum`
3. `num`
4. `infile`

An example of the program output is shown below:
```c++
Line 1: Sum = 420
Line 2: Sum = 511
Line 3: Sum = 0
Line 4: Sum = 694
Line 5: Sum = 398
```

### CH05PE24 Test  
**Input:**  
*none*   
**Output:**  
Line 1: Sum = 420  
Line 2: Sum = 511  
Line 3: Sum = 0  
Line 4: Sum = 694  
Line 5: Sum = 398  