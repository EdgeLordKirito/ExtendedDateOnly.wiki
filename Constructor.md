# Constructor
 `ExtendedDateOnly` [File Link](https://github.com/EdgeLordKirito/ExtendedDateOnly/blob/master/ExtendedDateTime/ExtendedDateOnly.cs) has 4 Constructors  

Constructor 1:
```cs
public ExtendedDateOnly(int year)
```
This Constructor initializes `ExtendedDateOnly` with the given year while setting day and month to the value 1. The value of `isZeroLegal` is set to false.

Constructor 2:
```cs
public ExtendedDateOnly(int year, bool isZeroLegal)
```
This Constructor has the same Functionality as Constructor 1 but sets the internal value of `isZeroLegal` to your specified value.

Constructor 3:
```cs
public ExtendedDateOnly(int day, int month, int year)
```
This Constructor initializes `ExtendedDateOnly` with the 3 given values. The value of `isZeroLegal` is set to false.

Constructor 4:
```cs
public ExtendedDateOnly(int day, int month, int year, bool isZeroLegal)
```
This Constructor has the same Functionality as Constructor 4 but sets the internal value of `isZeroLegal` to your specified value..