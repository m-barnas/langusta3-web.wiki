In order to see the result JSON, you can use a tool such as [POSTMAN](https://www.getpostman.com/), alternatively paste URLs into your favourite web browser.

_Note: Make sure your tomcat container is up and running before the action._

### How many words belong to a given pattern
_A user chooses a pattern and this url returns a list of infinitives (size of the list is the number)_

Example: Finds all infinitives that represent the pattern chlév  
> http://localhost:8080/PB138/langusta3/word/find-infinitives?pattern=chlév  

SQL: `SELECT DISTINCT ON(infinitive) * FROM word WHERE pattern='chlév';  `
    
    
### How many words belong to [exactly one pattern / one or more patterns / exact number of patterns]
_A user enters a number and this url returns a list of infinitives_  
  
Example: Finds all word's infinitives that are represented by 2 patterns  
> http://localhost:8080/PB138/langusta3/word/find-by-number-of-patterns?number-of-patterns=2  
  
SQL: `SELECT word.infinitive FROM word GROUP BY word.infinitive HAVING count(DISTINCT word.pattern) = 2;  `
  
  
### All occurrences of a word
_A user enters a word and this url returns a list of Words_  
  
Example: Finds all occurrences of the word advokáta  
> http://localhost:8080/PB138/langusta3/word/find-by-declined-value?declined-value=advokáta    

SQL: `SELECT * FROM word WHERE declined_value='advokáta'; ` 
  
  
### All patterns for a given word
_A user enters a word and this url returns a list of patterns_

Example: Finds all patterns that represent a word advokátu
> http://localhost:8080/PB138/langusta3/word/find-patterns?declined-value=advokátu  

SQL: `SELECT DISTINCT word.pattern FROM word WHERE declined_value = 'advokát';`
  
  
### All declined forms of a given word (for each pattern that represents the word)
_A user enters a word and this url returns a list of patterns and for each pattern all forms of the word_  
    
Example: Finds all declined values of a word advokát for pattern student  
> http://localhost:8080/PB138/langusta3/word/find-all-forms?infinitive=advokát&pattern=student    

SQL: `SELECT * FROM word WHERE infinitive = 'advokát' AND pattern = 'student';`  