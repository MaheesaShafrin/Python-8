# Python-8
Write a python program to compute the result when two numbers and one operator is given by user.
a=int(input("Enter 1st number:"))
b=int(input("Enter 2nd number:"))
c=input("Enter the operation +,-,/,*:")
print("The result is :",end='')
if c=='+':
    print(a+b)
elif c=='-':
    print(a-b)
elif c=='/':
    print(a/b)
elif c=='*':
    print(a*b)
else:
    print("Error : Wrong program entered")
Output
Enter 1st number:90
Enter 2nd number:50
Enter the operation +,-,/,*:+
The result is :140
Enter 1st number:87
Enter 2nd number:77
Enter the operation +,-,/,*:-
The result is :10
Enter 1st number:50
Enter 2nd number:7
Enter the operation +,-,/,*:/
The result is :7.142857142857143
Enter 1st number:67
Enter 2nd number:43
Enter the operation +,-,/,*:*
The result is :2881
Enter 1st number:87
Enter 2nd number:67
Enter the operation +,-,/,*:%
The result is :Error : Wrong program entered

