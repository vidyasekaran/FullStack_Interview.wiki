Java Program to Check if two Arrays are Equal or not

https://www.geeksforgeeks.org/java-program-to-check-if-two-arrays-are-equal-or-not/


Java Program to Count the Number of Lines, Words, Characters, and Paragraphs in a Text File

https://www.geeksforgeeks.org/java-program-to-count-the-number-of-lines-words-characters-and-paragraphs-in-a-text-file/?ref=lbp


Return multiple values in Java

https://www.geeksforgeeks.org/returning-multiple-values-in-java/?ref=lbp

Converting Double data to String data

String output = Double.toString(number);

String s1 = String.valueOf(a);

https://www.geeksforgeeks.org/java-program-to-convert-double-to-string/

Reverse a word 

https://www.geeksforgeeks.org/reverse-a-string-in-java/?ref=leftbar-rightbar


String input = "GeeksforGeeks";
 
// getBytes() method to convert string into bytes[].
    byte[] strAsByteArray = input.getBytes();
 
    byte[] result = new byte[strAsByteArray.length];
 
// Store result in reverse order into the result byte[]
    for (int i = 0; i < strAsByteArray.length; i++)
    result[i] = strAsByteArray[strAsByteArray.length - i - 1];
 
    System.out.println(new String(result));