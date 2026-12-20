# 42 Piscine · C and shell

My exercise archive from the 42 Piscine. Each folder groups small exercises by topic. The C functions are designed to be compiled separately.

| Module | Topics | Example |
| --- | --- | --- |
| [Shell 00](shell00/) · [01](shell01/) | Files, permissions and scripts | [Count files](shell01/ex04/count_files.sh) |
| [C 00](c00/) | Character output and combinations | [Print a number](c00/ex07/ft_putnbr.c) |
| [C 01](c01/) | Pointers and arrays | [Sort integers](c01/ex08/ft_sort_int_tab.c) |
| [C 02](c02/) · [03](c03/) | String operations | [Find a substring](c03/ex04/ft_strstr.c) |
| [C 04](c04/) | Conversion and output | [Parse an integer](c04/ex03/ft_atoi.c) |
| [C 05](c05/) | Recursion and number theory | [Test for primes](c05/ex06/ft_is_prime.c) |

## Compile one exercise

```sh
cc -Wall -Wextra -Werror -c c01/ex02/ft_swap.c -o ft_swap.o
```

Link the object with a small test program that calls `ft_swap` with two integer addresses.
