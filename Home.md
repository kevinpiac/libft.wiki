#Libft

## Introduction
All most libft's functions are inspired from the libc.
These function and their prototypes can be found here. For other, more complex functions go ahead, bellow. 
[subject and prototypes](http://data.over-blog-kiwi.com/0/75/54/72/201312/ob_ba0e479d5e530aee2c6c8790519cb4c0_libft.pdf)
Other functions / frameworks

The libft is daily improved with very useful functions and "micro frameworks" like vectors, argument manager, params and options manager...

## ARM (Arguments Manager)
The Argument Manager will store every Argv passed to a program in a vector using the following structure for each argument.

``` C
    // concerns one argv
    struct          s_arm_argument
    {
        char        *type;      //supported types are: option, opt_alias, param and prog
        char        *name;
    }
```

### Example

In your main file you only have to init a new t_arm structure like:

``` C
    // main.c
    int     main(int ac, char **av)
    {
        t_vector   *arm;
        arm = arm_init(ac, av); //create a fresh structure containing all passed arguments
        arm_debug(arm);         //put the content to show the result
    }
```
Assuming the exec name is progname, we got:

``` shell
    ./progname -l -ab --hello firstParam secondParam
// printed result :
    ARM __total__ (6)
    0 | type -> prog      | name -> progname
    0 | type -> option    | name -> l
    1 | type -> option    | name -> a
    2 | type -> option    | name -> b
    3 | type -> opt_alias | name -> hello
    4 | type -> param     | name -> firstParam
    5 | type -> param     | name -> secondParam
```

## OPM (Program's Options Manager)

More info soon.