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

    0000 (0)    0010 (2)    1000 (8)    1010 (10)   0001 0001 (17)   0001 1001 (25)  | (dec)
    1000 (0x8)  1000 (0x8)  1000 (0x8)  1000 (0x8)  0000 1000 (0x8)  0000 1000 (0x8) | (hex)
    ----------  ----------  ----------  ----------  ---------------  --------------- | -----
    0000 (0)    0000 (0)    1000 (8)    1000 (8)    0000 0000 (0)    0000 1000 (8)   | (dec)

_Note: Starting from the top row to the bottom, the parenthesis show the binary number in base 10, Hex, and base 10. (see the far right column above)_

From the above examples we can see that when you _bitwise and_ (`&`) any given number to `0x08` the result will either be `0` or `8`. If the given number has a `1` bit in the 4th bit position (`1000`) then the result will be 8 otherwise the result is 0. To find out if a number has a `1` bit in the x position, simply _bitwise and_ the number with the correct hex value from the table.

This is commonly used when programs use integers to store _yes_ or _no_ information based on bits. A good example is the _mode_ parameter in the `$ chmod` command which controls a users' permissions for a file. Here is a quick reminder of how setting permissions on a file in Unix works. Each permission type is assigned a number.

* read (r) = 4
* write (w) = 2 
* executable (e) = 1

To specify the permissions for a user, you add the corisponding numbers each permission type. Which gives you these possible combinations

* r+w = 6 
* w+e = 3 
* r+e = 5 
* r+w+e = 7

The mode parameter is four numbers, where the last three digits determine the permissions for User (u), Group (g), and All (o or a). Run the following command to create a new file and set the permissions to `r+w+e (0777)` for the User, Group, and All:

    $ touch newfile.txt && ls -ltr | grep newfile && chmod 0777 newfile.txt && ls -ltr | grep newfile # create a file with 0666 permissions and change it to 077

This is possible because the information is stored at the bit level and 4, 2, and 1 each only have one `1` bit in distinct locations. This ensures that when addition is performed the bits contextual meaning stays true.

     100 | 4 | read
     010 | 2 | write
     001 | 1 | exe
    --------------
     111 | 7 | read + write + exe

To interpret the _mode_ parameter, the `chmod` program only needs to know the values of the bits in the 1st, 2nd, and 3rd positions.

    #include <stdio.h>
    int main(){
      int mode = 7; // try 6 (r+w), 3 (w+e), and 5 (r+e)
      int r = !!(mode & 0x04);
      int w = !!(mode & 0x02);
      int e = !!(mode & 0x01);

      if(r)
        printf("r = %d\n", r);
      if(w)
        printf("w = %d\n", w);
      if(e)
        printf("e = %d\n", e);
    }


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