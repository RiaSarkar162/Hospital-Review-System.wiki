# Coding Standards

A coding standard gives a uniform appearance to the codes written by different engineers. It improves readability, and maintainability of the code and it reduces complexity also. It helps in code reuse and helps to detect error easily. 

### Classes and Interfaces:
Class names should be nouns, in mixed case with the first letter of each word capitalized.
Interfaces name should also be capitalized just like class names. Use whole words and must avoid acronyms and abbreviations.
### Examples:
1.	class Raster;
2.	class ImageSprite;

### Methods:
Methods should be verbs, in mixed case with the first letter lowercase letter of each internal word capitalized.
### Examples:
1.	void update (int new value)
2.	void topSpeed (int increment)

### Functions and variables
Functions should be named using lowercase, and words should be separated with an underscore. Variable names should be short yet meaningful.Should not start with underscore( ') or dollar sign '$' characters.Should be mnemonic i.e, designed to indicate to the casual observer the intent of its use.
One-character variable names should be avoided except for temporary variables.
Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for
characters.
### Examples:
1.	int I = 0;
2.	int raster =1;

### Private Field
There is no real convention for private instance fields because these fields are never exposed. Its also similar with variables.
### Example:
1.	userId;
2.	mobile;

### Constant Variable:
The constant variable in the equation was a fixed cost so we could do nothing about it unless we made a drastic change.
### Example:
1.	userld;
2.	hospitalId
 
### Object:
 
Object declarations can be made on a single line if they are short (remember the line length guidelines). When an object declaration is too long to fit on one line, there must be one property per line.

