# Computer Science I - Honors
## CSCE 155E - Fall 2026
### Introduction/Getting Started

- Course Overview
- Syllabus
- Getting Started

# C


# Java
# Computer Science I
## CSCE 155H Fall 2026
### C & Java Basics

An overview of basics of C and Java including variables, input and output.

## Programming, Compile, Run a Program

* A source file is a *plain text* file containing computer code in a particular language
* A source file is then compiled into an *executable program* (in binary)

  $$source \rightarrow assembly \rightarrow machine\,\, code$$

### Java

  * Java is not a purely compiled language
  * You compile Java code into Java Bytecode: a "machine like" language that is runnable on the Java Virtual Machine JVM
  * Bytecode is then interpreted by the JVM

## Program Anatomy

### Comments

* Comments are human-readable messages embedded in code
* Purpose: communicate to other humans what the purpose or intent of the code was
* Comments/documentation tell the *what* and the *why*, not necessarily the *how*
* DRY = Don't Repeat Yourself!
* For now: all of your programs should have an author header
* code should be *self-documenting*: it should be written clearly enough that an experienced user could understand the *how*
* Cruft: useless or verbose code
* Syntax in both languages:
  * Single line comments use `//`: only ignores everything to the end of the line
  * Multiline comments begin with `/*` and end with `*/`
  * Doc-style comments: begin with `/**` and have a vertical line of stars, get in the habit of using them!

### Preprocessor

* C has a preprocesor that processes your code before it compiles it...
* Preprocessor directives begin with a hash `#`
  * You can include external libraries using `#include` and providing the name of the library (generally they end with a `.h` - a *header* file)
  * Example: `#include <math.h>`; `sin(), cos(), sqrt()`
  * "Constants": `M_PI, M_E`
* `#define` is a macro: it essentially is a cut-and-replace operation by the preprocessor (something that runs before the compiler)
* Macros also allow you to represent a single value in a single place (constants)
* Macros make your code more readable and maintainable (don't use Magic Numbers)

### The Main

* Every program has to have a starting point
* Generally programs start in the `main` function or method
* Linear control flow: a program executes top to bottom, left to right

### Other Stuff

* Punctuation
  * Semicolons end executable statements (like sentences and periods)
  * Curly brackets define *code blocks* (akin to paragraphs)
  * Commas delimit lists of things
  * Quotation marks: `"..."` define strings (sequences of single characters)
  * Parentheses denote inputs to functions (just like math!)
  * Square brackets (later) are used in arrays: `[]`
  * Single quotes (both C and Java): are used for single *characters*: `'C'`
  * Whitespace makes code more readable: vertical whitespace separates lines, horizontal whitespaces indents *blocks* of code
  * whitespace helps to make your code more readable: in general statements at the same "level" should have the same indentation
    * Style above all should be *consistent*
    * Unless you have a Very Good Reason (VGR)

## Variables

* Both C and Java are *statically typed* langauges
  * Before you can use a variable you need to *declare* it
  * To declare: you define its *type* and its *name* (or identifier)
  * Where ever you declare a variable, is its *scope*: the area of the code that the variable can be "seen" and is therefore valid
* Basic Types:
  * `int` short for integer
    * 32-bit signed 2-s complement integer
    * you can represent 0, negative and positive integers in the range: -2,147,483,648 to 2,147,483,647
    $$-2^{31} \cdots 2^{31}-1$$
  * `double` is a 64-bit IEEE 754 floating point number
    * You can represent decimal numbers with about 17 digits of accuracy
  * `char` is a single character; in C: it is an ASCII text value, in Java: it is a full Unicode value

### Best Practices

* Follow a consistent naming convention
* Recommendation: `lowerCamelCasing` for all variables (both langauges)
* Others:
  * `lower_underscore_casing` (old school C, python)
  * `UPPER_UNDERSCORE_CASING` (generally for constants)
  * `UpperCamelCasing` (Java class names, C structures)
* Be *descriptive*:
  * Bad variable names: `foo`, `bar`, `baz`, `a, b, c, x, y, z` (UNLESS they represent math stuff), `variable1, variable2`
  * Good variable: `numberOfStudents`, `miles`, `kilometers`
  * Generally avoid abbreviations unless the context means that the variable name is well-understood
* Whitespace: use consistent whitespacing
  * use `astyle` to fix C programs
  * Eclipse: `shift + command + f` (mac)
  * Windows: `shift + alt + f`

## Operators

* Arithmetic operators: `+, -, *, /` (addition, subtraction, multiplication, division)
* PEMDAS = Parentheses, Exponent, Multiplication Division, Addition Subtraction
* Example:
  $$x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}$$
* Math preview: `pow(x, y)`: $x^y$, Java: `Math.pow(x,y)`
* Translation:

```c
root1 = (-b + sqrt(b * b - 4 * a * c)) / (2 * a);
root2 = (-b - sqrt(b * b - 4 * a * c)) / (2 * a);
```

* INvalid operation: $\sqrt{-1} = i$, $\frac{a}{0}$
* In C/Java: `NaN` (not a number), `inf`, `-inf`
* Special operator: `%` (modulus)
  * `10 % 3` results in 1
  * `10 % 2` results in 0
  * `9 % 2` results in 1

* Division issue (both langauges)

```c
int x = 10;
int y = 20;
int z = x / y;
```

* When you divide an `int` by an `int`, the result *must* be an `int`
  * The fractional part is thrown away (**truncation**)
  * The fix: use explicit *type casting*

```c

int x = 10;
int y = 20;
double z = x / (double) y;
```

### Default Values

```c
int a;
```

* C standard: there are NO default values, it could be anything; likely zero, a random number, `0xDEADBEEF`
* It is best practice to *initialize* your variables

```c
int a = 0;
```

* In Java: uninitialized values are *not allowed*
* In Java: class values may have a `null` default value in the context of a class (but NOT local variables)

## Input/Output (I/O)

### C

* Output in C is done with `printf` (f = formatted)
* You can provide "formatting" placeholders and it will print to the *standard output*
* For both language: you can use *placeholders*: they indicate the type of variable to be formatted
  * `%f` is for floating point numbers (fractionals), `double`s
  * `%d` is for `int` values
  * `%c` is for `char` values
* The default for floating point numbers is to print 6 decimals of accuracy
* Alternatively: you can use *modifiers* to print more/less
  * Format: `%X.Yf` where
  * `X` is the minimum number of columns (including the decimal)
  * `Y` is the number of digits of accuracy
  * Both are optional


```c

    double pi = 3.14159;

    printf("pi = %f\n", pi);
    printf("pi = %.2f\n", pi);
    printf("pi = %.4f\n", pi);
    printf("pi = %f\n", pi);

    printf("pi = %10.2f\n", pi); //print a minimum of 10 columns, 2 digits of precision

    int nuid = 12345;

    printf("nuid = %8d\n", nuid);
    printf("nuid = %08d\n", nuid);
```

# Java

* `System.out.print` which prints the given string
* `System.out.println` which outputs the string + endline character `\n`
* You also have access to `System.out.printf`

## Interactive Input

* The standard input is your keyboard: interactive input

### C

* You can use `scanf` to scan the standard input
* Mostly the same placeholders:
  * `int`: `%d`
  * `char`: `%c`
  * Exception: `double`: `%lf`
* Generally only read one value at a time
* For now: remember that you need to use an ampersand with `scanf`: `scanf("%lf", &miles);`

```c

    int x;
    double y;
    char c;

    printf("enter an integer: ");
    scanf("%d", &x);

    printf("enter a fractional value: ");
    scanf("%lf", &y);

    scanf("%c", &c);
    printf("enter a letter: ");
    scanf("%c", &c);

    printf("I read: %d, %f, and %c\n", x, y, c);
```

### Java

* You have a `Scanner` class
* You can direct it to read in from the standard input: `System.in`

```java

		int x;
		double y;
		String name;

		Scanner s = new Scanner(System.in);

		System.out.println("Enter a integer:");
		x = s.nextInt();

		System.out.println("x = " + x);

		System.out.println("Enter a fraction:");
		y = s.nextDouble();
		System.out.println("y = " + y);

		System.out.println("Enter your name:");
		name = s.next();
		System.out.println("Hello, " + name);

```

## Non-interactive input

* Interactive input (using `scanf`) makes the program pause and wait for the user to enter in their input
* Most programs especially command line programs are *not* interactive
* From the command line, you can provide input *non-interactively* by using *command line arguments* (CLAs)
* CLAs are provided when you start the program: `./a.out hello 10 3.5`
  * Each is separated by spaces
  * In C: the first argument is always the executable file name, but
  * In Java: the first argument is the *user*'s argument
  * C: you can access them using `argv`
    * The first one: `argv[0]`
    * The second: `argv[1]`
    * The third: `argv[2]`
    * `argc` is teh number or **c**ount of the arguments
    * You might need to convert the argument to a number:
      * `atoi`: converts to an `int`
      * `atof`: converts to a `double`
* Java:
  * Again, the first argument is NOT the executable file because that's the class name!
  * To access values: `args[0], args[1], args[2]`
  * To convert:
    * `Integer.parseInt()`
    * `Double.parseDouble()`
  * To define CLAs, go to the play button drop down and then to the "arguments" tab to set them (in Eclipse)


```text















```
# CSCE 155H - Computer Science I
## Conditionals
### Fall 2026

* Normally programs have a linear flow of control
* Like English: top to bottom, left to right
* But more complex programs require *decisions*
* Both C and Java support basic `if`, `if-else` and `if-else-if` conditional statements
* Each one relies on some logical conditional statement
* Or "boolean statements": statements or values that are either *true* or *false*

## Basic If/else-if/if-else-if statements

```c
if(<condition>) {
  //the code inside this block will execute if and only
  //if the <condition> evaluates to true
}

if(<condition>) {
  //block A
} else {
  //block B
}

if(<conditionA>) {
  //block A
} else if (<conditionB>){
  //block B
} else if (<conditionC>){
  //block C
} else {
  //block D
}
```

## Observations:

* In an `if` statement, if the statement is true, the block executes, if the statement is false, it *doesn't*
* In an `if-else` statement, **exactly** one of the blocks A or B will execute, NEVER both: mutual exclusivity
* In a multi-conditional `if-else-if` statement each condition is checked, the FIRST one that evaluates to true is the ONE and ONLY block of code that gets executed
* In all of them: the `else` block is always *optional*

```c

    int huskerScore = 10;
    int ohioScore = 10;

    if(huskerScore > ohioScore) {
        printf("Huskers win!\n");
    } else if(huskerScore < ohioScore) {
        printf("Somesort of cats win!\n");
    } else {
        printf("Going to OT\n");
    }
```

* CAREFUL: in NEITHER language can you use numerical comparison operators for strings, ONLY numbers; it only compares memory addresses!

## Numerical Comparison Operators

* You have the obvious: `>` (strictly greater than), `<` (strictly less than)
* You can use the less-than-equal: `<=` or greater-than-equal-to: `>=`
* Do not invert the order: `=>` nor `=<`
* In code, we already use the single equals sign for assigning values to variables
* To test equality: `==`, inequality: `!=`
* Generally you can use `!` to negate any statement
  * Ex: `!(a > b)`, it would be better as `a <= b`
  * In general: KISS = Keep It Simple, Simon

## Boolean Variables

* Often you have a need to create variables that hold the values "true" or "false"
* Ex: `isStudent, isDone, isFreshman`
* In C: there are no boolean variables!
  * Instead: you have to use a number
  * Generally you use an integer: `int isDone`
  * False is going to be associated with `0`
  * True is ANY non-zero value: `1, 42, 3.5, -10`
  * However: you can bring in the `stdbool.h` library
  * It defines a `bool` type variable and keywords `true`, `false`
