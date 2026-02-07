Question: You have been tasked with reviewing and updating this program. What steps would you take to identify any issues in the code?

Your Response:

Read through the code to determine if it makes sense and if it is viable to run. I can use a simulator to check the code as well. 



Question: What actions could the developer have taken to minimize the number of errors?

Your Response: 

Ask someone else to help read the code and see if they can follow and arrive at the same answer or to use an external checker to see if the code is viable. 



Debbugging Exercise:



// This pseudocode is intended to determine whether students have

// passed or failed a course; student needs to average 60 or

// more on two tests. 

start

&nbsp;  Declarations

&nbsp;     num firstTest

&nbsp;     num secondTest

&nbsp;     num average		**(num average = (firstTest + secondTest) / 2 makes this more accurate by showing what needs computed and how)**

&nbsp;     num PASSING = 60		**(num Passing >= 60 will help make this declaration more specific for future uses)(PASSING should not be capitalized)** 

&nbsp;  output "Enter first score or 0 to quit "	**(Input "Enter first score or 0 to quit " then the output will come on the next line.)** 

&nbsp;  while firstTest not equal to 0	

&nbsp;     output "Enter second score "		**(output "Enter secondTest " keeps the code inline with the declarations)**

&nbsp;     input secondTest

&nbsp;     average = firstTest + secondTest / 2	**(This explanation of the equation is not needed just output average since we corrected this in the declarations)**

&nbsp;     ouput "Average is ", average		**(average doesn't need capitalized it should read average not Average)** 

&nbsp;     if average >= PASSING then

&nbsp;        output "Pass"

&nbsp;     else

&nbsp;        output "Fail"

&nbsp;     endif

&nbsp;     output "Enter first score or 0 to quit "

&nbsp;  endwhile

stop





CORRECTED PSUEDOCODE: 

// This pseudocode is intended to determine whether students have

// passed or failed a course; student needs to average 60 or

// more on two tests.

start

   Declarations

      num firstTest

      num secondTest

      num average = (firstTest + secondTest) / 2

      num PASSING >= 60

   Output "Enter first score "

   Input "first score "

      if 0 quit 

&nbsp;     while firstTest not <= 0


      output "Enter secondTest "

      input secondTest

      ouput "average is ", average

      if average >= PASSING then

         output "Pass"

      else

         output "Fail"

      endif

      output "Enter first score or 0 to quit "

   endwhile

stop





You have been diligently testing and debugging your flows and pseudocode programs throughout the course. However, this is the first assignment focused on debugging. Here are some helpful hints to guide you.



The declarations are always a good start to review.  should be carefully reviewed to ensure that all variables used are correctly spelled throughout the code.



The conditional statement within the while loop, which checks if 'firstTest' is not equal to 0, dictates that the code block will be continuously executed until the variable 'firstTest' is no longer equal to 0. So lets check.



Just prior to the while loop, there is an output prompting the user to "Enter first score or 0 to quit." However, it appears that there is a missing input statement to store the user's response in the appropriate variable. 



A correction should be made by adding an input statement: 'firstTest = input("Enter first score or 0 to quit")'.



We are debugging but we are also testing, so lets check our while statement.  We just collected the firstTest from the user with the input statement, lets assume the user entered in 100.  Our while statement is firstTest not equal to 0, our user put in 100, so firstTest is not equal to 0, so we are ok to move to the next statement.

&nbsp;

We are currently in the process of debugging and testing our code. Let's review our while statement. We have obtained the value of firstTest from the user using the input statement, with the assumption that the user entered 100. Our while statement checks if firstTest is not equal to 0. Since the user input 100, the condition is met and we can proceed to the next statement.



Let's enhance the readability of the pseudocode by modifying the "not equal" to symbols "<>". The revised line of code will be "while firstTest <> 0".



The subsequent line of code involves formatting the output statement. It is important to keep in mind that pseudocode can have both input and output for clarity.



We will compute the average by using the formula: average = (firstTest + secondTest) / 2. It is essential to include parentheses around the addition of firstTest and secondTest to ensure accurate calculation before division by 2.



Output looks good, ouput "Average is ", average



Let's review the IF - ELSE - ENDIF logic. The average has been calculated accurately and we have established that a passing grade is 60. For example, if we input 100 the first time and 80 the second time, our average should be 90. Since the average is greater than or equal to 60, the output will be "Pass". If it is not, the output will be "Fail". Our IF statement has been successfully tested, so we can proceed to the next step.



if average >= PASSING then

&nbsp;  output "Pass"

else

&nbsp;  output "Fail"

endif



The next step is output "Enter first score or 0 to quit ".  since the developer is splitting the input and output in two different lines, we need to have an input statement, add input firstTest.



If the user entered 0 we will exit our while statement because our statement for the while is "while firstTest <> to 0".  Our last step is to stop so we are done.



You have successfully achieved the following milestones:



\- Formulating and implementing your testing plan

\- Methodically executing the test by reviewing each line of code

\- Thoroughly verifying the accuracy of calculations and solutions



Well done on effectively strategizing, planning, and debugging the program. Your efforts have been commendable.











