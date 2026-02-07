// This pseudocode is intended to display

// employee net pay values. All employees have a standard

// $45 deduction from their checks.

// If an employee does not earn enough to cover the deduction

// an error message is displayed.

// This example is modularized.

start

&nbsp;  Declarations

&nbsp;     string name

&nbsp;     string EOFNAME = ZZZZ	**(Needs to be "ZZZZ" indicating a grouped expression)**

&nbsp;  while name not equal to EOFNAME	**(Run housekeeping)**

&nbsp;     housekeeping()

&nbsp;  endwhile

&nbsp;  while name not equal to EOFNAME	**(Run mainLoop, make not equal easier to read)**

&nbsp;     mainLoop()

&nbsp;  endwhile

&nbsp;  while name != to EOFNAME

&nbsp;     finish()

&nbsp;  endwhile

stop



housekeeping()

&nbsp;  output "Enter first name or ", EOFNAME, " to quit "

return



mainLoop()

&nbsp;  Declarations

&nbsp;     num hours

&nbsp;     num rate

&nbsp;     num DEDUCTION = 45

&nbsp;     num net

&nbsp;  output "Enter hours worked for ", name

&nbsp;  input hours

&nbsp;  output "Enter hourly rate for ", name

&nbsp;  input rate

&nbsp;  gross = hours \* rate		**(Calculate gross = hours \* rate is more accurate)**

&nbsp;  net = gross - DEDUCTION	**(Calculate net = gross - DEDUCTION is more accurate)**	

&nbsp;  if net > 0 then

&nbsp;     output "Net pay for ", name, " is ", net

&nbsp;  else

&nbsp;     output "Deductions not covered. Net is 0."	**(output "Error Deductions not covered. Net is 0.") allows for the error message window \& capitalize DEDUCTIONS)**

&nbsp;  endif

&nbsp;  output "Enter next name or ", EOFNAME, " to quit "

&nbsp;  input name

return



finish()

&nbsp;  output "End of job"

return











// This pseudocode is intended to display

// employee net pay values. All employees have a standard

// $45 deduction from their checks.

// If an employee does not earn enough to cover the deduction

// an error message is displayed.

// This example is modularized.

start

   Declarations

      string name

      string EOFNAME = "ZZZZ"	

   while name not equal to EOFNAME run	

      housekeeping()

   endwhile

   while name not equal to EOFNAME run

      mainLoop()

   endwhile

   while name != to EOFNAME

      finish()

   endwhile

stop



housekeeping()

   output "Enter first name or ", EOFNAME, " to quit "

return



mainLoop()

   Declarations

      num hours

      num rate

      num DEDUCTION = 45

      num net

   output "Enter hours worked for ", name

   input hours

   output "Enter hourly rate for ", name

   input rate

   calculate gross = hours \* rate		

   calculate net = gross - DEDUCTION	

   if net > 0 then

      output "Net pay for ", name, " is ", net

   else

      output "Error DEDUCTIONS not covered. Net is 0."	

   endif

   output "Enter next name or ", EOFNAME, " to quit "

   input name

return



finish()

   output "End of job"

return