* Java:
  * You DO have a built-in `boolean` variable type
  * It *cannot* take on integer values!
  * `true` and `false` are reserved words

```java
boolean isStudent = false;
if(isStudent) {
  System.out.println("You get a discount");
} else {
  System.out.println("Full price");
}

```

## Logical Operators

* You can combine multiple statements to form more complex statements using the logical "and" and "or"
* You can use the logical "and" operator:
  * `&&`
  * Ex: `a && b` where a, b are boolean statements
  * It evaluates to true if and only if *both* a and b are both true
  * It evaluates to false if `a` is false or `b` is false or *both* are false
* You can use the logical *or* operator which is true if at least ONE of its operands is true
  * `||`
  * Ex: `a || b` is true if `a` is true or if `b` is true or if *both* are true!
* Careful: again, you can use negation operator on any expression or variable
  * Ex: `!(a && b)` can be rewritten as `(!a || !b)`

### Order of Precedence

* Generally operators are evaluated left-to-right
* Order: `!, &&, ||`

```java
		boolean a = true;
		boolean b = false;
		boolean c = false;

		if (a || b && c) {
			System.out.println("True");
		} else {
			System.out.println("False");
		}

		if ( (a || b) && c) {
			System.out.println("True");
		} else {
			System.out.println("False");
		}
```

### Short Circuiting

* Consider the logical and: `a && b`
  * If `a` is false, does it matter what `b` is?
  * NO: the expression will evaluate to false
  * Consequently: `b` is not evaluated or looked at
  * Efficiency: you know the entire thing is false and so you skip some operations to save time!
  * Languages still support short-circuiting because everyone has come to expect it
  * It is useful in common programming *idioms*

```java
Integer x = null;
if(x != null && x == 20) {
  int y = x + 10;
}

```

* Consider: `a || b`
  * If `a` is true, does it matter what `b` is?
  * Nope, so short-circuit: `b` is not evaluated

## Pitfalls or Common Mistakes


```c
int a = 5;
if(0 <= a <= 10) {
  printf("foo\n");
}
```

* The above code (in C) compiles and runs but does not give you the *intended* results
* In Java: does not compile!
* Solution:

```c
if(0 <= a && a <= 10) {
    printf("bar\n");
}
```

* Consider the following code:

```c
//C:
int a = 5;

if(a = 10) { ... }
```

* Don't confuse the assignment operator `=` with the equality operator: `==`
* In Java: compiler error!

* Consider the following code:

```c
if(a == 10); {
  printf("a is 10!\n");
}
```

* The above will compile and run in *both* langauges! but not give correct results
* The semicolon means that the if-statement *binds* to an empty executable statement

## Very Nice Tool: linter

