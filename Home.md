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
        return (1);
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

The Program's Options Manager allows you to easily set an options configuration to any program.
Combined with the ARM (Argument Manager), it gives your a powerfull single line configuration code.


### Structure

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

### Example:

After initializing an ARM component, you only have to init an opm_config component and pass it to opm_init function. "Et voilà!". 

``` C
//main.c
    int     main(int ac, char **av)
    {
        t_vector        *arm;
        t_vector        *config;
        t_opm_param     *opm;
    
        arm = arm_init(ac, av);
        config = opm_config_init("l,r|recursive|R,t,u:"); //init your program config.
        opm = opm_init(arm, config);  //init opm component, merging ARM and OPM_CONFIG
        opm_debug(opm);               //allows you to print the magic ;)
        return (1);
    }
```

Check the result when calling the program using the above code :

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


### OPM_CONFIG.H

Your can add params to your opm_config_init function as a simple str. But a best pratice would be to create this config in an external file. This file is included in libft package and by the libft.h file.

The opm_config.h file add many required macro to make OPM works

``` C
#ifndef OPM_CONFIG_H
# define OPM_CONFIG_H
# define OPM_ERROR_MSG "add_your_custom_error_message_here"
# define OPM_PROGNAME "add_your_progname_here"
# define OPM_CONFIG "y|our|config,i,n,t|his|f,o:|rmat"
# define OPM_USAGE "[your_options_usage] [your_params_usage]"
#endif
```

### Required options and errors messages

By default, when an option is required (x:) the structure set a req_param to true. But for some reasons the parameter is not really required at this time. 

#### Make a option's param required
To make an option's param required you should add your custom behavior in your program.
You can for example do:
''' C

	if (opm_issetoption(opm->config, "o")) //check if user asks for -o option
	{
		if (!(opt_param = opm_findoption_param(opm->config, "o")))
			opm_error("-o (--only) option requires a parameter"); // throw a new exception here...
	}
'''


As you can see, there is an opm_error() function. This function will exist the program after displaying all the messages contained in the OPM_CONFIG.H file. Plus, if the error_description parameter is passed it will be printed too.

Result example: 

``` C
//file.c
	if (opm_issetoption(opm->config, "o")) //check if user asks for -o option
	{
		if (!(opt_param = opm_findoption_param(opm->config, "o")))
			opm_error("-o (--only) option requires a parameter"); // throw a new exception here...
	}

// output
OPM has detected an error in your request.
Error description: -o (--only) option requires a parameter
usage: ls [-1lraRtfo:c:] [files]

// considering the following opm_config.h file
#ifndef OPM_CONFIG_H
# define OPM_CONFIG_H
# define OPM_ERROR_MSG "OPM has detected an error in your request."
# define OPM_PROGNAME "ls"
# define OPM_CONFIG "\
1\
l|long,\
r|reverse,\
a|All|all,\
R|Recursive|recursive,\
t,\
f|no_sort,\
o:|only,\
c:|contains"
# define OPM_USAGE "[-1lraRtfo:c:] [files]"
#endif
```