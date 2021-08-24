# Makefile Overview

As your project grows compiling the sources can become very tiring, Makefiles are the solution to simplify this task. Makefile is a special file that contains a bunch of shell commands that help you build and manage your projects automatically.  

# Get Started  

* **[Simple Makefile](#)**  

## Syntax  

```mk
target: depedencies
	commands to make the target true
```

**target** - It's your goal, your goal can have whatever the name you want.  
**depedencies** - whatever you need to make your goal true ( = , not every goal need a dependency  
**commands** - commands shell that tells how to make your goal become true

## Running  

```mk
hello:
	echo "Hello o/"
```

<!--gif of hello to the user-->
![Hello](./imgs/a_hello.gif)  

Here my goal was give to you a hello and that no depends on anything.  

## Compiling objects file

Let's create some objects file from the [libft](https://github.com/LuigiEnzoFerrari/42School_Libft) project.  


```mk
objects: ft_isalpha.c ft_isdigit.c ft_strlen.c
	gcc -c ft_isalpha.c ft_isdigit.c ft_strlen.c
```  

**-c** - This flag creates a object file (.o) with the sources  
![Objects](./imgs/b_objects.gif)  

<!--gif about compiling *.c file into *.o-->

## Variables  

Let's organize the makefile and put all this files into a variables.  

```mk
CC= gcc
SRCS= ft_isalpha.c ft_isdigit.c ft_strlen.c

objs: $(SRCS)
	$(CC) -c $(SRCS)
```
So much better!  

## Libft.a  

Now that we have basics let's make a static library (.a) with the objects files.  

The syntax to make a **.a** is:
```sh
ar rcs <library-name> <objects>
```  

```mk
NAME= libft.a

CC= gcc
CFLAGS= -Wall -Werror -Wextra
SRCS= ft_isalpha.c ft_isdigit.c ft_strlen.c
OBJS= $(SRCS:.c=.o)

$(NAME): $(OBJS)
	ar rcs $(NAME) $(OBJS)

$(OBJS): $(SRCS)
	$(CC) -c $(SRCS)
```  

![Library](./imgs/c_library.gif)  

Here we:  
1 Put the final goal of our makefile into a variable **NAME** and use it as a rule to make the libft.a.  

2 We Add **OBJS= $(SRCS:.c=.o)**, that just means that **OBJS** is equal to **SRCS** variable but with **.o** instead.

3 We also put the objs rule as a dependency of **NAME** so before we make the **.a** file the makefile will execute the objs rule to create the objects file.  

## 42 Style  

Let's create a convention rules to make some shell commands and make our life a lot more easier.  

```mk
NAME= libft.a
CC= gcc
CFLAGS= -Wall -Werror -Wextra
AR= ar rcs

SRCS= ft_isalpha.c ft_isdigit.c ft_strlen.c
OBJS= $(SRCS:.c=.o)

all: $(NAME)

$(NAME): $(OBJS)
	$(AR) $(NAME) $(OBJS)

$(OBJS): $(SRCS)
	$(CC) -c $(SRCS)

clean:
	rm -rf $(OBJS)

fclean: clean
	rm -rf $(NAME)

re: fclean all

.PHONY: all clean fclean re
```  

<!--gif usinng others rules-->

![Rules](./imgs/d_rules.gif)  

Here we add other rules to clean the **.o** and **.a** files. 

Nice! Now we are really fk ready to code.

