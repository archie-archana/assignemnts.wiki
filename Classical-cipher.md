output:


Transposition cipher


![image](https://github.com/archie-archana/assignemnts/assets/140914702/b3230c7c-6a64-42ec-a827-720b3abc3bc9)

#include <stdio.h>
#include <string.h>

void transposeCipher(char text[], int key) {
    int len = strlen(text);
    char cipher[key][len / key];
    int k = 0;

    for (int i = 0; i < key; ++i) {
        for (int j = 0; j < len / key; ++j) {
            cipher[i][j] = text[k++];
        }
    }

    printf("Ciphered text: ");
    for (int i = 0; i < len / key; ++i) {
        for (int j = 0; j < key; ++j) {
            printf("%c", cipher[j][i]);
        }
    }
    printf("\n");
}

int main() {
    char text[100];
    int key;

    printf("Enter text: ");
    gets(text);

    printf("Enter key: ");
    scanf("%d", &key);

    transposeCipher(text, key);

    return 0;
}



HILL cipher output:

#include <stdio.h>
#include <string.h>

#define MOD 26

void hillCipher(char text[], int key[3][3]) {
    int len = strlen(text);
    int result[len];

    for (int i = 0; i < len; i += 3) {
        for (int j = 0; j < 3; j++) {
            result[i + j] = 0;
            for (int k = 0; k < 3; k++) {
                result[i + j] += key[j][k] * (text[i + k] - 'A');
            }
            result[i + j] %= MOD;
        }
    }

    for (int i = 0; i < len; ++i) {
        text[i] = 'A' + result[i];
    }
}

int main() {
    char text[100];
    int key[3][3];

    printf("Enter text (in uppercase): ");
    gets(text);

    printf("Enter the 3x3 key matrix (9 integers): ");
    for (int i = 0; i < 3; ++i) {
        for (int j = 0; j < 3; ++j) {
            scanf("%d", &key[i][j]);
        }
    }

    hillCipher(text, key);

    printf("Ciphered text: %s\n", text);

    return 0;
}


![image](https://github.com/archie-archana/assignemnts/assets/140914702/18f5fc00-90df-43ef-9903-40f4b0c85459)

VIGENERE CIPHER:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/a758c34f-ba71-4ff4-a53a-669ee1bdddf2)


package classicalciphers;

import java.util.Scanner;
public class vigenerecipher
{
    public static String encrypt(String text, final String key)
    {
        String res = "";
        text = text.toUpperCase();
        for (int i = 0, j = 0; i < text.length(); i++)
        {
            char c = text.charAt(i);
            if (c < 'A' || c > 'Z')
                continue;
            res += (char) ((c + key.charAt(j) - 2 * 'A') % 26 + 'A');
            j = ++j % key.length();
        }
        return res;
    }
 
    public static String decrypt(String text, final String key)
    {
        String res = "";
        text = text.toUpperCase();
        for (int i = 0, j = 0; i < text.length(); i++)
        {
            char c = text.charAt(i);
            if (c < 'A' || c > 'Z')
                continue;
            res += (char) ((c - key.charAt(j) + 26) % 26 + 'A');
            j = ++j % key.length();
        }
        return res;
    }
 
    public static void main(String[] args)
    {
    	Scanner sc=new Scanner(System.in);
        System.out.println("Enter the message:");
        
        String message = sc.nextLine();
        System.out.println("Enter the key:");
        String key =sc.nextLine();
        
        String encryptedMsg = encrypt(message, key);
        System.out.println("String: " + message);
        System.out.println("Encrypted message: " + encryptedMsg);
        System.out.println("Decrypted message: " + decrypt(encryptedMsg, key));
        sc.close();
    }
}



CEASAR CIPHER
![image](https://github.com/archie-archana/assignemnts/assets/140914702/5432ebf9-9aa5-4e90-938c-2dc32c9a6d22)

package classicalciphers;

import java.util.Scanner;

public class ceasarcipher
{
    public static final String ALPHABET = "abcdefghijklmnopqrstuvwxyz";
 
    public static String encrypt(String plainText, int shiftKey)
    {
        plainText = plainText.toLowerCase();
        String cipherText = "";
        for (int i = 0; i < plainText.length(); i++)
        {
            int charPosition = ALPHABET.indexOf(plainText.charAt(i));
            int keyVal = (shiftKey + charPosition) % 26;
            char replaceVal = ALPHABET.charAt(keyVal);
            cipherText += replaceVal;
        }
        return cipherText;
    }
 
    public static String decrypt(String cipherText, int shiftKey)
    {
        cipherText = cipherText.toLowerCase();
        String plainText = "";
        for (int i = 0; i < cipherText.length(); i++)
        {
            int charPosition = ALPHABET.indexOf(cipherText.charAt(i));
            int keyVal = (charPosition - shiftKey) % 26;
            if (keyVal < 0)
            {
                keyVal = ALPHABET.length() + keyVal;
            }
            char replaceVal = ALPHABET.charAt(keyVal);
            plainText += replaceVal;
        }
        return plainText;
    }
 
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter the Message: ");
        String message = new String();
        message = sc.next();
        System.out.println("Cipher:"+encrypt(message, 3));
        System.out.println("Decrypted Message:"+decrypt(encrypt(message, 3), 3));
        sc.close();
    }
}


AFFINE CIPHER:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/fea23f35-d1e4-482d-8c6f-73b68da32789)

