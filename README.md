# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm
## Name:Rithik M
## Register Number: 212225040342
## Date: 01-12-2026

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```

#include <stdio.h>

int power(int a, int b, int mod)
{
    int result = 1;

    for (int i = 0; i < b; i++)
    {
        result = (result * a) % mod;
    }

    return result;
}

int main()
{
    int p, g, a, b;
    int x, y, ka, kb;

    printf("Enter prime number (p): ");
    scanf("%d", &p);

    printf("Enter primitive root (g): ");
    scanf("%d", &g);

    printf("Enter private key of Alice: ");
    scanf("%d", &a);

    printf("Enter private key of Bob: ");
    scanf("%d", &b);

    x = power(g, a, p);
    y = power(g, b, p);

    printf("\nAlice's Public Key: %d", x);
    printf("\nBob's Public Key: %d", y);

    ka = power(y, a, p);
    kb = power(x, b, p);

    printf("\n\nAlice's Shared Key: %d", ka);
    printf("\nBob's Shared Key: %d", kb);

    if (ka == kb)
        printf("\n\nShared Secret Key Established Successfully!");
    else
        printf("\nKey Exchange Failed!");

    return 0;
}

```



## Output:
<img width="781" height="420" alt="Screenshot 2026-12-01 144419" src="https://github.com/user-attachments/assets/5eb0634c-e706-4a61-bee4-66b0a14cc79c" />




## Result:
  The program is executed successfully

