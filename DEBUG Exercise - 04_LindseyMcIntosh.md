// This pseudocode segment is intended to compute and display

// the cost of home ownership for any number of users

// The program ends when a user enters 0 for the mortgage payment

start

&nbsp;  Declarations

&nbsp;     num mortgagePayment

&nbsp;     num utilities

&nbsp;     num taxes

&nbsp;     num upkeep

&nbsp;     num total

&nbsp;  startup()

&nbsp;  while mortgagePayment not equal to 0		**(Make more specific in code for later use. mortgagePayment >= 0)**

&nbsp;     MainLoop()

&nbsp;  endwhile

&nbsp;  finishUp()

stop



startUp()

&nbsp;  output "Enter your mortgage payment or 0 to quit"

&nbsp;  input mtgPayment	**(needs to stay consistent mortgagePayment)**

return



mainLoop()

&nbsp;  output "Enter utilities"

&nbsp;  input utilities

&nbsp;  output "Enter taxes"

&nbsp;  input taxes

&nbsp;  output "Enter amount for upkeep"

&nbsp;  input upkeep

&nbsp;  total = mortgagePayment + utilities + taxes + upkeep

&nbsp;  output "Total is ", total

return



finishUp()

&nbsp;  output "End of program"

return













// This pseudocode segment is intended to compute and display

// the cost of home ownership for any number of users

// The program ends when a user enters 0 for the mortgage payment

start

   Declarations

      num mortgagePayment

      num utilities

      num taxes

      num upkeep

      num total

   startup()

   while mortgagePayment >= 0		

      MainLoop()

   endwhile

   finishUp()

stop



startUp()

   output "Enter your mortgage payment or 0 to quit"

   input mortgagePayment	

return



mainLoop()

   output "Enter utilities"

   input utilities

   output "Enter taxes"

   input taxes

   output "Enter amount for upkeep"

   input upkeep

   total = mortgagePayment + utilities + taxes + upkeep

   output "Total is ", total

return



finishUp()

   output "End of program"

return



