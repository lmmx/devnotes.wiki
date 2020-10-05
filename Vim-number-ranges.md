Number ranges can be inserted with `put` ([via](https://vim.fandom.com/wiki/Making_a_list_of_numbers))

```sh
:put =range(11,15)
```

A specific line can be specified by `call`ing the `append` function:

```sh
:call append(123, range(11,15))
```

It’s probably possible to append a range of numbers to the end of pre-existing lines using regular expressions or a `let` incrementing command, but more complex