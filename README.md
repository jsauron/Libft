# Libft

My own C standard library, rewritten from scratch: the first project at 42 School and the base of all my later C projects ([FDF](https://github.com/jsauron/FDF), [Fract'ol](https://github.com/jsauron/Fractol), [wolf3d](https://github.com/jsauron/wolf3d), [doom](https://github.com/jsauron/doom)…).

## What's inside

- **libc functions**: `ft_memset`, `ft_memcpy`, `ft_strlen`, `ft_strdup`, `ft_atoi`…
- **String helpers**: `ft_strjoin`, `ft_strsplit`, `ft_strtrim`, `ft_itoa`…
- **Output**: `ft_putchar`, `ft_putstr`, `ft_putnbr` and their `_fd` versions
- **Linked lists**: `ft_lstnew`, `ft_lstadd`, `ft_lstiter`, `ft_lstmap`…

## Build

```sh
git clone https://github.com/jsauron/Libft.git
cd Libft
make        # builds libft.a
```

Then compile your program against it:

```sh
gcc main.c -I includes -L . -lft
```

## License

[MIT](LICENSE)

<p align="center"><a href="https://github.com/jsauron">Made with 🤍 by Jeanne Sauron</a></p>
