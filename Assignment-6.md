The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.
The Rules.
* The main program loop should ask the user if they want to.
> 1. Encode a string

> 2. Decode a string

> Q. Quit

* If the user chooses anything other than 1, 2,or Q, they get an error and it tries again.
* If they want to encrypt a word or sentence, ask for the phrase and then ask for the # to shiftby, once you encrypt the string, output the result to the user.
* If they want to decrypt a word or sentence, ask for the string and the # of to shift by.  Then display the decrypted string to the user.
* Go back to the main menu until they select quit.

Here is the header of the program including the documentation which includes
* Error handling
* The algorithm
* General info

![Header](https://github.com/TemuulenMunhkjargal/CS101L/blob/d48c265a0363afa22742cbc25f211607bd3a4813/Assignment_6/Screenshots/Header.png)

The program starts out with importing string, and the function Encrypt(str, int) is included. The function will encrypt the user entered string by shifting their ascii code using the formula below.

![Code1](https://github.com/TemuulenMunhkjargal/CS101L/blob/d48c265a0363afa22742cbc25f211607bd3a4813/Assignment_6/Screenshots/Source-code1.png)

Here the functions Decrypt(str, int), Get_input() and Print_menu() are included.
Decrypt(str, int): Same as Encrypt() function except it shifts the ascii code with a negative value
Get_input(): Takes no parameters and only returns user input.
Print_menu(): Takes no parameters and only prints out.

![Code2](https://github.com/TemuulenMunhkjargal/CS101L/blob/d48c265a0363afa22742cbc25f211607bd3a4813/Assignment_6/Screenshots/Source-code2.png)

Here is the main() function which is the bulk of our program. It runs in a while loop and initailizes every other function that was created before. In the bottom our entire program is written which is just a call to the main() function.

![Code3](https://github.com/TemuulenMunhkjargal/CS101L/blob/d48c265a0363afa22742cbc25f211607bd3a4813/Assignment_6/Screenshots/Source-code3.png)

This is the output with every option and the error handling shown

![Output](https://github.com/TemuulenMunhkjargal/CS101L/blob/d48c265a0363afa22742cbc25f211607bd3a4813/Assignment_6/Screenshots/Output.png)