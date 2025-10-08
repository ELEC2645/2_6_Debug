# ELEC2645 Unit 1.2 Activity 6 - Debug Practice

This code should read the users first name and display a welcome message with their name capitalised. Then find the length of their name `n` calculate the sum of the numbers up to `n`. 

However there are some problems in the code which mean it does not behave as expected, or even compile! Fix the code so it can compile, and then update the code so it behaves as expected and passes the tests.

### 1 Run code
The program `main.c` needs compiling before it can run. In the terminal you can type `gcc main.c -o main.out` and then `./main.out` to run the new program.

You can add some extra compiler flags like `gcc -Wall -Wextra -Wpedantic -fsanitize=address main.c -o main.out` which make the compiler show warnings during compilation which *may* highlight code issues. This is good practice for anything beyond very simple programs.

### 2 The assignment

The code should do the following
- read the name using `scanf`
- loop through each letter and convert to uppercase using `toupper`
- print the greeting
- calculate the length of the string `n` 
- average all the calculate the average of all the numbers from 1 to `n`

Example inputs and outputs

| Input name | Output |
|-|-|
| Mew        | 2.00 |
| Charmander | 5.50 |
| Squirtle   | 4.50 |
| Bulbasaur  | 5.00 |

Sadly there are some compilation errors, as well as errors that may compile but still cause issues! 
Hint: Try using very short names and then very long names.  Happy bug hunting!


### 3 Test command
In the terminal run `make test` which will build `main.c` to create `main.out` (if not done already) and then it will run the test script `test.sh`. These instructions are defined in the `Makefile`. If your code is correct you should see `-d[o_0]b All tests passed :D`

### 4 Submit Solution
Once you have solved the task, you must submit the changes so the autograder runs. To do this you must commit changes and then publish them to the repository. 

To do this:
- Switch to `Source Control` tab on the left hand side
- Stage the files you have changed by clicking `+` by each file, this is normally just the `.c` code files you have changed. Or stage all files by `+` at the top of the list
- Type a _meaningful_ commit message in the text box then hit `Commit`
- Hit `Sync Changes` to send updates to to the remote repository on GitHub. If the green button does not change to `Sync Changes` you can still submit hitting the `...` just above the message box and selecting `Push`
- The autograder will run in the background, you can check the results on the repository page. 
- You can find the link to the repository page either from the original GitHub classroom invite link, or by switching back to the `Explorer` tab, right click in the blank space under all of the files and then selecting `share` then `Copy github.dev Link`  
