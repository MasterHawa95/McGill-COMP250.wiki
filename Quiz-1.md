1. In a number system, the value of a number depends on its position. In a decimal system, each number has a place value of 10 times the place to its right. For example, the place value of 3 in (362)10 is (300)10. What is the place value of 5 in  (451)6?
Answer: (50)6 

2. Perform the sum of the binary numbers (11110) and (10011). Write out the answer as a binary number.
Answer:	110001	

3. How many bits do we need to represent the decimal number 359 in binary? Convert this answer to binary and write it out.
Answer:	9 bits are needed to represent the decimal 359 in binary. 359 in binary is 101100111. The number 9 in binary is 1001.

4. What is outputted by the following snippet of code ?

int [][] list_of_numbers = { {3, 4, 5}, {1, 2, 9, 7}, {6, 7} };

System.out.println(list_of_numbers.length);

Answer: 3

5. Given:
a
b=true
c=false
d=true
What would be the result of the following expression?
(a || b) && ( !(c && b)|| !d || !a)
Answer: true 

6. Consider this snippet of code.

int[ ] myArray;

double[ ] yourArray = new double[10];

char[ ][ ] ourArray = new char[10][10];

Select all the statements that will cause an error.
Answers: 	
(error) myArray[ 3 ] = 2;

ourArray[3][3] = 'd';

(error) yourArray[4] = myArray[3];

(error) ourArray[10][10] = 'h';

(error) ourArray[3[4]] = myArray[3] + yourArray[4];

7. When creating a String object in java, there’s subtle difference between using the String literal syntax (e.g “java”) and using the new() operator.

Consider the example below:

public class Sample{  

       public static void main(String arg[]){  

String s1, s2, s3;  

s1 = new String(“hello”);

s2 = “hello”;

s3 = “hello”;

       }

  }
Which of the following expressions, when printed, will return True?  Select all that apply.
Answers: 
(false) s1 = = s2;
(true) s2 = = s3;
(true) s1.equals(s2)
(true) s2.equals(s3)

8. Consider the following snippet of code.

public class Example{

    String str=new String(″good″);

    char［］ch={′a′,′b′,′c′};

    public static void main(String args［］){

        Example ex=new Example();

        ex.change(ex.str,ex.ch);  

        System.out.print(ex.str+″and″);

        System.out.print(ex.ch);

    }

    public void change(String str,char ch［］){

        str=″test ok″;

        ch［0］=′g′;

    }

}

Which of the following best corresponds to what will be printed ?
Answer: good and gbc

9. Consider the code for class Dog.

class Dog {

   public void bark() {

      System.out.println("Woof!");

   }

}

 

class Doggo extends Dog {

   public void bark() {

      System.out.println("Bork!");

   }

}

 

public class Main {

   public static void main(String[] args) {

       Dog pupper = new Doggo();

       pupper.bark();

   }

}
Answer: Bork!

10. Assume class Grandchild inherits class Parent and class Parent inherits class Grandparent. A method in Grandparent is overridden in Parent class. Which of the following statement is true ?
Answer: The Child class only inherits the same method as the overridden one in the Parent class.

