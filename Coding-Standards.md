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
* choose expressive and descriptive method names, which don´t already exist in the system

* Try to only have one return value, e.g do

```smalltalk
^ someBoolean
  ifTrue: [ someValue ]
  ifFalse: [ someOtherValue ]
```
instead of
```smalltalk
someBoolean ifTrue: [ ^ someValue ]
^ someOtherValue
```

###Tests Standards###

* Only one feature tested in a test
* No nested asserts
* Use no indentation for nested mocks do

```smalltalk
self mock: #chooseFrom:title: of: UIManager default class toReturn: moreThanOneClass during: [
self mock: #getClasses of: instance class toReturn: collectionWithTestClass during: [
...
```

instead of

```smalltalk
self mock: #chooseFrom:title: of: UIManager default class toReturn: moreThanOneClass during: [
	self mock: #getClasses of: instance class toReturn: collectionWithTestClass during: [
...
```

###Process Standards###

* one branch for each feature
* only merge branches with pull requests, for code review. look for:
 * code smells
 * things you don't understand
 * typos
 * improvements of code quality
