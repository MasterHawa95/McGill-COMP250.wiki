Q1: How many swap operations will be necessary to sort (ascending) this list using the insertion sort algorithm seen in class?

[4, 1, 2, 5, 3]

Answer:	4

Q2: What will this return if we call secret(12) ?

int secret(int n){  

    if (n == 2)

         return n;

    else

         return n /(secret(n / 2));

}
Answer: Stack overflow error (infinite recursion) 

Q3: What is returned by this function? Answer in terms of the input n.

int f(int n){

  if( n == 0 ) return 1;

  return f( n-1 ) + f( n-1 );

} 
Answer: 2^n 

Q4: Suppose you use the binary search algorithm to search for the value 34 in the following sorted list. How many comparisons will you do between the search value 34 and the elements in the list ?

[0, 3 ,5, 7, 10, 16, 18, 21, 29, 34, 56, 98]

Answer:	4

Q5: Let t(n) = 100n + 283n^2 + 4n^3. Which of the following g(n) is the largest O(g(n)) bound for t(n)? 
Answer: n^4

Q6: Consider the following function:

public static int myFunc(int n) {

    if (n <= 1) {

         return n;

    }

     return myFunc(n-1) + myFunc(n-2) + myFunc(n-3);

}

 If we call myFunc(4), which of the following will be returned ?
Answer: 2

Q7: If it has been shown that proposition P(n) holds for n=k, then n = k+2 holds, and subsequently, that P(n) holds for n = 2, then which of the following conclusions is correct? Choose the best answer. 
Answer: P(n) holds for all positive even n 

Q8: Consider the following function:

public void func(int N){

    int i = 2 * 2N;

    while( i > 1){

        i/=2;

    }

}

Which of the following is the most accurate running time using O notation of this function?

Choose the best answer.

Answer: O(log(N))

Q9: Define the maximum of two polynomials f(n), g(n): max{f(n), g(n)} to be whichever has the higher order of n and the minimum min{f(n), g(n)} to be whichever had the lower order of n. Which of the following statements are true? 
Answer: O(f(n) + g(n)) = O(max{f(n), g(n)])

Q10: Which of the following is the most accurate running time using O notation of this algorithm?

Choose the best answer:

void fun (int n){

   int i=0;         //----- line 1

   while(i*i*i<=n)  //----- line 2

       i++;         //----- line 3

}

Answer: O(n^1/3)