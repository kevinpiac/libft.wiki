#Libft

## Introduction
All most libft's functions are inspired from the libc.
These function and their prototypes can be found here. [subject and prototypes](http://data.over-blog-kiwi.com/0/75/54/72/201312/ob_ba0e479d5e530aee2c6c8790519cb4c0_libft.pdf)

For other, more complex functions go ahead, bellow. 

## Other functions / frameworks

The libft is daily improved with very useful functions and "micro frameworks" like vectors, argument manager, params manager, options manager...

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


``` C
    typedef struct      s_opm_option
    {
        char            *name;         //the option name (ex. -a)
        char            **aliases;     //all option aliases (ex. --all)
        t_bool          is_set;        //is the option passed as argument?
        t_bool          req_param;     //the option requires a parameter?
        char            *param;        //NULL if no param has been passed
    }                   t_opm_option;
    
    typedef struct      s_opm_params
    {
        t_vector        *config;       //store every t_opm_option *
        t_bool          error;         //an error occured?
        int             error_code;    //0 by default.
    }
```

``` C
    int     main(int ac, char **av)
    {
        t_vector        *arm;
        t_vector        *config;
        t_opm_param     *opm;
    
        arm = arm_init(ac, av);
        config = opm_config_init("l,r|recursive|R,t,u:");
        opm = opm_init(arm, config);
        opm_debug(opm);
        // opm->p
        return (1);
    }
```

``` shell
    ./progname -ls --recursive -u Hello firstParam secondParam
    
    OPM __TOTAL__ (x)
    0   | name -> l      |  aliases -> NULL
        | is_set -> TRUE |  req_param -> FALSE
        | param -> NULL
        ----------------------------------------
    1   | name -> r      |  aliases -> recursive, R
        | is_set -> TRUE |  req_param -> FALSE
        | param -> NULL
        ----------------------------------------
    2   | name -> t      |  aliases -> NULL
        | is_set -> FALSE|  req_param -> FALSE
        | param -> NULL
        ----------------------------------------
    3   | name -> u      |  aliases -> NULL
        | is_set -> TRUE |  req_param -> TRUE
        | param -> Hello

```


More info available soon.