// This pseudocode is intended to display employee net pay values.

// All employees have a standard $45 deduction from their checks.

// If an employee does not earn enough to cover the deduction

// an error message is displayed.

start

&nbsp;  Declarations

&nbsp;     string name

&nbsp;     num hours

&nbsp;     num rate

&nbsp;     string DEDUCTION = 45		**(Should not be String. It should be num because its a standardized deduction)**		

&nbsp;     string EOFNAME = "ZZZ"		

&nbsp;     num gross

&nbsp;     num net

&nbsp;  output "Enter first name or ", EOFNAME, " to quit"		

&nbsp;  if name not equal to EOFNAME		**(if name != EOFNAME is a better way to write it)**

&nbsp;     output "Enter hours worked for ", name

&nbsp;     input hours

&nbsp;     output "Enter hourly rate for ", name

&nbsp;     input rate

&nbsp;     gross = hours \* rate		**(Calculate gross = hours \* rate)**

&nbsp;     net = gross - DEDUCTION		**(Calculate net = gross - DEDUCTION)**

&nbsp;     while net > 0 then

&nbsp;        output "Net pay for ", name, " is ", net	

&nbsp;     else

&nbsp;         output "Deductions not covered. Net is 0."	

&nbsp;     endwhile

&nbsp;     output "Enter next name or ", EOFNAME, " to quit"

&nbsp;     input name

&nbsp;  endif

&nbsp;  output "End of job"

stop











// This pseudocode is intended to display employee net pay values.

// All employees have a standard $45 deduction from their checks.

// If an employee does not earn enough to cover the deduction

// an error message is displayed.

start

   Declarations

      string name

      num hours

      num rate

      num DEDUCTION = 45		

      string EOFNAME = "ZZZ"

      num gross

      num net

   output "Enter first name or ", EOFNAME, " to quit"

   if name != to EOFNAME		

      output "Enter hours worked for ", name

      input hours

      output "Enter hourly rate for ", name

      input rate

      calculate gross = hours \* rate		

      calculate net = gross - DEDUCTION		

      while net > 0 then

         output "Net pay for ", name, " is ", net

      else

          output "Deductions not covered. Net is 0."

      endwhile

      output "Enter next name or ", EOFNAME, " to quit"

      input name

   endif

   output "End of job"

stop



