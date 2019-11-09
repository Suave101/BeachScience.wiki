First, you need to know what you need, you will need the following:
1. A text file
2. A python file (Just make a text file and change it from .txt to .py)
3. A python Text Editor

Next, you need to know what you named your text file.

Then, you need to plug in your code

`
print('Welcome to Project Datasave')

o = 1

while o == 1:

    yn = input('Leave a message, or read messages? (L/R)')

    if yn == 'R':

        with open('Text file name.txt') as f:

            rd = f.readlines()

        print(rd)

    elif yn == 'L':

        with open("text file name.txt", "w") as f:

            f.write("{}".format(input('Message: ')))

    else:

        print('Invalid Input')

        if input('Do you want to continue?(Y/N)') == 'N':

            o = 0

`

In this program I made the only thing you need to 
***
## change is the name of the text file where it says "text file name"
***
 Also after you copy and paste the code you will need to 
***
## delete the empty lines between the lines of code.
***

  When you run this program it will save the data in the text files. 