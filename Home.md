Welcome to the Java wiki!
```java
public class Main {
  public static void main(String [] argv) {
    System.out.println ("Hello World");
    }
  }
```

```java

String greeting = "Hello";   //Strings
System.out.print(greeting + " world");  //Concatenar y Print

int myNumber = 4;

double myDouble = 3.21;

int myNumberII = 5;
myNumberII++;
myNumberII-=myNumber;
myNumberII*=myNumber;
myNumberII+=myNumber;
myNumberII/=myNumber;

int result = myNumber + myNumberII;

System.out.print(result);

String myString;
myString = null;
myString = "What";

boolean myTruth = True;
myTruth = (5 <= myNumber);
myTruth = (5 == myNumber);
myTruth = (5 != myNumber);
myTruth = !(myTruth);
boolean myTruthII = True;
myTruth = myTruth && myTruthII;
myTruth = myTruth || myTruthII;



int myInteger;
double myDoubleII;

if (myTruth) {
    System.out.println("True");
}

if (myTruth) {
    System.out.println("True");
} else {
    System.out.println("False");
}

if (myTruth) {
    System.out.println("True");
} else if (myTruthII) {
    System.out.println("False, True");
} else {
    System.out.println("False");
}

String myStringII = "What";
myTruth = myString.equals(myStringII); // Methods

if (myString == null) {
    System.out.println("Nothing");
} else {
    System.out.println(myString);
}

public class MyClass { //Declaración de class
 public static void main(String[] args) {
    //Code
  }

}
```