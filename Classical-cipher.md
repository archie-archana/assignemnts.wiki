output:


Transposition cipher


![image](https://github.com/archie-archana/assignemnts/assets/140914702/b3230c7c-6a64-42ec-a827-720b3abc3bc9)


HILL cipher output:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/18f5fc00-90df-43ef-9903-40f4b0c85459)

VIGENERE CIPHER:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/a758c34f-ba71-4ff4-a53a-669ee1bdddf2)

CEASAR CIPHER
![image](https://github.com/archie-archana/assignemnts/assets/140914702/5432ebf9-9aa5-4e90-938c-2dc32c9a6d22)

AFFINE CIPHER:

![image](https://github.com/archie-archana/assignemnts/assets/140914702/fea23f35-d1e4-482d-8c6f-73b68da32789)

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
