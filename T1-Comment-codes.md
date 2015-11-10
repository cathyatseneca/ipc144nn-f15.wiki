Q3:


* A: missing/wrong final calculate of cost -3
* B: unnecessary code that leads to logical error -3
* C: cannot redeclare parameters as local variables -1
* D: use of uninitialized variable/constants as if they had the correct values stored in them -3
* E: one category of fares not correctly handled -2 per category
* F: Function does not ask for anything to be printed, so printing anything is wrong.  -3 
* G: Function gets data through parameters.  Reading data from user is wrong -3
* H: Severe syntax error  -1
* I: cannot declare variable that is same name as function
* J: No loop is needed as you are multiplying by number of cash trips. -2
* K: need to add to variable to increase value stored.  Cannot just use =. -1
* L: need && (and) not || (or) -1 each time
* M: need || (or) not && (and) -1 each time
* N: Variable is being used wrong semantically.  This is not a logical error or a syntactic error.  program "works".  However, your code changes the meaning of your variable (what is this storage suppose to store) part way which is generally not a good practice.  
* O: Write a FUNCTION, not a program.  Writing an entire program when only a function is asked for does not meet specifications and is wrong. -1
* P: It's not all trips are tickets or all trips are cash.  It can be a mix. -3
* Q: an expression like: 6 < age < 16 is a MATH expression but NOT a C expression (will not produce your desired check.  it should be age > 6  && age < 16 instead. -2

Q4

* A Sum is not correctly calculated -3
* B logical error (deduction varies depending on severity)
* C code does not print out sum expression -5
* D = is assignment, == is equivalence. VERY important in C not to use = when comparing because it is syntactically correct (though semantically wrong)
* E variable must be initialized to be summed to -1
* F extra + printed at end of expression -1
* G i + 2 does not change i.  You need to use i+=2 to add 2 to i and store it back into i -1
* H the final sum in the expression should be printed outside of the loop or it will print more than once -1
* I odd/even calculations are incomplete BUT there is a working version of summing all. -3 each (deduction might be less for partial solution).