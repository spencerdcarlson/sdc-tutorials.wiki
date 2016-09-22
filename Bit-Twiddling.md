## Bitwise AND Operator (&)
**Problem:** _Determine if a given number has a `1` bit or a `0` bit at a given bit position._

This is easily accomplished using the _bitwise AND_ operator (`&`) and a [power of two](https://en.wikipedia.org/wiki/Power_of_two). A _power of two_ is any 2<sup>n</sup> number where _n_ can only be positive integers (2<sup>1</sup> = **2**, 2<sup>2</sup> = **4**, 2<sup>3</sup> = **8**, etc). Power of two numbers are useful because, they contain only a single `1` bit. To solve our problem we need to know which hexadecimal number will work for the bit position we are looking for.

## Hexedcimal 
| bits pos  | Dec   | Hex   | binary	         |
|-----------|-------|-------|--------------------|
| 1  	    |     1 | 0x01  | 0000 0000 000**1** |
| 2  	    |     2 | 0x02  | 0000 0000 00**1**0 |
| 3  	    |     4 | 0x04  | 0000 0000 0**1**00 |
| 4  	    |     8 | 0x08  | 0000 0000 **1**000 |
| 5  	    |    16 | 0x10  | 0000 000**1** 0000 |
| 6  	    |    32 | 0x20  | 0000 00**1**0 0000 |
| 7  	    |    64 | 0x40  | 0000 0**1**00 0000 |
| 8  	    |   128 | 0x80  | 0000 **1**000 0000 |
| 9  	    |   256 | 0x100 | 000**1** 0000 0000 |


Lets assume we are solving for the 4th bit position (`0x08`). What happens when we _bitwise AND_ (`&`) `0x08` to other number? Lets try a few different ones (0, 2, 8, 10, 17, 25). 

To _bitwise AND_ two numbers you compare the bits at the same position, if and only if both bits are `1s` then the resulting bit is also a `1`, otherwise the result is a `0`.

    0000 (0)    0010 (2)    1000 (8)    1010 (10)   0001 0001 (17)   0001 1001 (25)  | (dec)
    1000 (0x8)  1000 (0x8)  1000 (0x8)  1000 (0x8)  0000 1000 (0x8)  0000 1000 (0x8) | (hex)
    ----------  ----------  ----------  ----------  ---------------  --------------- | -----
    0000 (0)    0000 (0)    1000 (8)    1000 (8)    0000 0000 (0)    0000 1000 (8)   | (dec)

_NOTE: Starting from the top row to the bottom, the parenthesis show the binary number in base 10, Hex, and base 10. (see the far right column above)_

From the above examples we can see that when you _bitwise AND_ (`&`) any given number to `0x08` the result will either be `0` or `8`. If the given number has a `1` bit in the 4th bit position (`1000`) then the result will be 8 otherwise the result is 0. To find out if a number has a `1` bit in the x position, simply _bitwise AND_ the number with the correct hex value from the table.

Reading the bit value at a given bit position of a number is commonly used in programs that store _yes_ or _no_ information in each bit of a number. A good example is the _mode_ parameter in the `$ chmod` command which controls a users' permissions for a file. Here is a quick reminder of how setting permissions on a file in Unix works. Each permission type is assigned a number:

* read (r) = 4
* write (w) = 2 
* executable (x) = 1

To specify the permissions for a user, you add the numbers corresponding to each permission type. Here are all the possible combinations:

* r+w = 6 
* w+x = 3 
* r+x = 5 
* r+w+x = 7

The mode parameter consist of four digits where each digit is a summation of the permission types (_0644_ or _0777_). The last three digits of the mode parameter designate the permissions for User (u), Group (g), and All (o or a) respectively. Run the following command (really, run it!) to create a new file with 0644 permissions then set the permissions to `r+w+x (0777)` for the User, Group, and All:

    $ touch newfile.txt && ls -ltr | grep newfile \
    && chmod 0777 newfile.txt && \
    ls -ltr | grep newfile && rm newfile.txt 

_NOTE: The above command creates an empty file (newfile.txt) with 0644 permissions, changes the file's permissions to 0777, and then deletes the file. Notice how 0777 is passed to the chmod command as the mode parameter._

Storing multiple _yes and no_ information each one of these digits is possible because the information is stored at the bit level. 1, 2, and 4 are _powers of two_ and each only have one `1` bit in a unique location. This ensures that when the _bitwise AND_ operation is performed the bits contextual meaning stays true.

     100 | 4 | read
     010 | 2 | write
     001 | 1 | exe
    --------------
     111 | 7 | read + write + exe

To interpret the _mode_ parameter, the `chmod` program only needs to know the values of the bits in the 1st, 2nd, and 3rd positions.

## Read File Permissions with the Bitwise _AND_ (&) 

    #include <stdio.h>
    int main(){
      int mode = 7; // try 6 (r+w), 3 (w+x), and 5 (r+x)
      int r = !!(mode & 0x04);
      int w = !!(mode & 0x02);
      int x = !!(mode & 0x01);

      if(r)
        printf("r = %d\n", r);
      if(w)
        printf("w = %d\n", w);
      if(x)
        printf("e = %d\n", e);
    }

Save the above code to a file called `perm.c` and run `$ sudo gcc perm.c -o perm && ./perm` in a bash shell to compile and run file.

##Links
* [Using bit operators by Carl Burch, Hendrix College](http://www.toves.org/books/bitops/)
* [Unix operating system definition - IEEE Std 1003.1, 2004 Edition](http://pubs.opengroup.org/onlinepubs/009695399/toc.htm) - See the file `stat` command and \<sys/stat.h\> file
* [Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
* [Bit Twiddling - Real World Uses](http://stackoverflow.com/a/2097062/1481755)
* [C tricks](http://www.catch22.net/tuts/c-c-tricks)
* [C Operator Precedence](http://en.cppreference.com/w/c/language/operator_precedence)