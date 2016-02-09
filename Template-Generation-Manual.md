This document describes the components for generating a question template in the randomized quiz generator.

1.  Any statement of the code that should NOT be displayed can be hidden by putting a ``//HIDE`` comment at the end of the statement.
2. General structure of question is as follows where the questions is What is the value of result when the following code is executed,

```java
class ExampleProgram { //HIDE
  public static void main(String[] args) { //HIDE 
      // code visible to the user 
      System.out.println(result); //HIDE
  }
} //HIDE
```

3. ``rand(low,high)``: gives a value in the range [low, high]
4. ``randset(array(item1,item2...))``: gives a random item from the set
5. An existing variable can be accessed is subsequent substitutions by surrounding it with ``%``. For example, s1 can be accessed by including ``%s1%``.
6. Selection from existing variables can be done in the following way, in which ``s5`` is either ``s4 − 1``, or ``s4`` or ``s4 + 1`` with equal probablities. One can manipulate the probablities, and therefore distribution, using appropriate conditions.

```php
//Equal chance of any condition happenning
$decidor=rand(0,2); 
if($decidor==0) {
  return %s4% + 1; //First result 
}
elseif($decidor==1) { 
  return %s4%;
}
else {
  return %s4% - 1; 
}
```

7. randset can be used to randomize variables AND operators. Some examples,

* ``s1 = randset(array("true","false"),s3 = randset(array("!","!!","!!!")),val =′s3′′s1′``.
* ``s1=rand(1,10), s2=rand(1,5), double val = ′s1′.′s2′;``