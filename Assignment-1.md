//package assignment1;
//import java.util.Arrays;

public class Message { // creates a new class Message 

  
 public String message; // new String of TYPE message 
 public int lengthOfMessage; // new int length of message 


 public Message (String m){ // Constructor 1  
   message = m;
   lengthOfMessage = m.length();
   this.makeValid();
 }
 
public Message (String m, boolean b){ // Constructor 2
  message = m;
  lengthOfMessage = m.length();
}

//makeValid modifies message to remove any character that is not a letter and turn Upper Case into Lower Case
public void makeValid(){ 
  String s = this.message;  
  s = s.replaceAll("[^a-zA-Z]", ""); // replaces all punctuation and spaces except letters 
  s = s.toLowerCase(); // changes everything to lower case
 this.lengthOfMessage = s.length(); // changes length of message to new length 
 this.message = s; // modified valid message      
}

//prints the string message
public void print(){ 
  System.out.println(message);
}

//tests if two Messages are equal
public boolean equals(Message m){ 
  if (message.equals(m.message) && lengthOfMessage == m.lengthOfMessage){
    
    return true;
  }
    return false;
}

public void caesarCipher(int key){  // caesarCipher implements the Caesar cipher : it shifts all letter by the number 'key' given as a parameter @param key
  
  int correctedKey = key%26; // change key to be between [-26,26]
  if (correctedKey < 0){ //change key to be between [0,26]
    correctedKey = correctedKey + 26;
  }
  
  String s = this.message;
  String t =""; // String to store encrypted message
  
  for (int i = 0; i < s.length(); i++){ // loop through each char in the String 
    char c = (char)(s.charAt(i) + correctedKey); // shift the char at i location in the string by key[0,26] and return char
    if (c >'z'){ // if char falls off the alphabet
    t = t + (char)(s.charAt(i) - (26-correctedKey));
    }
    else{ // if char does not fall off the alphabet, simply add the key 
    t = t + (char)(s.charAt(i) + (correctedKey));
    }
  }
  this.message = t;
  this.lengthOfMessage = t.length();
 }

// caesarDecipher decrypts ceasarChipher
public void caesarDecipher(int key){ 
  this.caesarCipher(- key);
}