package practisequestions;

import java.util.Scanner;
public class affinecipher {
	static int a;
	static int b;
	
	public static String encryption(char[] message) {
		String c="";
		for(int i=0;i<message.length;i++)
		{
			if(message[i]!=' ')
			{
			c=c+(char)((((a * (message[i] - 'A')) + b) % 26) + 'A');
			}
			else {
				c+=message[i];
			}
		}
		return c;
	}
	
	 public static String decryption(String M)
	    {
	        String decrpt = "";
	        //int a = 3;
	        //int b = 6;
	        int a_inv = 0;
	        int flag = 0;
	        for (int i = 0; i < 26; i++)
	        {
	            flag = (a * i) % 26;
	            if (flag == 1)
	            {
	                a_inv = i;
	                //System.out.println(a+" "+b);
	            }
	        }
	        for (int i = 0; i < M.length(); i++)
	        {
	        	if(M.charAt(i)!=' ') {
	            decrpt = decrpt + (char) (((a_inv * ((M.charAt(i)+'A' - b)) % 26)) + 'A');
	        	}
	        	else {
	        		decrpt+=M.charAt(i);
	        	}
	        }
	        return decrpt;
	    }
	 
public static void main(String args[]) {
	Scanner sc=new Scanner(System.in);
	System.out.println("Enter the message: ");
    String message = sc.nextLine();
    System.out.println("Enter the keys:");
    a=sc.nextInt();
    b=sc.nextInt();
    String msg=encryption(message.toCharArray());
    System.out.println("Encrypted Message is : "+msg);
    System.out.print("Decrypted Message is :"+ decryption(msg));
}
}


COMBINING LFSR:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/9434c01a-516e-4088-bd0a-d0446ded24bd)

code:
#include <stdio.h>

#define LFSR_LENGTH 8

void combineLFSRs(unsigned char lfsr1[LFSR_LENGTH], unsigned char lfsr2[LFSR_LENGTH]) {

    for (int i = 0; i < LFSR_LENGTH; i++) {

        lfsr1[i] ^= lfsr2[I];

    }

}

int main() {
    unsigned char lfsr1[LFSR_LENGTH] = {1, 0, 1, 0, 0, 1, 1, 0}; // Example LFSR 1
    unsigned char lfsr2[LFSR_LENGTH] = {0, 1, 0, 1, 1, 0, 0, 1}; // Example LFSR 2

    printf("LFSR 1: ");
    for (int i = 0; i < LFSR_LENGTH; i++) {
        printf("%d ", lfsr1[i]);
    }
    printf("\n");

    printf("LFSR 2: ");
    for (int i = 0; i < LFSR_LENGTH; i++) {
        printf("%d ", lfsr2[i]);
    }
    printf("\n");

    combineLFSRs(lfsr1, lfsr2);

    printf("Combined LFSR: ");
    for (int i = 0; i < LFSR_LENGTH; i++) {
        printf("%d ", lfsr1[i]);
    }
    printf("\n");

    return 0;
}
