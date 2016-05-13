## VECTOR
Vector are very useful but don't exist in C programming contrary to C++.
A vector is an array (pointer of pointer) which can store an infinity of content just by resizing itself.

The vector structure is:

```C
typedef struct		s_vector
{
	void			**items;
	int				capacity;
	int				total;
}					t_vector;
```

To use vector you just have to create a new vector and then add the wanted content inside of it.
Because the 'items' array is a void**, you can store int, char * or even every structure or content in it.

Some example:

```
// in the main file:
int		main(void)
{
	t_vector	*my_vector;

	my_vector = vector_new(VECTOR_DEFAULT_CAPACITY);
	vector_add(my_vector, "line 1");
	vector_add(my_vector, "line 2");
	vector_addfront(my_vector, "line 0");
	vector_showall(my_vector);
	return (1);
}

// output will be:

line 0
line 1
line 2

```

More informations soon...