 // * you will implement the following algorithm :
 // * - compute how often each letter appears in the message
//  * - compute a shift (key) such that the letter that happens the most was originally an 'e'
//  * - decipher the message using the key you have just computed

//caesarAnalysis breaks the Caesar cipher
public void caesarAnalysis(){ 
  //1. Create a double array with each letter from the alphabet and initalize to zero 
  //2. Read each character in message string and store at alphabet[i][o]
  //3. Compute how often each letter is found in the string and store with corresponding alphabet in alphabet[i][1]
 
 String s = this.message;
 int[][] alphabet = new int[26][2]; //array that stores int for number of times each letter appears in the string 
 

 //initialize all letters in array from 97-221 -- ascii of 'a' to 'z' in array 
 for (int i = 0; i < 26; i++) {
   alphabet[i][0] = (97 + i);
 }

//initialize all values in array to zero 
 for (int i = 0; i < 26; i++) {
     alphabet[i][1] = 0;
   }
    //System.out.println(Arrays.deepToString(alphabet));  
  
 for (int i = 0; i < s.length(); i++) { //loop through the string message
   char character = s.charAt(i); //this gives the letter in the string at position i
   int charNumber = ((int)(character - 97)); //gives array index for letter from 0-25 
   int counter = alphabet[charNumber][1]; //retrieve current count 
   counter++; //increase by 1 
   alphabet[charNumber][1] = counter; //store new count back into array 
 }

 //System.out.println(Arrays.deepToString(alphabet));  
 
//find largest index in alphabet[][]  
int largestIndex = 0;
int key = 0;
 for (int i = 1; i < 26; i++) { //find the max value in the array 
   int newnumber = alphabet[i][1];
   if (newnumber > alphabet[largestIndex][1]) {
    largestIndex = i;
    }
   }
 //System.out.println(largestIndex);
 //System.out.println(s);

//deduce correct key
 if (largestIndex > 4) {
   key = -(largestIndex-4); //-ve key because you have to shift every letter down 
 }
 else {
 key = (4 - largestIndex); //+ve key because you have to shift every letter up
 }

//System.out.println(key);

caesarCipher(key); //use caesarCipher method to shift all the letters by the key we figured out 
}

//vigenereCipher implements the Vigenere Cipher : it shifts all letters from message by the corresponding shift in the 'key'[] @param key
public void vigenereCipher (int[] key){ 
  //1. Loop through message and retrieve each character 
  //2. If the message is longer than the key, take % to bring the range back within the range of the key 
  //3. Use helper method caesarShift to shift each letter by its proper key 

  String s = this.message;
  String t = ""; //String that will store encrypted message
  
  for (int i = 0; i < s.length(); i++) {
    char c = s.charAt(i);

    if (s.length() > key.length) {
      int shift = key[i % key.length];
      t += caesarShift(c,shift);
    }
    else {
      t += caesarShift(c, key[i]);
    }
  }
 // System.out.println(t);
  this.message = t;
  this.lengthOfMessage = t.length();
}

//vigenereDecipher deciphers the message given the 'key' according to the Vigenere Cipher @param key
public void vigenereDecipher (int[] key){ 
//1. Create inverse key (loop through key array and change each value to a negative value)
//2. use method vignereCipher to to shift each character by the opposite key to decipher the message 

  int[] flipKey = key;
  for (int i = 0; i < key.length; i++) {
    flipKey[i] = (-key[i]);
  }
    //System.out.println(Arrays.toString(flipKey));

  this.vigenereCipher(flipKey);
 // this.vigenereCipher(flipKey);
}

//transpositionCipher performs the transition cipher on the message by reorganizing the letters and eventually adding characters @param key
 public void transpositionCipher (int key){ 
   //1. Create matrix of proper size 
  //2. Double for loop to loop through the matrix and fill it with char from message 
  //3. Read matrix column by column to retireve encrypted message 
  //4. this.message and this.lengthOfMessage changes 

   String s = this.message;
   String t = ""; //encrypted message will be stored here
   int k = s.length();
   int l = 0; //counter
   int column = key;
   int row = ((k/column)+1);
   
   char[][] matrix = new char[row][column];
   
   for (int i = 0; i < row; i++) { //arranges message in matrix
     for (int j = 0; j < column; j++) {
       if (l < k) {
       matrix[i][j] = s.charAt(l);
       }
       else {
       matrix[i][j] = '*'; //add star at empty locations (changes length of message)
       }
       l++;
     }
   }
   
     for (int i = 0; i < column; i++) {
       for (int j = 0; j < row; j++) {
         char c = ((char)matrix[j][i]);
         t += c;
       }
     }
     this.message = t; //encrypted message stored as string
     this.lengthOfMessage = t.length(); //length of encrypted message
   }

//transpositionDecipher deciphers the message given the 'key'  according to the transition cipher   
public void transpositionDecipher (int key){ 
  //1. Construct array of proper size 
  //2. Read array row by row 
  //3. Remove everything except letters (*)
  //4. Update String message 
  //5. Update length of message 
  String s = this.message;
  String t = ""; //decrypted message will be stored here
  int k = s.length();
  int l = 0;
  int column = key; 
  int row = (k/column);
  
  char[][] dMatrix = new char[row][column];
  
  for (int i = 0; i < column; i++) { //arranges message to decrypt in matrix 
    for (int j = 0; j < row; j++) {
      dMatrix[j][i] = s.charAt(l);
      l++;
    }
  }
  for (int i = 0; i < row; i++) { //reads dMatrix row by row and stores in string
    for (int j = 0; j < column; j++) {
      char c = ((char)dMatrix[i][j]);
      t += c;
    }
  }
  t = t.replaceAll("[^a-zA-Z]", ""); //removes all */other punctuations? 
  //System.out.println(t);
  this.message = t; //decrypted message stored as string 
  this.lengthOfMessage = t.length(); //length of decryped message
 }

//caesarShift is a helper method that takes as input a char and shifts it by input key (returns a shifted char)
public static char caesarShift(char c, int key){  
  //1. correct key in case it falls off the alphabet / account for -ve keys 
  int correctedKey = key%26; // change key to be between [-26,26]
  char shiftedChar = (char)(c + correctedKey);
  char finalShiftedChar;

  if (shiftedChar >'z'){ // if char falls off the alphabet (after z) 
    int finalCorrectedKey = (int)(correctedKey - ('z' - c));
    finalShiftedChar = (char)('a' + finalCorrectedKey-1);
  }

    else if (shiftedChar < 'a') { //if char falls off the alphabet (before a)
      int finalCorrectedKey = (int)(correctedKey + (c - 'a'));
      finalShiftedChar = (char)('z' + finalCorrectedKey+1);
    }

      else { //if char is within the range of the alphabet
        finalShiftedChar = (char)(c + correctedKey);
      }
  return finalShiftedChar;
}
}