* You can avoid many programming errors by using `gcc` as a "linter"
* Linter: a static analysis tool (static means that it checks code before it compiles)
  * It can detect many code errors that can/should be addressed
  * To do this you can use the `-Wall` flag (**W**arnings: **all** of them, its not actually all of them :()
  * You can also use `-Wextra` to get even more warnings

## Exercise:

Write a program that reads a decibel level from the user
and gives the user a description of the sound level.

* 0 - 60 Quiet
* 61 - 70 Conversational
* 71 - 110 Loud
* 111 - 194 Dangerous
* < 0 or 195+

```c

/**
 * Author:
 * Date:
 *
 * TODO: documentation
 */
#include <stdlib.h>
#include <stdio.h>

int main(int argc, char **argv) {

  if (argc != 2) {
    fprintf(stderr, "Provide a decibel level");
    exit(1);
  }

  int decibel = atoi(argv[1]);

  if (decibel < 0) {
    fprintf(stderr, "Invalid");
  } else if (decibel <= 60) {
    printf("Quiet");
  } else if (decibel <= 70) {
    printf("Conversational");
  } else if (decibel <= 110) {
    printf("Loud");
  } else if (decibel <= 194) {
    printf("Dangerous");
  } else if (decibel < 0) {
    printf("Invalid");
  } else {
    printf("Undefined");
  }

  return 0;
}

```

```text











```

# CSCE 155H - Computer Science I
## Loops
### Fall 2026

* We need a way to repeatedly execute blocks of code
* There are four basic elements to a loop control structure:
  * An initialization statement: where the loop starts
  * A continuation condition (how long should the loop continue or when should it stop; or "termination condition")
  * An increment or "update" statement that makes *progress* toward the termination condition
  * Loop body: the code that executes for every *iteration* of the loop

## `for` Loops

* It uses the keyword `for`
* All three of the loop elements are on the same line: initialization, continuation, increment

```c
for(int i=0; i<10; i++) {
  printf("i = %d\n", i);
}
```

* Style:
  * opening bracket is on the same line
  * closing bracket is aligned with the `f` in `for`
  * loop body is indented
  * Spacing: no space between `for` and `(`
* Syntax:
  * both the initialization and continuation are ended with semicolons!
  * The increment statement does not have a semicolon
* Other items:
  * `i++` is the increment operator: it *adds* one to the variable `i`, kind of like: `i = i + 1` (short hand)
  * This is known as "syntactic sugar"
  * `i, j, k` are typically used as increment variables (short, `i`ndex, `i`ncremenet)
* Behavior:
  * The initialization is only executed once *before* the loop
  * The continuation check is evaluated at the *start* of each loop
    * If it is true, the loop executes at least one more time
    * If false, the loop ends and normal linear control flow continues
    * The increment is done at the *end* of the loop

### New Syntax

* `i++` adds one to the variable `i`
* You can also use `++i` but why?
* `i--` subtracts one from `i`
* `i += 2` is short hand for `i = i + 2`
* `i -= 10` subtracts two
* `i *= 5` multiplies by two
* `i /= 3` division, but integer!

## While Loops

* A while loop uses the keyword `while`
* Main difference: the three elements (initialization, continuation, increment) are on separate lines
  * Beware: infinite loops
  * Kill a program: control-C in CS50, or the stop button in Eclipse

```c

    int i = 0;
    while(i<10) {
        printf("i = %d\n", i);
        i++;
    }

```
* It is a little bit more flexible: you can place the increment anywhere in the loop
* You cannot scope a counter/increment variable to restrict it to the while loop because it must be declared *before* the while loop
* In general it is best practice to limit the scope of a variable *as much as possible*

## Which Loop?

* Observation: any `while` loop can be rewritten as a `for` loop and vice versa
* We like flexibility in languages: we like them to be expressive, in code this is "syntactic sugar"

```c

    //given a number n, determine how many digits it has
    //ex: n = 123, 3 digits
    //ex: n = 12345678, 8 digits

    int n = 1234;
    int originalN = n;

    if(n == 0) {
        printf("0 has 1 digit\n");
    } else {
        int numberOfDigits = 0;
        while(n != 0) {
            n /= 10;
            numberOfDigits++;
        }
        printf("%d has %d digits\n", originalN, numberOfDigits);
    }
```

* While loops are generally used when you don't know how many iterations you are going to execute
* For loops are when you do know (up front) how many iterations you're going to execute

## Common Pitfalls

* Consider the following:

```c
int i = 1;
while(i <= 10); {
  printf("%d\n", i);
	i++;
}
```

* The semicolon is misplaced; it makes the loop body empty and we get caught in an infinite loop
* Control-C kills the current running program
* Use proper `-Wall` flags to catch these things!

* Consider the following code:

```c
int i = 0;
while(i < 10) {
  printf("%d\n", i);
}
```
* No increment operation: infinite loop always prints 0

* Consider the following code:

```c
int i = 0;
while(i < 10)
  printf("%d\n", i);
  i++;
```

* There are missing brackets so the `while` statement only binds to the `printf` statement: infinite loop
* Solution: always (even if you don't need to) use brackets!

## Misc

### "Enhanced" For Loops (Java)

* These are actually "for each" loops (without the keyword `foreach`)
* It is used to iterate over collections of data (arrays, lists, etc.)

```java
int primes[] = {2, 3, 5, 7, 11, 13, 17, 19};

for(int i=0; i<primes.length; i++) {
  System.out.println(primes[i]);
}

//enhanced for loop:
for(int x : primes) {
  System.out.println(x);
}
```

### Nested Loops

* You can write a loop within a loop!

```c
int n = 10;
int counter = 0;

for(int i=0; i<n; i++) {
    for(int j=0; j<n; j++) {
        //printf("i, j = %d, %d\n", i, j);
        counter++;
    }
}
printf("counter = %d\n", counter);
```

* Be careful: generally nested loops are *inefficient*
* Sometimes they are necessary, but 3 or certainly more loops: *rehthink* what you are doing

## Exercises

1. Write a program to compute the arithmetic-geometric mean of two numbers
2. Write a program that given an integer $n$ calculates the number of primes $[2, n]$

```java
package unl.soc;

public class Demo {

	public static final double EPSILON = 0.0000001;

	/**
	 * Determines if the given value n is prime or not.
	 * Returns <code>true</code> if prime, <code>false</code> if composite
	 * or invalid.
	 *
	 * See more <a href="https://en.wikipedia.org/wiki/Prime_number">here</a>
	 *
	 * @param n
	 * @return
	 */
	public static boolean isPrime(int n) {

		if(n < 2) {
			return false;
		}

		for(int d=2; d<=Math.sqrt(n); d++) {
			if(n % d == 0) {
				return false;
			}
		}
		return true;

	}

	public static void main(String[] args) {

		if(args.length != 1) {
			System.err.println("Provide an integer >= 2");
			System.exit(1);
		}

		int n = Integer.parseInt(args[0]);
		if(n < 2) {
			System.err.println("Provide an integer >= 2");
			System.exit(2);
		}
		int numberOfPrimes = 1;

		for(int i=3; i<=n; i+=2) {

			if(isPrime(i)) {
				numberOfPrimes++;
			}
		}

		System.out.printf("Number of primes 2..%d is %d\n", n, numberOfPrimes);



	}

}

```

3. Compute a loan amortization table using a monthly payment formula:
  $$P = \frac{rate \times principle}{1-(1+rate)^{-n}}$$
where
 * rate is the rate per period (.05/12 for monthly payments)
 * $n$ is the number of periods (months) in the loan
 * Ex: A $10,000 5 year loan at 5% interest (60 payments):
 $$\frac{\frac{.05}{12} \times 10,000}{1-(1+\frac{.05}{12})^{-60}} = 188.71$$

 ```text
 Month Balance Interest New Balance
     1   $10000.00   $   41.67   $  147.04  $ 9852.96
     2   $ 9852.96   $   41.05   $  147.66  $ 9705.30
     3   $ 9705.30   $   40.44   $  148.27  $ 9557.03
     4   $ 9557.03   $   39.82   $  148.89  $ 9408.14
     5   $ 9408.14   $   39.20   $  149.51  $ 9258.63
     6   $ 9258.63   $   38.58   $  150.13  $ 9108.50
     ...
 ```

 ```c
 /**
 * Author: Chris Bourke
 *
 * Demo Code
 */
#include <stdlib.h>
#include <stdio.h>
#include <math.h>

int main(int argc, char **argv) {

    if(argc != 4) {
        printf("Usage: principle rate number of years\n");
        exit(1);
    }

    double principle = atof(argv[1]);
    double rate = atof(argv[2]);
    int years = atoi(argv[3]);

    //TODO: basic error checking
    if(principle <= 0) {
        printf("principle must be positive\n");
        exit(1);
    }

    double monthlyRate = rate / 12.0;
    int months = years * 12;
    double monthlyPayment = (monthlyRate * principle) / (1 - pow(1 + monthlyRate, -months));
    double balance = principle;

    //TODO: calculate the running total of interest payments...

    monthlyPayment = round(monthlyPayment * 100.0) / 100.0;

    printf("Monthly Payment: $%.2f\n", monthlyPayment);

    printf("Month Balance Interest New Balance\n");
    for(int month=1; month<months; month++) {
        double monthInterest = balance * monthlyRate;
        monthInterest = round(monthInterest * 100.0) / 100.0;
        double monthPrinciple = monthlyPayment - monthInterest;
        monthPrinciple = round(monthPrinciple * 100.0) / 100.0;
        double newBalance = balance - monthPrinciple;

        printf("%d $%.2f $%.2f $%.2f $%.2f\n", month, balance, monthInterest, monthPrinciple, newBalance);

        balance = newBalance;

    }


    return 0;
}
```

# Review Exercises

```c
/**
 * Author: Chris Bourke
 * Date: 2026-09-16
 *
 * TODO: write documentation
 */
#include <stdlib.h>
#include <stdio.h>
#include <math.h>

int main(int argc, char **argv) {

    if(argc != 3) {
        printf("ERROR: provide x and y\n");
        exit(1);
    }

    double x = atof(argv[1]);
    double y = atof(argv[2]);

    double manhattanDistance = fabs(x) + fabs(y);
    double euclideanDistance = sqrt( x * x + y * y );

    printf("Point: (%f, %f)\n", x, y);

    if(x == 0 && y == 0) {
        printf("Location: Origin\n");
    } else if(y == 0) {
        printf("Location: x-axis\n");
    } else if(x == 0) {
        printf("Location: y-axis\n");
    } else if(x > 0 && y > 0) {
        printf("Location: Quadrant I\n");
    } else if(x < 0 && y > 0) {
        printf("Location: Quadrant II\n");
    } else if(x < 0 && y < 0) {
        printf("Location: Quadrant III\n");
    } else if(x > 0 && y < 0) {
        printf("Location: Quadrant IV\n");
    }


    printf("Manhattan Distance: %f\n", manhattanDistance);
    printf("Euclidean Distance: %f\n", euclideanDistance);

    return 0;
}
```

```java
package unl.soc;

public class Battery {

	public static void main(String[] args) {

		if (args.length != 2) {
			System.err.println("Usage: hours increment");
			System.exit(1);
		}

		double hours = Double.parseDouble(args[0]);
		double increment = Double.parseDouble(args[1]);

		double currentTime = 0.0;

		System.out.println("Time           B1        B2        B3        B4");
		System.out.println("-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-");

		while (currentTime <= hours) {

			double linearCharge = 100 - 10 * currentTime;
			if(linearCharge < 0) {
				linearCharge = 0;
			}
			double piecewiseCharge = 0;
			if (0 <= currentTime && currentTime < 2) {
				piecewiseCharge = 100 - 20 * currentTime;
			} else if (currentTime < 5) {
				piecewiseCharge = 60 - 5 * (currentTime - 2);
			} else if (currentTime <= 14) {
				piecewiseCharge = 45 - 2 * (currentTime - 5);
			} else {
				piecewiseCharge = 0;
			}
			double b3 = 100 * Math.exp(-.2 * currentTime);
			if(b3 < 0) {
				b3 = 0;
			}
			double b4 = 100 / (1 + Math.exp(.8 * (currentTime - 5)));
			if(b4 < 0) {
				b4 = 0;
			}

			System.out.printf("%7.2f   %7.2f   %7.2f   %7.2f   %7.2f\n", currentTime, linearCharge, piecewiseCharge, b3, b4);

			currentTime += increment;
		}

	}

}
```

```text













```

# CSCE 155H - Computer Science I Honors
## Functions & Methods
### Fall 2026

* A *function* is a reusable unit of code that may take input(s) and may produce an output
* Often referred to as a "unit" when doing unit testing
* Math:
  * $y = f(x) = x^2$
  * $f(x,y) = x + 2y$
  * There is only ever at most ONE output to a function
  * You can also have multivariate functions: $f(x, y)$, $f(x, y, z)$, $f()$
* Functions facilitate code reuse: you don't have to copy-pasta chunks of code; instead you put them into a function and then *call* or *invoke* the function
* DRY Principle: Don't Repeat Yourself!
* Procedural Abstraction:
  * How does `sqrt()` work?
  * Who cares?  we just want to use it
* By *encapsulating* functionality into functions, then we don't have to think about the details
* Standard libraries and external libraries come with a LOT of testing, debugging and optimization that you *cannot* hope to replicate!
* IE: "don't reinvent the wheel", "don't roll your own"
* Problem solving: when asked to solve a problem, what is the first question you should ask?
  * Does a solution already exist?
  * OR: does an "off the shelf" solution exist that can be *adapted*

## Functions in C

* As with variables, functions must be declared before you can use them
* In C you "declare" a function using a *prototype*
* A prototype is a function's *signature*:
  * Its identifier: the *name* of the function
  * The type of variable that it `return`s (output)
  * Any *parameters* or *inputs* (or *arguments*) the function has: both the arity (number of parameters) and their *type* (`int`, `double`, etc.)
* Later on in the program, you provide a function *definition*:
  * Has no semicolon, instead...
  * It has a *repeated* signature
  * and a function *body* that is inside `{...}` and specifies the code that is run when the function is called
* once a function is defined you can use it anywhere in the program
  * We say you "invoke" or "call" the function
  * **Optionally** you can capture the return value
  * Convention: use `lowerCamelCasing` for function names, and in general we use *verbs* (functions do things)
  * Control flow is "handed over" to the function and it computes until it gets to a `return` statement...
  * At which point control is given *back* to the "calling function"
  * Any variables declared inside a function are *local* to that function and they have *local scope* to that function

## "Functions" in Java

* In Java: technically you have "methods" not "functions"
* In Java: everything is a class or belongs in a class (OOP)
* For now: we'll restrict our attention to `static` methods
* `static` in this context means that the method belongs to the class not to *instances* of the class
  * To invoke you generally use the `ClassName` + `.` + `functionName()`
  * Ex: `Math.sin()`
* Java does not have prototypes: you include the documentation, signature and function body all in one spot
* Generally function are placed *above* the `main` if there is a `main`
* `public` simply means that all piece of code can "see" your function and use it

## Other Issues/Items

* A method or function that doesn't return anything is a `void` function
  * Ex: `void foo(int a);`
  * You *should* still have a return statement, it will just be empty: `return;`
* You can create functions with no input: you just don't use the `void` keyword, you use empty parentheses:
  * `int foo(void);`, but you should not
  * `int foo();`
* Recall: that functions can only ever return ONE thing (otherwise they are not functions)

# Modularity

## C

* In general, similar functions are organized into *modules* or "libraries"
* Why?  Organization, you only need to bring in particular libraries when you need them
* Libraries or "headers" (in C) should be *small*
* Code reuse: you can publish your library code so that other people, programs, etc. can use them!
* Demonstration:
  * Separate prototypes (and documentation) into header files: files that end with `.h`
  * Separate definitions into source files: same name end with `.c`
  * You use `#include "library.h"` in any file that needs the prototypes (the `library.c` file and the `main.c`)
  * Compile the library: `gcc -c library.c`
    * It produces an *object* file: `library.o`
  * Compile everything together:
    `gcc library.o main.c -lm -Wall -Wextra`

### Pitfalls

* You *never* `#include` source files: you do *not* do: `#include "finance.c"`
* Generally you only use the `-c` flag with "library" files
* Not using the `-c` flag with libraries will fail because there is no `main`
* This can get very complicated with many files; solution is to use a `makefile` (more on that later)

### Java

* Collections of methods are separated into "utility" classes
* Classes are organized into packages: `unl.soc`

## Unit Testing

* A *unit* is a piece of code (usually a function/method) that can be (easily) tested
* A unit is an indivisible piece of code that is treated as a "black box": you want to test things in isolation
* A unit test is an input-output pair that is known to be correct
  * Example: for `isPrime`: input `9`, output: `false`
  * Example: `isPrime`: input: `41`, output: `true`
* We unit test by feeding the input into our unit (function) and comparing the result to the *known correct* output: actual vs the expected
  * If they match: the test case *passes*
  * If they do not match: the test case *fails*
* Grouping multiple unit tests together into one collection gives you a *test suite*
* If a future bug is reported: you have a new test case!
* Having automated test suites allows us to fix the code and test for *regressions*
* Tests should be repeatable
* The more tests you have the higher *certainty* you have that your code is correct
* No amount of tests will ever give you a 100% *proof* that your code is correct
* The more test cases you have the better *code coverage* you have
  * Good code coverage should be a goal (100%)
  * You want to test corner or "edge" or "extremal" cases
  * Randomized Test (chaos testing) or "fuzzing"
  * System testing: "load" testing
* Problems:
  * Lack of code coverage
  * *false positives*: when a test case is wrong but the code is correct; ex: `isPrime(5)` and we expect `false`
  * A *false negative* is when there is a bug in your program, but your tests do not indicate it
* TDD = Test Driven Development
  * Strict TDD: you write all of your tests before you even write a line of code
* Testing and design, and writing code are all part of a process (cyclical)


### Formal Unit Testing

* You use a library to do most of the boilerplate code for you
* In C: many libraries, but we'll use **cmocka**
  * Makes use of pointers and function pointers (more later)
  * Must be installed and must be *linked* using `-l cmocka`
  * We provide `makefile`s to do the heavy lifting
* Java: JUnit (6.0)
  * It has to be installed
  * It provides a bunch of useful functions for testing
  * It uses *annotations*: `@Test` to indicate that a function is a unit test

## How Functions Actually Work

* Programs have a *program stack* (or *call stack*)
* Stack: LIFO Data structure
  * LIFO = Last-In First-Out
  * Push: you add something to the "top" of the stack
  * Pop: you remove the top most thing from the stack
* Each time a function is called, a new *stack frame* is created/pushed on top of the call stack
  * Each stack frame keeps track of local variables and parameters
  * Each time you return from a function, the stack frame is popped off the top
  * Consequence: each stack frame's variables are separate (this gives us *scoping*) and cannot be accessed by other stack frames
* In most programming languages (C, Java), variables are    *passed by *value*
  * When a function is called, *copies* of the values of the variables at the point that the function is called are passed to the function, NOT the original variables themselves
  * Changes to the original variables are NOT effected in the calling function (original function)
* C however, has *pass by reference*

# Pointers

* Memory in a computer has both an *address* and *contents*
* An address is a numerical designation of where the data is stored
* The contents are the actual data being stored
* Pointers in C allow you to access and manipulate memory locations and contents

## Syntax

* Regular old variable: `int a = 42;`
* Pointer declaration: `int *p;`
* Best practice: initialize, `int *p = NULL;`
* Point to a variable: `p = &a;`


```c

    //regular old integer...
    int a = 42;

    //a star (or asterisk) indicates a *pointer* variable
    //in this case p can point to a memory location that holds an int
    // ie the start of a 4 byte memory location
    int *p;

    //what does p point to right now?
    //it is undefined
    // it could point to a valid memory location that belongs to us
    // it could point to an invalid (non-existant) memory location
    // it could point to a valid memory lcoation that does NOT belong to us

    //make our pointer point to NULL
    p = NULL;

    //later on: you can check for null
    if(p == NULL) {
        printf("p is null, you cannot do anything with it!\n");
    }

    //make p point to a:
    p = &a;

    //you can access or change the value stored at a (pointed to by p):
    //WRONG: it makes p point to memory location 101
    //p = 101;
    //CORRECT: dereferences p (makes a pointer variable into a regular old variable)
    *p = 101;

    printf("the value stored at a is %d\n", a);
    printf("the memory address of a is %p\n", p);
    printf("the value pointed to by p is %d\n", *p);

    //WRONG:
    //p = 101;
    //printf("the memory address of a is %p\n", p);
    //SEG FAULT:
    //printf("the value pointed to by p is %d\n", *p);

```

### Review of Pointers

* A pointer is a *memory address* or "reference"
* Regular old variable $\rightarrow$ pointer (reference): `&a` (referencing operator)
* Pointer variable $\rightarrow$ regular old variable: `*p` (dereferencing operator)

## Functions that Pass By Reference

* You can pass pointers to functions and the functions can manipulate the contents of their memory
* This is known as "pass by reference" (versus Pass by value)
* This enables you to "return" multiple values
* This also frees up the return value: error handling
* Functions can also return pointers (more on this later)

## Misc

* Don't mess with uninitialized pointers
* Don't make pointers point to things they shouldn't point to

```c
int a = 42;
double *p = &a;

//or:
double b = 42.5;
int *ptr = &b;

```

### Java

* In Java, there are no pointers! You are not allowed to access memory directly
* In Java, objects `Integer, Double, String`, etc. are *technically* references
* However, in Java, all of these types are *immutable*

```java
Integer a = 10;

//later on:
a = 42;

String name = "chris";
String original = name;
name = "Chris";

System.out.println(original); //prints "chris"
System.out.println(name);     //prints "Chris"

//TODO: demonstrate this with string methods...

```

```text











```

# CSCE 155H - Computer Science I - Honors
## Error Handling
### Fall 2026

* Errors can either be completely unexpected or anticipated but not normal
* Some errors, are, by nature *fatal*; the program, in general, *should* die in some cases
* Some errors you *can* recover from (you can anticipate them and not perform the dangerous operation and instead move on in some way)
* This is known as *error handling*: how you "handle" the errors when encountered

1. C: Defensive Programming: "looking before you leap"

  * You write code to detect potentially dangerous or bad operations before they occur
  * Instead of executing that code, in a function you STOP and:
    * You return an *error code*: an integer indicating the *type* of error that occurred
    * You do **NOT**:
      - print an error message
      - exit
    * Convention: 0 = no error; non-zero is some kind of error (1, 2, 3, etc.)

2. Java: use exceptions, it is okay to leap before you look because if something bad happens, you can `catch` the falling program and `throw` them back up to safety


## Defensive Programming in C

* In C, you design functions such that the actual return values are communicated using pass-by-reference variables
* This frees up the return value to be an error code: an integer that indicates the *type* of error encountered

### Standard Libraries: `errno.h` library

* errno = error number

### Solution to Magic Numbers: Enumerated Types

* One option to avoid magic numbers: use `#define` macros
* An alternate, "better" solution: use enumerated types
* An enumeration is a list
* In C you can define an enumerated type and give it a predeinfed list of valid, human-readable values
* Example: days of the week

```c
typedef enum {
  SUNDAY,
  MONDAY,
  TUESDAY,
  WEDNESDAY,
  THURSDAY,
  FRIDAY,
  SATURDAY,
} DayOfWeek;
```

* Later on in the program...

```c
DayOfWeek today = FRIDAY;
if(today == FRIDAY) {
  printf("get ready for the weekend!\n");
}

```

* Careful: this is NOT a true type in C
* Instead: internally C assigns `int` values to each item starting at zero
* Example: `SUNDAY = 0`, `MONDAY = 1`, ... `SATURDAY = 6`
* Consequences: you can, but should NOT do basic math on `enum`s

```c
DayOfWeek today = SATURDAY;
today += 1;
//today is now 8, invalid!
```

* Style:
  * `UPPER_UNDERSCORE_CASING` for elements
  * `UpperCamelCasing` for the name
  * Generally whitespace doesn't matter, but it is good to put one to a line
* Syntax:
  * Use `typedef enum`
  * Comma delimited list inside the curly brackets
  * THe name goes at the end + semicolon
  * Generally you place the declaration in a header file
  * Note: the coding oxford comma (optional)

## Error Handling in Java: `Exception`s

* Java uses exceptions instead of defensive programming
* An *exception* is an interruption of the normal linear flow of control
* Philosophy: go ahead and leap before you look: `try` a potentially dangerous operation, we'll `catch` you if you fall and then you can handle the error
* Advantages:
  * With error codes, there is no *semantic* meaning to the code, it is just a number; even if you don't use magic numbers, they are all still just integers
  * But with exceptions, you *do* have semantic meaning: a `NullPointerException` is not the same thing as a `ArithmeticException` which is not the same thing as `InputMismatchException`
  * Often defensive programming leads to large, nested and separate error handling code and "GOTO FAIL" style errors
  * Often defensive programming leads to large, nested and separate error handling code and "GOTO FAIL" style errors
  * In Java all exceptions are a "subclass" of `Throwable` objects
    * `Error`: mainly used by the JVM and is *always* fatal
    * `Exception`: this is what you do use in your code
      * `RuntimeException`: you *may* or *may not* surround with a `try-catch`
      * Checked exceptions: you are forced by Java to surround them with a `try-catch` block: the usual solution is to *rethrow* as a `RuntimeException`

```java

		int a = 0;

		//throw new ComplexRootException("Cannot handle complex roots");

		int b;
		if(a == 0) {
			throw new RuntimeException("a is zero, cannot divide by it");
		} else {
			b = 10 / a;
		}

		String input = "1234";
		int n = 0;
		Integer m = 0;

		try {
			n = Integer.parseInt(input);
			n = n + m;
			System.out.println("Hello");
			Scanner s = new Scanner(new File("foo.txt"));
		} catch(NumberFormatException nfe) {
			//handle a bad input, somehow...
			//alternative: don't handle it...
			throw new RuntimeException(nfe);
		} catch(NullPointerException npe) {
			n = n + 0;
		} catch(FileNotFoundException fnfe) {
			//TODO: create the file
			//generally checked exceptions should be rethrown as
			throw new RuntimeException(fnfe);
		} catch(Exception e) {
			throw new RuntimeException(e);
		}

		System.out.println("Done with the program");
```
```text












```

# CSCE 155H - Computer Science I - Honors
## Arrays & Collections
### Fall 2026

* Almost never deal with just one piece of data
* Instead you deal with *collections* of data
* Both C and Java support old-school *arrays* collections of *similar* things (things of the same type: `int`, `double`, etc.) all stored *contiguously*
* In general:
  * Arrays have a single *identifier* (variable name)
  * You can access individual *elements* in an array using an *index*
  * The first element is always at index `0`
  * YOu use square brackets to access each element
  * ex: first is at `arr[0]`, second: `arr[1]`, last (assuming there are `n` elements) is at `arr[n-1]`

## Arrays in C

### Static Arrays

* "static" means that they have a fixed size and are created and stored on the program's *stack*
* Static arrays are **extremely limited**
* Since static arrays are allocated on the stack, they exist inside stack frames, those stack frames are destroyed when the function returns
* Stack space is *extremely limited*: it could be 4MB, 8MB or even (embedded systems) limited to kilobytes
* You cannot fit even a "small" array on the stack
* In Java: static arrays are NOT EVEN POSSIBLE!

```c
    //static array declaration:
    int arr[10];
    //creates an array of integers of size 10
    arr[0] = 42;
    arr[1] = 120;
    arr[9] = 12;

    for(int i=0; i<10; i++) {
        printf("arr[%d] = %d\n", i, arr[i]);
    }
    //Observation: there are no default values in an array, most values will be garbage/DEADBEEF

    //what happens if we get too big...
    int brr[10000000];
    brr[0] = 42;
    brr[9999999] = 101;

    printf("First: %d, last: %d\n", brr[0], brr[999999]);

```

## Dynamic Arrays

* Dynamic arrays are allocated not on the stack but on the *heap*
  * Much larger
  * Less organized
  * Less efficient (in some ways)
* In C: you allocate memory on the heap by asking the OS = Operating System for a "chunk" of memory (however big you need)
* For example:
  * Want to store 10 million integers
  * We would ask for 40 million bytes (4 bytes each `int`)
* You use the function called `malloc` = *m*emory *alloc*ation
* Malloc:
  * Signature: `void * malloc(size_t n)`
  * Think of `size_t` as an integer (the number of bytes you wish to allocate)
  * The return type is a *generic void pointer*: a pointer that can point to anything
  * Its just generic: it points to a generic memory location
  * The returned memory can be used for whatever you want it to be
  * Generally when we receive the pointer, we'll *cast* it as the type that we intend to use it as
  * In any error event, `malloc` will return `NULL`

## Java

* No pointers in Java, no static arrays
* All arrays are allocated on the heap

```java

		//create a "dynamic" array:
		//holds 10 integers
		//all initialized to 0
		int arr[] = new int[10];

		//this same syntax can be used in both languages:
		int primes[] = {2, 3, 5, 7, 11, 13, 17};

		for(int i=0; i<arr.length; i++) {
			System.out.printf("arr[%d] = %d\n", i, arr[i]);
		}

		//enhanced for loop:
		//for each x in the collection primes
		for(int x : primes) {
			System.out.println(x);
		}
```

* Arrays suck, don't use them unless you *have* to
* Java has much better *dynamic* collections
* Java has classes to support `List`s, `Set`s and `Map`s
* A Java `List` is a collection of *ordered* elements that allow duplicates

```java

		//List is a collection of:
		// ordered elements
		// that allows duplicates
		List<Integer> numbers = new ArrayList<>();
		//add always adds the element to the end of the list
		numbers.add(10);
		numbers.add(20);
		numbers.add(30);

		//only integers for this list:
		//numbers.add(10.5);
		//numbers.add("Hello");
		//duplicates are okay:
		numbers.add(10);
		System.out.println(numbers);

		//you can add at an arbitrary index:
		numbers.add(0, 42);
		System.out.println(numbers);

		numbers.add(2, 101);		
		System.out.println(numbers);

		numbers.add(0, 123);
		System.out.println(numbers);

		//you can remove stuff:
		int removedElement = numbers.remove(0);
		System.out.println(numbers);

		//retrieval:
		//get the first element:
		int x = numbers.get(0);
		System.out.println(x);

		//iterate:
		for(int i=0; i<numbers.size(); i++) {
			int y = numbers.get(i);
			System.out.println(y);
		}

		//enhanced for loop:
		for(int z : numbers) {
			System.out.println(z);
		}
```

* A `Set` is an *unordered* collection of *unique* elements

```java

		Set<String> names = new HashSet<>();

		names.add("Chris");
		names.add("Seiya");
		names.add("Jane");
		names.add("Chris");

		System.out.println(names);

		//unordered: there is no first element to get...
		//String name = names.get(0);

		//enhanced for loop is your option
		for(String name : names) {
			System.out.println(name);
		}

//		names.remove("Jane");
//		System.out.println(names);
//		//remove everything:
//		names.clear();
//		System.out.println(names);
//		//size of the set:
//		int n = names.size();

		//transform names to a list:
		List<String> namesList = new ArrayList<>(names);
		System.out.println(names);
		System.out.println(namesList);
		namesList.add("Chris");
		System.out.println(namesList);

		List<Integer> values = new ArrayList<>();
		values.add(10);
		values.add(10);
		values.add(20);
		values.add(30);

		Set<Integer> uniqueValues = new HashSet<>(values);
		System.out.println(uniqueValues);
```

* `Map`s are even better
* Lists: you use 0-indexing: they are all integers and they run 0 up to n - 1
* Sets: no indexing at all, just a "bag" of stuff
* Maps: key-value pairing data structure
* You can map any type to any type

```java

		Map<Integer, String> nuidToName = new HashMap<>();

		nuidToName.put(35140602, "Bourke");
		nuidToName.put(123, "Jones");
		nuidToName.put(987, "Doe");

		System.out.println(nuidToName);

		nuidToName.put(987, "Foo");
		System.out.println(nuidToName);

		//retrieve:		
		String me = nuidToName.get(35140602);
		System.out.println(me);
		String joe = nuidToName.get(456);
		System.out.println(joe);

		nuidToName.put(1111111, "Bourke");

		System.out.println(nuidToName);

		//iterate over a map:
		Set<Integer> keys = nuidToName.keySet();
		for(Integer key : keys) {
			String value = nuidToName.get(key);
			System.out.println(key + " maps to " + value);
		}
```

## Pitfalls with Arrays

* You must make sure that you are only accessing elements within the bounds of an array
  * C: segmentation fault, or a "stack smashing event" or just garbage results: *undefined behavior*
  * Java: `IndexOutOfBoundsException` is thrown
* What happens if you don't clean up after yourself?
  * C: you request memory through: `malloc()`
  * Once you are done with it, you should give it back
  * To do so: use the `free()` function (pass it the pointer to the dynamically allocated array)
  * Not freeing memory will lead to a *memory leak*
  * Pitfalls to free:
    * Do NOT free static memory
    ```c
    //don't free stack memory:
    int primes[] = {2, 3, 5, 7, 11, 13, 17};
    free(primes);
    ```
    * Do not access memory once it has been freed
    * Do not free something twice
    ```c

    int n = 1000000;
    int *arr = (int *) malloc( n * sizeof(int) );

    arr[0] = 42;
    arr[n-1] = 101;

    free(arr);
    //trying to access after freeing: undefined behavior -> seg fault
    //printf("first: %d\n", arr[0]);

    //double free error: you cannot free something twice
    free(arr);
    ```
    * **You** are responsible for memory management
    * Java: no memory management!
    * JVM takes care of all memory management

### Arrays & Functions

#### C

* When you pass an array to a function, *you also need to pass the size of the array*
* This is called "bookkeeping"
* There is absolutely NO WAY for you to determine the size of a dynamic array in C
* You have to pass the size of the array to any function that you wish to process it
* Make sure you are doing basic error handling
* You can put a `const` in front of the the array pointer to prevent changes
* You can also write functions that *return* new arrays
  * `malloc` does this


```c
/**
 * Author: Chris Bourke
 *
 * Demo Code
 */
#include <stdlib.h>
#include <stdio.h>
#include <stdbool.h>
#include <unistd.h>
#include <math.h>

/**
 * Utility function to print the given array of size n to the
 * standard output.
 */
void printArr(const int *arr, int n);

/**
 * Returns the sum of all elements in the given array of size n
 */
int sum(const int *arr, int n);

/**
 * Sums the given values in the array of size n, places the sum
 * into the pass-by-reference variable, returns an error code for
 * all bad inputs.
 */
int summation(const int *arr, int n, int *result);

/**
 * Creates a new array of size n and returns a pointer to
 * the new array.
 */
int *getOnesArray(int n);

/**
 * Creates a new array that contains only the positive
 * values stored in arr (which is of size n).
 *.                    i
 * input:  [5, -2, 7, -4, 5, 7, -1, 0]
 * output: [5, 7, 5, 7]
 *.               j
 */
int *getPositives(const int *arr, int n, int *newArrSize);

int main(int argc, char **argv) {


    int n = 10;
    int *arr = (int *) malloc( n * sizeof(int) );

    for(int i=0; i<n; i++) {
        arr[i] = (i + 1) * 10;
    }

    printArr(arr, n);
    int total = sum(arr, n);
    printf("Sum = %d\n", total);

    int total2;
    summation(arr, n, &total2);
    printf("Sum = %d\n", total2);

    int m = 10;
    int *ones = getOnesArray(m);
    printArr(ones, m);

    int brr[] = {5, -2, 7, -4, 5, 7, -1, 0};
    int newSize;
    int *pos = getPositives(brr, 8, &newSize);
    printArr(pos, newSize);

    return 0;
}

void printArr(const int *arr, int n) {

    if(n <= 0) {
        printf("[]\n");
        return;
    } else if(arr == NULL) {
        printf("(null)\n");
        return;
    }

    printf("[");
    for(int i=0; i<n-1; i++) {
        printf("%d, ", arr[i]);
    }
    printf("%d]\n", arr[n-1]);
}

int sum(const int *arr, int n) {

    int total = 0;
    if(arr == NULL || n <= 0) {
        return total;
    }
    for(int i=0; i<n; i++) {
        total += arr[i];
    }
    return total;
}

int summation(const int *arr, int n, int *result) {

    if(arr == NULL || n <= 0 || result == NULL) {
        return 1;
    }
    int total = 0;
    for(int i=0; i<n; i++) {
        total += arr[i];
    }
    //only screw with the pointer once:
    *result = total;
    return 0;
}

int *getOnesArray(int n) {

    if(n < 0) {
        return NULL;
    }

    int *arr = (int *) malloc(sizeof(int) * n);

    for(int i=0; i<n; i++) {
        arr[i] = 1;
    }

    return arr;
}

int *getPositives(const int *arr, int n, int *newArrSize) {
    //TODO: error handling

    //count up the number of positives:
    int numElements = 0;
    for(int i=0; i<n; i++) {
        if(arr[i] > 0) {
            numElements++;
        }
    }

    *newArrSize = numElements;

    int *result = (int *) malloc(sizeof(int) * numElements);
    int j = 0;
    for(int i=0; i<n; i++) {
        if(arr[i] > 0) {
            result[j] = arr[i];
            j++;
        }
    }

    return result;
}

```

### Multidimensional Arrays

* A regular old array is a 1-D array (one dimensional)
* You can also have multidimensional arrays: 2D arrays, 3D arrays, 4D arrays, etc.
* Our focus: 2-D arrays
  * Rows/Columns: Tables, spreadsheets
  * Math: matrices
* IF a 1-D array is `int *`
* A 2-D array is represented with `int **`

```c

  int numRows = 3;
  int numCols = 4;

  //create a 3 x 4 table/matrix
  int **table = (int **) malloc(sizeof(int *) * numRows);
  //setup each row:
  for(int i=0; i<numRows; i++) {
    //setup row i:
    table[i] = (int *) malloc(sizeof(int) * numCols);
  }

  table[0][0] = 42;
  table[2][3] = 101;

  //now we need to free everything...
  //first: free each row...
  for(int i=0; i<numRows; i++) {
    free(table[i]);
  }
  free(table);
```

```text












```

# CSCE 155H - Computer Science I
## Debugging & Tooling
### Fall 2026


# Debugging

* Do not do poor man's debugging: `printf`'s everywhere
  * It is brittle: you constantly have to write and erase a bunch of lines
  * The `printf` approach doesn't even work
* Use a proper debugger: `gdb`
  * GNU's DeBugger
  * Command-line TUI = Text-based User Interface debugger
* A debugger is a program that simulates/runs another program and allows you to:
  * pause execution
  * view variable values
  * evaluate expressions
  * "step" through the program line by line or function by function
* Usage:
  * Compile with the `-g` flag!
  * To run GDB use: `gdb a.out`
* Cheat sheet: https://darkdust.net/files/GDB%20Cheat%20Sheet.pdf
* Viewing the source:
  `layout src`
* Breakpoints:
  * Set it by line: `break 14` (set a breakpoint at line 14)
  * You can break at a function: `break sum`
  * When working with multiple files: `break file.c:14`
  * Remove a breakpoint: `clear 14`
* As you go through a program:
  * `next` or `n` to go to the next line
  * `next` does NOT go *into* a function
  * Instead: `step`
  * To continue the program use `continue`
* YOu can print stuff:
  * Print a variable value: `print n`
  * You can print an entire array: `print *primes@7` or `print *primes@n`
  * You can print expressions: `print 10 * primes[0] - n`
* You can watch variables for changes
  * `watch n` (it will print changes to the variable `n`)
* You can use your debugger to find where stuff goes wrong...
  * `backtrace full` gives a full stack trace and variable values
  * For infinite loops: hit control-C and it will pause execution
  * Conditional breakpoints: `break 14 if i == 42`, `break 14 if i == 42 && j < 0`
* Misc:
  * You can set command line arguments using `set args 10 hello 30`
  * Manually set variable values: `set var n = 8`
  * call functions: `print atoi(argv[1])` or `print sum({1, 2, 3}, 3)`
  * You *must* recompile if changes are made; gdb does support some "hotfixes" but there is little reason to use them
* Eclipse: the small little bug icon

## More Tools

* Source Control & Software Versioning
  * git != github
  * Distributed VCS = Version Control System
  * It allows you to store copies of the code and its history on any computer (including servers/clouds/etc)
  * Convenience: you always have a backup!
  * Perfect for team development
  * Don't transfer via dropbox/google doc/one drive etc.  You are engineers not office drones!
* Build Systems
  * `make` (or cmake), Java: `ant`
  * DevOps = Development Operations
  * entire teams can write scripts to do CI = Continuous Integration
* Dependency Management Tools
  * `apt-get` (package manager)
  * Java: `maven`
  * Python: `pip`
* Unit Testing
  * ad-hoc
  * informal unit testing (you write the boiler plate code)
  * Formal unit testing frameworks: `cmocka`, JUnit (5)
  * TDD = Test Driven Development
* Static Analysis Tools
  * "static" here means *before* compilation: it looks at your code for potential errors
  * Examples:
    * `gcc -Wall -Wextra` (these make gcc a linter): it can detect "code smells"
    * Another: `clang --analyze foo.c`
* Dynamic Analysis Tools
  * Dynamic in this case means "as its running"
  * Example: `valgrind`
  * To use valgrind, compile with the `-g` flag
  * Run valgrind on your program: `valgrind ./a.out`
  * Common issues:
    * Memory leaks
    * invalid read/writes
    * Seg fault isolation (what line did it happen on?)
* Perf testing
    * Performance Testing
    * Profiler
    * `gprof` (later)


```text












```
# CSCE 155H - Computer Science I
## Strings
### Fall 2026

* A *string* is a sequence of characters
  * In C, *strings* are ordered sequences of ASCII characters
  * In Java, strings are Unicode characters; 🎃 (U+1F383), 👻 (U+1F47B)
  * In C, strings are *null-terminated* arrays of `char` elements
  * IN Java, strings are unicode `byte` arrays (inside of full classes: `String`)

## Strings in C

* In C, a *string* is a null-terminated array of `char` elements
* In C, you have characters, but the *end of the string* is terminated with a null-terminator: `\0`
  * It is NOT zero `0`
  * It is NOT the character `'0'`
  * It is NOT the endline: `\n`
  * It is NOT `NULL`

## String Assignments

* after the initial declaration, you can manipulate individual characters in a string, BUT
* You cannot reassign the entire contents of a string using the assignment operator: `=`
  * It is either a compiler error or
  * You are simply changing pointers
* Instead use `strcpy`:
  * The string library is in `string.h`
  * `char *strcpy(char *dest, const char *src);`
  * The first is the `destination`
  * The second is the `source`
  * Copies from the source to the destination
  * It assumes the source is a valid, null-terminated string
  * It also assumes the destination is big enough to hold the entire string + terminating character
  * `src` is read only because of `const`
  * It will copy the entire string and add the null terminator for you
* Another useful function: `strlen`: it returns an integer indicating the number of characters, *not including the null-terminator*

```c

    //static strings:
    char str[] = "hello World!";
    //strings in C are mutable:
    str[0] = 'H';
    //compiler error:
    //str = "Goodbye";

    printf("str = %s\n", str);

    //a string ends at the null terminating character: Hello
    str[5] = '\0';

    printf("str = %s\n", str);

    //don't do bad things:
    str[5] = ' ';
    //illegal: undefined behavior, you may get away with it
    // but it is really bad
    str[12] = '!';

    printf("str = %s\n", str);

    //dynamic strings:
    //"Christopher Bourke" + 1 for the null terminator
    char *name = (char *) malloc( sizeof(char) * (18 + 1) );
    //printf("name = \"%s\"\n", name);
    //no warnings; bu wrong: you are repointing the pointer
    // name = "Christopher Bourke";
    // printf("name = \"%s\"\n", name);

    //to "assign" a value to a string, you need to use a function
    // strcpy: str = string, cpy = copy
    strcpy(name, "Christopher Bourke");
    printf("name = \"%s\"\n", name);

    //name is too small to hold the full name:
    // strcpy(name, "Christopher Michael Bourke");
    // printf("name = \"%s\"\n", name);

    int length = strlen(name);
    printf("%s has %d characters\n", name, length);

    for(int i=0; i<length; i++) {
        //convert to upper case...
        name[i] = toupper(name[i]);
    }
    printf("%s has %d characters\n", name, length);

    free(name);

    //create a temporary "buffer" string that is "big"
    char buffer[1000];
    strcpy(buffer, "Goodbye World");
    printf("buffer = %s\n", buffer);
    //900 something unused characters
    strcpy(buffer, "I've got a bad feeling about this, Han said, and the walls of the trash compactor began to close. I am a Jedi, like my father before me, Luke declared, tossing his lightsaber aside. You don't know the power of the dark side, Vader warned, clenching his mechanical fist. Judge me by my size, do you? And well you should not, for my ally is the Force. Hokey religions and ancient weapons are no match for a good blaster at your side, kid.");
    printf("buffer = %s\n", buffer);

    strcpy(buffer, "Hello");
    strcat(buffer, " ");
    strcat(buffer, "World");
    strcat(buffer, "!!!");
    printf("buffer = %s\n", buffer);
    //bad:
    for(int i=0; i<10000; i++) {
        strcat(buffer, "!!!!!!!!!!");
    }
```

### Another operation: String Concatenation

* You can combine or "concatenate" two strings together: you append one string to the end of the other
* `char *strcat(char *dest, const char *src);`
  * It appends the contents of `src` to the end of the `dest` string
  * It assumes that `dest` is large enough, it assumes that `src` is properly null terminated
  * If so, it takes care of the null terminator for you

## Strings in Java

* Strings in Java are "built-in": you have a class `String`
* You also have a "string library" (a collection of methods that can manipulate strings)
* Strings in Java are *immutable*
* Java strings are *NOT* null-terminated; do not try to muck with the null terminator in Java
* When you call a string method to process or "change" a string, it actually *returns a new string*!
* You can determine the length of a string using `.length()`
* You can "copy" a string using the (re)assignment operator
* You can concatenate using the concatenation operator: `+`


```java

		String s;
		s = "Hello";
		s = "Hello World";
		s = s + "!!!";
		System.out.println(s);
		System.out.printf("s = %s\n", s);

		//strings are IMMUTABLE in Java
		s = "hello";
		//cannot: s[0] = 'H';
		String t = s;
		s = "Hello";
		System.out.println("s = " + s);
		System.out.println("t = " + t);

		s = "Hello";
		int n = s.length();
		System.out.println(n);

		s = s.toUpperCase();
		System.out.println(s);

		char c = s.charAt(0);
		System.out.println(c);

		//there IS a "mutable" version of strings in Java:
		StringBuilder sb = new StringBuilder();
		sb.append("hello");
		sb.append(" ");
		sb.append("World");
		System.out.println(sb);
		sb.setCharAt(0, 'H');
		System.out.println(sb);
		//dump to a regular old string:
		String message = sb.toString();
		System.out.println(message);
```

## String Processing - C

* Strings are important because they are often used to hold *data*
* That data needs to be processed
* Basic processing:
  * C: use a loop...

### `ctype.h` library

* String contain data
* Character by character
* The `ctype.h` library provides many other useful functions for single characters:
  * `isalpha(char c)` - true if `c` is an alpha-numeric character `A-Z, a-Z, 0-9`
  * `isspace(char c)` - true if `c` is a space character (` , \t, \n, \r`)
  * `isupper(c), islower(c)` - true if `c` is an uppercase or lowercase character
  * `toupper(c), tolower(c)` - convert to the lower/upper equivalent
  * `isdigit(c)` - true for 0 - 9

```c

int toUpperCase(char *s) {

    if(s == NULL) {
        return 1;
    }

    int i = 0;
    while(s[i] != '\0') {
        s[i] = toupper(s[i]);
        i++;
    }
    return 0;
}

char * toUpperCaseCopy(const char *s) {

    //0. error checking:
    if(s == NULL) {
        return NULL;
    }

    //1. copy the string...
    char *copy = (char *) malloc( sizeof(char) * (strlen(s)+1) );
    strcpy(copy, s);

    // int i = 0;
    // while(s[i] != '\0') {
    //     copy[i] = toupper(s[i]);
    //     i++;
    // }
    // //must terminate this manually:
    // copy[i] = '\0';
    //instead: reuse our functionality
    toUpperCase(copy);

    return copy;

}

int removeWhitespace(char *s) {

    if(s == NULL) {
        return 1;
    }

    int j = 0;
    //TODO: change this to a while loop to avoid potential multiple calls to strlen
    for(int i=0; i<strlen(s)+1; i++) {
        //copy only if it is NOT a whitespace character...
        if(!isspace(s[i])) {
            s[j] = s[i];
            j++;
        }
    }
    //s[j] = '\0';
    return 0;
}
```

```java

		String s = "Hello World!!!";

		String t = s.toUpperCase();

		System.out.println(t);

		//if you DO need to process a string character by character...
		for(int i=0; i<s.length(); i++) {
			char c = s.charAt(i);
			System.out.println(c);
		}

		for(char c : s.toCharArray()) {
			System.out.println(c);
		}

		String message = "Hel\tlo ho\nw ar\re youA hello U EFJDKSL:FKJDS:?";
		t = message.replaceAll("Hello", "");		
		System.out.println(t);

		System.out.println("=========");
		t = message.replaceAll(".*", "");		
		System.out.println(t);

```

### Formatting

* `printf` will format a result to the standard output
* `sprintf` will format to a string

```c

    int x = 42;
    double y = 3.5;
    char name[] = "John";

    char result[100];

    sprintf(result, "x = %d, y = %f, name = %s\n", x, y, name);

    printf("result is now %s\n", result);
```

### Byte Limited Versions

* `strcpy` and `strcat` both copy/concatenate the entire string (beginning to end)
* `strncpy` and `strncat` are *byte-limited* versions of copy/concatenate
  * Each takes a third argument: `n` and copies/concats *at most* `n` characters/bytes
  * If it sees the null-terminating character before `n` bytes, it stops and copies `\0` for you!
  * However, if it does *not* see the null-terminator in the first `n` bytes, it **does not insert it for you!**

```c

    char fullName[] = "Christopher Michael Bourke";

    char firstName[6];

    strncpy(firstName, fullName, 5);
    //we need to take care of the null terminator manually:
    firstName[5] = '\0';

    printf("firstName = %s\n", firstName);
```

### Substrings

* A substring of a string is a part of it (may begin inside the string)
* For example: `"Husker"` is a substring of `"Go Husker Football!!"`
* Goal: write a function that returns a substring of a given string

```c

/**
 * Returns a new substring of s starting at beginIndex
 * all the way to the end of s
 */
//char *substring(const char *s, int beginIndex);

/**
 * Returns a new substring of s starting at beginIndex
 * and ending at endIndex - 1
 */
char *substring(const char *s, int beginIndex, int endIndex);

/**
 * Returns a new substring of s starting at beginIndex
 * and of the given length
 */
//char *substring(const char *s, int beginIndex, int length);


int main(int argc, char **argv) {

    char str[] = "Go Husker Football!!";

    char *substr = substring(str, 3, 9);

    printf("substr = %s\n", substr);

    free(substr);

    return 0;
}

char *substring(const char *s, int beginIndex, int endIndex) {

    if(s == NULL || beginIndex < 0 || endIndex < beginIndex) {
        return NULL;
    }

    //1. create memory to hold the new string...
    int n = endIndex - beginIndex;
    char *result = (char *) malloc( sizeof(char) * (n + 1) );

    //s is char *
    //s[i] is char
    //char => char *
    //&s[i]
    //use strncpy to copy over n bytes into result...
    strncpy(result, &s[beginIndex], n);
    result[n] = '\0';

    // //2 copy over the characters
    // for(int i=beginIndex; i<endIndex; i++) {
    //     result[i-beginIndex] = s[i];
    // }
    // //2.5 add the null terminator
    // result[n] = '\0';



    return result;
}
```

```java

		//sprintf:
		int x = 42;
		double y = 3.5;
		String name = "Chris";
		String result = String.format("x = %d, y = %f, name = %s", x, y, name);

		String message = "Go Husker Football!!!";
		String a = message.substring(3);
		System.out.println(a);
		String b = message.substring(3, 9);
		System.out.println(b);

```

## Data Processing

* Data is fundamental to CS
* Often data is given in textual manner: not  necessary for humans, but in a readable format
* MOre often data is stored in a *structured format*
  * XML = eXtensible Markup Language
  * JSON = JavaScript Object Notation
  * TSV, CSV = Tab Separated Values, Comma Separated Value
  * These are "flat file" representations
  * Ex: `"Chris,Bourke,2-2400,Avery 104B,Professor of Practice"`
* Goal: process a data string to pull out each individual piece of data called "tokens"
* Basic *tokenization*: split up a string of data into separate *tokens* so we can process each
  * Each piece of data is a token
  * Each is separated by a *delimiter* (comma)
* C provides a function, `strtok`
* `char *strtok(char *str, const char *delim);`
  * `str` is the string to tokenize (data string)
  * `delim` is a (optionally a list) of delimiters to use, typically we'll use `","`
  * `str` is not `const`: it can change and in fact it will be changed
  * Returns a pointer to the next token (ie you need to call this function several times to get each of the tokens)
  * On the first call you pass in the string you want to tokenize, however...
  * on each subsequent call, you pass `NULL` to continue with the same string
  * When there are no more tokens, it returns `NULL` to indicate that it is done processing the data

```text














```

# CSCE 155H - Computer Science I
## File I/O
### Fall 2026

* A *file* is a unit of stored memory
* *Typically* think of files as being stored on *disk*
* Directories are files, programs are files, sockets are files, or buffers
* usually files are stored on disk for long term *persistence* of data
* You can read (input) or write (output) a file
* Files may be plaintext or binary files
* They maybe intended for human consumption or not
* EDI = Electronic Data Interchange (XML, JSON, base-64, etc.)
* The basic steps:
  1. Open the file
  2. Process the file
  3. Close the file

## File I/O in C

* In C files are represented by a pointer: `FILE *`
* It points to somewhere inside the file (initially it points to the first character)
* To open a file you use `fopen()`
  * First parameter: a string representing the *path* and name of the file
  * Second parameter: a mode to open it up in: `"r"` (reading input) or `"w"` (writing, output)
  * It returns (if successful) a pointer to the file starting at the first byte/character
  * As you read the file either character-by-character or line-by-line, it updates the pointer
* Step 3: closing the file: `fclose()`
  * Once closed, that's it, the file is saved/flushed, etc. You are done with it.

### File Output

* Just use `fprintf` the same behavior, placeholders, etc. as `printf`

```c

    FILE *output_file = fopen("./foo.txt", "w");

    //TODO: process the file
    fprintf(output_file, "Hello Nebraska!\n");
    int x = 42;
    double y = 3.5;
    char s[] = "Goodbye World!";
    fprintf(output_file, "x = %d, y = %f, s = %s\n", x, y, s);



    //3. close the file
    fclose(output_file);
```

## More Observations

* OPening a file for writing that doesn't exist: it creates the file for you!
* However, if you do not have permission to the file, it will fail....
* To indicate failure, `fopen` will return `NULL`
* You can specify files either:
  * Locally: `"./foo.txt"` current working directory
  * Relative: `"../../foo/bar.txt"`
  * Absolute: `"/etc/passwd"`

## File Input

* You want to read *from* a file
* Keep it simple: two methods: char-by-char, line-by-line
* To read character by character use `fgetc()`
* To read line by line use `fgets()`

### Using `fgetc()`

* You can use `fgetc()` and it returns a single character (the next character) from the file
* It automatically advances the pointer to the next character
* Once it reaches the end of a file, it returns a special `EOF` character value

```c

    FILE *input = fopen("foo.txt", "r");

    char c = fgetc(input);
    int numChars = 0;
    while(c != EOF) {
        printf("c = %c\n", c);
        numChars++;
        c = fgetc(input);
    }

    printf("numChars = %d\n", numChars);

    fclose(input);
```    

### Reading Line By Line using `fgets()`

* `fgets()` gets *upto* an entire line in the file, but limits the number of characters it reads to a certain amount to avoid *buffer overflows*
  * `char *fgets(char *s, int size, FILE *stream);`
  * `s` is the buffer (string) that the data will be read *into*
  * `size` is the limit: maximum number of bytes, MINUS ONE that will be read from the file: it automatically places the null-terminator `\0` in the buffer for you!
  * `stream` is the file you are reading *from*
  * It returns a pointer to a string: if it read a line successfully, it returns a pointer to the buffer; if it encountered an error or the *end of the file*: it returns `NULL`

```c

    FILE *input = fopen("foo.txt", "r");

    int numLines = 0;
    char buffer[1000];
    char *s;
    s = fgets(buffer, 1000, input);
    while(s != NULL) {
        //chomp out the endline character:
        // ie remove the endline character:
        if(buffer[strlen(buffer)-1] == '\n') {
            buffer[strlen(buffer)-1] = '\0';
        }
        printf("buffer = %s\n", buffer);
        numLines++;
        s = fgets(buffer, 1000, input);
    }
    printf("numLines = %d\n", numLines);
    fclose(input);
```

### More Observations

* `fgets` will *retain* the endline character, if you don't want it; it needs to be manually "chomped" out
* Opening a file for reading that does not exist or you don't have permissions for: error and `NULL`

### Misc

* Honorable mentions:
  * `rewind()`
  * `fseek()` will fast forward by a certain number of bytes

# Java

* Lots of ways; easiest: `Scanner`
* The `Scanner` will remove the endline characters for you

```java
File f = new File("data/foo.txt");
Scanner s = null;

try {
  //step 1: open the file for reading...
  s = new Scanner(f);

  //reads it line by line until it gets to the end of the file
  while(s.hasNextLine()) {
    String line = s.nextLine();
    System.out.println(line);
  }

  //step 3: close the scanner
  s.close();
} catch (FileNotFoundException e) {
  throw new RuntimeException(e);
}
```

* Even easier: Java's NIO (non-blocking I/O) library:

```java
Path path = Paths.get("data/foo.txt");
List<String> lines;
try {
  lines = Files.readAllLines(path);
  System.out.println(lines);
} catch (IOException e) {
  throw new RuntimeException(e);
}
```

## File Output

* Simplest way: `PrintWriter`
* It allows you to use `print, println, printf` methods

```java

		File f = new File("data/output.txt");
		try {
			PrintWriter pw = new PrintWriter(f);
			pw.print("Hello World");
			pw.println("Goodbye World");
			int x = 42;
			double y = 123.4;
			String name = "Chris";
			pw.printf("x = %d, y = %f, name = %s\n", x, y, name);
			pw.close();
		} catch (FileNotFoundException e) {
			throw new RuntimeException(e);
		}
```

# Book Demo

```c

    //what is the highest rated book?
    //load up the data line by line: File Input
    //.  process each token (piece of data): strtok
    //.  find the highest rating...
    //.  does that give us the actual book?

    double highestRating = 0.0;
    char *highestRatedTitle = NULL;
    char *authorFirstName = NULL;
    char *authorLastName = NULL;

    //1. open the file
    FILE *f = fopen("./books.csv", "r");
    //1a buffer to hold each line value...
    char buffer[1000];
    //ignore the first line (header data)
    char *line = fgets(buffer, 1000, f);
    line = fgets(buffer, 1000, f);
    while(line != NULL) {
        if(buffer[strlen(buffer)-1] == '\n') {
            buffer[strlen(buffer)-1] = '\0';
        }
        //printf("line = %s\n", line);
        //process the line: tokenize it and find the rating
        if(strlen(buffer) > 0) {
           char *token;
           token = strtok(buffer, ",");
           int bookId = atoi(token);
           token = strtok(NULL, ",");
           char *title = deepStrCpy(token);
           token = strtok(NULL, ",");
           char *firstName = deepStrCpy(token);
           token = strtok(NULL, ",");
           char *lastName = deepStrCpy(token);
           token = strtok(NULL, ",");
           char *isbn = deepStrCpy(token);
           token = strtok(NULL, ",");
           double rating = atof(token);
           //TODO: the others: Publisher,Original Publication Year,Date Read
           //printf("rating = %f\n", rating);
           if(rating > highestRating) {
             highestRating = rating;
             highestRatedTitle = title;
           }
        }
        line = fgets(buffer, 1000, f);
    }

    fclose(f);

    printf("Highest rating: %.2f\n", highestRating);
    printf("Title of best book: %s\n", highestRatedTitle);

```

```java

		double highestRating = 0.0;
		String bookTitle = null;
		String authorFirstName = null;
		String authorLastName = null;

		File f = new File("data/books.csv");
		try {
			Scanner s = new Scanner(f);

			String line = s.nextLine();
			while (s.hasNextLine()) {
				line = s.nextLine();
				if (!line.isEmpty()) {
					String tokens[] = line.split(",");
					int bookId = Integer.parseInt(tokens[0]);
					String title = tokens[1];
					String lastName = tokens[3];
					String firstname = tokens[2];
					String isbn = tokens[4];
					double rating = Double.parseDouble(tokens[5]);
					// TODO: handle the rest of the data..
					if (rating > highestRating) {
						highestRating = rating;
						bookTitle = title;
						authorFirstName = firstname;
						authorLastName = lastName;
					}
				}
			}

			s.close();
		} catch (FileNotFoundException e) {
			throw new RuntimeException(e);
		}

		System.out.println("Highest rating: " + highestRating);
		System.out.printf("%s by %s, %s\n", bookTitle, authorLastName, authorFirstName);

```


```text













```

# CSCE 155H - Computer Science I
## Encapsulation - Structures/Classes
### Fall 2026

* Built-in primitive types `int, double, char` are very limiting: not everything is (*just*) a number or character
* Real world entities are *composed* of multiple pieces of data
* Encapsulating multiple pieces of data into one "object" or "thing" allows you to deal with that one "thing"
* Solution: encapsulation
  * C: structures
  * Java: Classes
* Encapsulation is a mechanism that allows you to:
  1. Group pieces of data together to form one logical "unit"
  2. Protect that data from the outside world/code
  3. Group functionality that acts on that data with the data
* C: weak encapsulation, it only supports #1
* Java: supports all three, it has *strong* encapsulation (because it is an OOP = Object-Oriented Programming language)

## C

* C only supports *weak* encapsulation: #1 the grouping of data through *structures*
* Defining a structure:
  * Define using `typedef struct`
  * Generally: use `UpperCamelCasing` for structure names
  * Use `lowerCamelCasing` for structure variables
  * Declaration order matters!
  * If a structure is composed of other structures, those "other" structures need to be declared *first*
* Using a structure:
  * IF you have a regular structure, `Book b`, then use the dot operator: `b.title`
  * If you have a pointer: `Book *b` then use the arrow operator
  `b->title`
* Basic Utility Functions:
  * `init`-style initializer function
  * `create`-style factory function
  * `toString`-style functions

## Java

* Java is an OOP language that uses classes for encapsulation
  * Java supports strong encapsulation
  * Class names are `UpperCamelCased`
  * *Member variables* are `lowerCamelCased`
* Recall that Java offers **strong** encapsulation
* Java supports "strong encapsulation": you can "protect" your variables from the outside world
  * `public` allows *any* piece of code to change or view your variables!  Chaos!
  * `protected` (inheritance: next semester)
  * `private`: only the class and instances of the class can see the variable
  * Best practice: make everything `private` unless you have a Very Good Reason
* You can control access through getters/setters (but generally you prefer *immutable objects*)
* Java allows you to define *nontrivial* methods
* Use your IDE to generate "boilerplate" code: constructors, getters, setters, `toString`

```text










```

# CSCE 155H - Computer Science I
## Recursion
### Fall 2026

* Challenge: print a count down without a loop!
* Print 10, 9, 8, 7, ..., 1, Blast Off!
* no loops
* no hardcoding!
* In general, *recursion* is something that references itself
* Fibonacci Sequence

$$\begin{equation*}
    f(n) = \begin{cases}
               1               & n = 1\\
               1               & n = 2\\
               f(n-1) + f(n-2) & \text{otherwise}
           \end{cases}
\end{equation*}$$

$$1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, \ldots$$

* In coding, a function is recursive if it makes one or more calls to itself

## Designing Recursive functions

* Every recursive function needs one or more *base cases* in which no further recursion is performed
  * Some base cases may be used for error handling
  * Base cases generally come *first* in the function
* You make one or more recursive calls that *must* make progress toward the base conditions
* Initialization: you have to make the initial call to a recursive function

## Recursion: The Good

* Recursion can be useful or "good"
  * Many divide-and-conquer algorithms are presented recursively
  * It is a good way to think "inductively"
  * Many functional programming languages encourage or primarily use recursion (Haskell, Scheme, Lisp)
  * Recursion can also lead to "simple" or "clean" or "beautiful" code that is easily understood

## Recursion: The Bad

* You risk overflowing your stack with runaway recursion
* Even if it isn't runaway (infinite) then you are still abusing the call stack!  Which is *limited*
* Most/all recursion can be rewritten as a regular loop or you *simulate* the recursion
* You risk a naive *exponential* approach to a problem

## Eliminating Recursion

* You can *always* use a regular old loop and data structures to "simulate" recursion
* Another technique: tail recursion (eliminates multiple stack frames): the compiler can optimize your recursive code away and use only one stack frame
* You can use *memoization*
  * Go ahead and use recursion, but...
  * You *don't* repeat previously computed values
  * You *cache* or store them in a (array, list, map)
  * Maintain a table or "tableau" or cache of computed values
  * Initially: these will all hold dummy values: not yet computed
  * You make a function call: if the value has already been computed (in the cache) then you use it
  * Otherwise: You "pay" for the recursion and compute it recursively, BUT you then cache the result
  * Look it up: if computed already, the value will be used: pay for the recursion when we have to, but we don't pay when we don't have to

```c
#include <stdlib.h>
#include <stdio.h>
#include <string.h>

#include "book.h"

void countDown(int n) {

    if(n < 0) {
        printf("ERROR\n");
    } else if(n == 0) {
        //base case
        //termination/continuation condition
        printf("Blast Off!\n");
    } else {
        printf("%d\n", n);
        //progress toward terminating condition:
        //iteration
        countDown(n-1);
    }
}

int fibonacci(int n) {

    if(n < 1) {
        return -1;
    } else if(n == 1 || n == 2) {
        return 1;
    } else {
        return fibonacci(n-1) + fibonacci(n-2);
    }
}

long fibonacciMemoization(int n, long *values) {

    if(n < 1) {
        return -1;
    } else {
        if(values[n] != 0) {
          return values[n];
        } else {
            long a = fibonacciMemoization(n-1, values);
            long b = fibonacciMemoization(n-2, values);
            long c = a + b;
            values[n] = c;
            return c;
        }
    }
}

int main(int argc, char **argv) {

    int n = 45;
    long *values = (long *) malloc( sizeof(long) * (n+1) );
    for(int i=0; i<=n; i++) {
        values[i] = 0;
    }
    values[1] = 1;
    values[2] = 1;
    int fib = fibonacciMemoization(n, values);
    printf("fib(%d) = %d\n", n, fib);
    printf("longs are %d\n", sizeof(long));
    return 0;
}

```

```java
package unl.soc;

import java.math.BigInteger;
import java.util.HashMap;
import java.util.Map;

public class Demo {

	public static BigInteger fibonacci(int n, Map<Integer, BigInteger> values) {

		if (n < 1) {
			return BigInteger.ZERO;
		} else {
			if (values.containsKey(n)) {
				return values.get(n);
			} else {
				BigInteger a = fibonacci(n - 1, values);
				BigInteger b = fibonacci(n - 2, values);
				BigInteger c = a.add(b);
				values.put(n, c);
				return c;
			}
		}
	}

	public static void main(String[] args) {

		Map<Integer, BigInteger> values = new HashMap<>();
		values.put(1, BigInteger.ONE);
		values.put(2, BigInteger.ONE);
		int n = 10000;
		BigInteger result = Demo.fibonacci(n, values);
		System.out.printf("fib(%d) = %s\n", n, result);

	}

}
```

$${n \choose k} = \frac{n!}{(n-k)!k!}$$

$n = 5$: 5 people
$k = 2$: the number of ways of choosing 2 of the five to form pair

```text











```

# CSCE 155H - Computer Science I
## Algorithms, Searching & Sorting
### Fall 2026

# Introduction & Demonstration

* Huge part of Computer Science: data processing
* Fundamental operations: *searching*, *sorting*
* Form the basis or preprocessing step of many algorithms
* Large variety of algorithms have been developed  

## Demo

* Demo: write a function to search a collection for a particular element
  * What is a collection? List, array, set, etc.
  * What is an element?  `int, double, char, Student, Book`, etc.
  * What is your criteria?  ISBN, ratings, authors, etc.
  * The first one, second, last, all of them?
  * Minimum/Maximum/Median
* Pseudocode: fake code

## Linear Search

* Linear Search makes no assumptions about the input
* It simply checks every element until the end
* Brute force: it searches until it finds what it is looking for or all elements have been examined
* Sometimes it is lucky: you make one comparison and you are done!
* Worst case scenario: you make $n$ comparisons (last element matches or unsuccessful search)
* $t(n) = n$: linear function, thus "linear" search
* Consequences:
  * Suppose $n$ is "large": $n = 1M$, that means there are up to $1M$ comparisons
  * Suppose $n \rightarrow 10n$ how many more comparisons does it now make?  10 times as many operations or 10 times as slow
  * What is the "growth rate" of such a function?
* Is there a better way?

## Binary Search

* If the array is sorted, then you can exploit that *structure*
* Idea:
  * You look at the middle element $m$
  * If $m = e_k$: done, successful search
  * If $e_k < m$: search the left half
  * If $m < e_k$: search in the right half
  * Repeat until you either find an element (stop) OR you end up with an empty sub-array (unsuccessful search)
* Observation: binary search fails if the array is not sorted!  How do we sort?


### Analysis

* How much better is binary search than linear search?
* Aside: you can write a non-recursive version of binary search
* Non-trivial fact: binary search only requires about $\log_2{n}$ comparisons
* If you go from $n$ to $10n$, there are only a few more comparisons (not 10 times slower)
* The rate of growth is *diminishing* as $n$ grows
* Linear search is *exponentially* slower than binary search

# Sorting

* Given an (ordered) collection of elements, rearrange them so that they are sorted (according to some criteria)
* Lots of different sorting algorithms, each with different properties
* We'll examine two of them...

### Selection Sort

* Each iteration you select the minimum among the remaining elements and place it where it needs to be
* First iteration: $i = 0$
  * Search elements $0\ldots n-1$ for the minimum, $m$
  * Swap $a_0$ and $m$
* Second iteration: $i = 1$
  * Search elements $1\ldots n-1$ for the minimum, $m$
  * Swap $a_1$ and $m$
* Third iteration: $i = 2$
  * Search elements $2\ldots n-1$ for the minimum $m$
  * Swap $a_2$ and $m$
* $i$-th iteration:
  * Search elements $i\ldots n-1$ for the minimum $m$
  * Swap $a_i$ and $m$
* Repeat for $i = 0, \ldots n-2$

### Quick Sort

* You divide and conquer:
  * Choose a "pivot" element
  * Place elements LESS than the pivot to the left, greater to the right
  * "Recurse" on the left/right "partition"
  * until the size is $\leq 1$
* Quick sort makes (on average) $n\log{n}$ comparisons!
  * Quasilinear

## Sorting in Practice

* In general you do NOT need to write your own searching/sorting algorithms/functions
  * Lots of copy-pasta for different types
  * Lots of testing
  * Lots of debugging
  * Don't roll your own!
* You use one built-in generic sorting/searching algorithm/function/method
  * C: `qsort`
  * Java: `Collections.sort`
* However, the built-in functionality is *generic* so it doesn't know what the elements are or how to compare them.

### In C: Comparator Functions

* A comparator function is a function that compares two ***things***, $a, b$ and returns:
  * it returns *something* negative if a < b
  * it returns zero if a is equal to b
  * it returns *something* positive if a > b (b < a)
* In C, the signature of a comparator *MUST* be:  
  `int cmp(const void *a, const void *b)`
* It returns an integer (following the pattern above)
* It takes two arguments: generic void pointers
* The `const` keyword ensures that no changes are made by the comparator function
* Inside the function, you follow a general pattern:
  * You cast the generic void pointers as the actual types that you are comparing
  * You setup a if-else statement to return something negative, zero, or something positive depending on the relative ordering of your arguments

### Sorting with `qsort`
```c
void qsort(void *base,
           size_t nel,
           size_t size,
           int (*compar)(const void *, const void *));
```

* Returns `void`: nothing to return; it modifies the array you give it (sorts it)
* `base`: is the array you want to sort; it is not `const`!
* `nel` is the size of the array (number of elements)
* `size` is the number of bytes each element takes: hint always use `sizeof()`
* `compar` is a function pointer to your comparator (more later); for now just know that you use the function's name

### Searching with `bsearch`

* Its a binary search implementation
* Signature:
```c
void* bsearch(const void *key,
              const void *base,
              size_t nel,
              size_t size,
              int (*comp)(const void*, const void*) );
```

## Demo Code

### C

```c

int cmpBookByRating(const void *a, const void *b) {
    const Book *x = (const Book *)a;
    const Book *y = (const Book *)b;

    if(x->averageRating > y->averageRating) {
        return -1;
    } else if(x->averageRating < y->averageRating) {
        return 1;
    } else {
        return 0;
    }

}


int cmpBookByTitle(const void *a, const void *b) {
    const Book *x = (const Book *)a;
    const Book *y = (const Book *)b;

    return strcmp(x->title, y->title);
}

int cmpBookByAuthorTitle(const void *a, const void *b) {
    const Book *x = (const Book *)a;
    const Book *y = (const Book *)b;

    int result = strcmp(x->author.lastName, y->author.lastName);
    if(result == 0) {
        result = strcmp(x->author.firstName, y->author.firstName);
    }
    if(result == 0) {
        result = strcmp(x->title, y->title);
    }
    return result;

}


```

```c

    //print all of the book data read from the csv file:
    for(int i=0; i<numBooks; i++) {
        printBook(&books[i]);
    }

    printf("=================================================\n");

    //sort by title...
    qsort(books, numBooks, sizeof(Book), cmpBookByTitle);

    for(int i=0; i<numBooks; i++) {
        printBook(&books[i]);
    }

    printf("=================================================\n");

    //sort by author/title...
    qsort(books, numBooks, sizeof(Book), cmpBookByAuthorTitle);

    for(int i=0; i<numBooks; i++) {
        printBook(&books[i]);
    }

    printf("=================================================\n");


    //sort by author/title...
    qsort(books, numBooks, sizeof(Book), cmpBookByRating);

    for(int i=0; i<numBooks; i++) {
        printBook(&books[i]);
    }

    printf("=================================================\n");

    //goal: find "Rogue Moon"
    Book key;
    initBook(&key, 0, "Rogue Moon", "", "", 0.0, 0);
    qsort(books, numBooks, sizeof(Book), cmpBookByTitle);
    Book *foundBook = (Book *) bsearch(&key, books, numBooks, sizeof(Book), cmpBookByTitle);
    if(foundBook != NULL) {
         printBook(foundBook);
    } else {
        printf("did not find the book!\n");
    }

```


### Java

```java
//sort by author (last name/first name) then title
Comparator<Book> cmpByAuthorTitle = new Comparator<>() {

  @Override
  public int compare(Book a, Book b) {
    int result = a.getAuthor().getLastName().compareTo(b.getAuthor().getLastName());
    if(result == 0) {
      result = a.getAuthor().getFirstName().compareTo(b.getAuthor().getFirstName());
    }
    if(result == 0) {
      result = a.getTitle().compareTo(b.getTitle());
    }
    return result;
  }

};

Collections.sort(books, cmpByAuthorTitle);
printBooks(books);

Comparator<Book> cmpByRating = Comparator.comparing(Book::getAverageRating).reversed();
Collections.sort(books, cmpByRating);
printBooks(books);

Comparator<Book> cmpByAuthorTitleRating = Comparator.comparing(Book::getAuthor)
                                                .thenComparing(Book::getTitle)
                                                .reversed()
                                                .thenComparing(Book::getAverageRating)
                                                .reversed();
Collections.sort(books, cmpByRating);
printBooks(books);
```

# More on Function Pointers & Generic Programming

* How can we "pass" a function to another functions as a parameter so that that function can "use" (call) the passed function
* Doing so is generally referred to as a "callback" (a function passed to another function is the "callback" and the function invoking it "calls it back")
  * GUI = Graphical User Interface: you define a "submit" button
  * Example: sorting/searching: you pass in a comparator to order two elements
  * `Integrate(f, a, b)` function that runs another function `f`
* In memory: a function is simply code that is stored in memory
* Ie the function is stored at a particular memory address (in the stack)
* You can thus create a *pointer* to the memory location that contains a function: a function pointer

```c

  //create a pointer called ptrToFunc that can
  // point to any function that returns an integer
  // and takes three arguments: (int, double, char)
  int (*ptrToFunc)(int, double, char);

  //create a pointer that can point to a math function:
  //. sin, cos, sqrt: takes a double adn returns a double
  double (*mathFuncPtr)(double) = NULL;

  //make mathFuncPtr point to sin:
  mathFuncPtr = sin;

  double y = runMath(3.14159/2.0, mathFuncPtr);
  printf("y = %f\n", y);

  mathFuncPtr = sqrt;
  y = runMath(3.14159/2.0, mathFuncPtr);
  printf("y = %f\n", y);

```

```text















```
