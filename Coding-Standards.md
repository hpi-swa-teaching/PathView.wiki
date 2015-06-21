###Code Standards###

How every method should look like:
```smalltalk
methodName
"method comment"

| temp vars |
statements 
```

* Smalltalk idioms
* No point at end of method
* access instance variables using `self` keyword (WE DO NOT ACTIVELY CHANGE EVERY OCCURENCE, BUT CORRECT THE CODE ONCE WE READ A METHOD USING IT WRONG)
* add class comments to the classes you worked with
* choose expressiv and descriptive method names, which doesn't exist in the system already


###Tests Standards###

* Only one feature tested in a test
* No nested asserts

###Process Standards###

* one branch for each feature
* only merge branches with pull requests, for code review. look for:
 * code smells
 * things you don't understand
 * typos
 * improvements of code quality
