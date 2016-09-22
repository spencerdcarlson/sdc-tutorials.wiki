Problem: Determine if a given number has a `1` bit or a `0` bit at the x bit position.

This is easily accomplished using the _bitwise and_ operator (`&`) and hexadecimal numbers that contain only a single `1` bit at the correct location. Here is a table of useful hex values:

## Hexedcimal 
| # of bits | Hex   | binary	         |
|-----------|-------|--------------------|
| 1  	    | 0x1   | 0000 0000 000**1** |
| 2  	    | 0x2   | 0000 0000 00**1**0 |
| 3  	    | 0x4   | 0000 0000 0**1**00 |
| 4  	    | 0x8   | 0000 0000 **1**000 |
| 5  	    | 0x10  | 0000 000**1** 0000 |
| 6  	    | 0x20  | 0000 00**1**0 0000 |
| 7  	    | 0x40  | 0000 0**1**00 0000 |
| 8  	    | 0x80  | 0000 **1**000 0000 |
| 9  	    | 0x100 | 000**1** 0000 0000 |

_Note: The decimal values in this table are 1, 2, 4, 8, 16, 32, 64, 128, 256_

What happens when we _bitwise add_ (`&`) these numbers to a given number? Lets try a few different numbers (0, 2, 8, 10, 17, 25) with `0x8`.

    0000 (0)    0010 (2)    1000 (8)    1010 (10)   0001 0001 (17)   0001 1001 (25)  | (decimal)
    1000 (0x8)  1000 (0x8)  1000 (0x8)  1000 (0x8)  0000 1000 (0x8)  0000 1000 (0x8) | (hex)
    ----------  ----------  ----------  ----------  ---------------  --------------- | ---------
    0000 (0)    0000 (0)    1000 (8)    1000 (8)    0000 0000 (0)    0000 1000 (8)   | (decimal)

_Starting from the top row to the bottom, the parenthesis show the binary number in base 10, Hex, and base 10. (see the far right column above)_

From the above examples we can see that when you _bitwise and_ (`&`) any given number to `0x08` the result will either be `0` or `8`. If the given number has a `1` bit in the 4th bit position (`1000`) then the result will be 8 otherwise the result is 0. To find out if a number has a `1` bit in the x position, simply _bitwise and_ the number with the correct hex value from the table.

Example program

    #include <stdio.h>
    #include <stdlib.h>
    #include <time.h>

    int get_rand(int limit);

    int main()
    {
        int hex = 0x8;
        int rand = get_rand(100);
        int has_1_bit = !!( rand & hex);
        if( has_1_bit )
        {
            printf("%d has a 1 bit in the 4th bit position\n", rand);
        }
        else
        {
            printf("%d does NOT have a 1 bit in the 4th bit position\n", rand);
        }
        return 0;
    }
    
    int get_rand(int limit)
    {
        time_t t;
        srand((unsigned) time(&t));
        return rand() % limit;
    }


Lets try an practical example. Is a random (rand) number 4 or more bits long?

