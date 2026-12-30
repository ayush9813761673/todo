# todo

A small to-do list for the terminal, written in [Blood](https://github.com/anomalyco/blood) 0.0.28.

```sh
blood test                 # run the tests
blood build -o todo        # build the program

./todo add buy milk
./todo list                # -a also shows finished items
./todo done 1              # or: undo 1, rm 1
./todo clear               # remove finished items
```

The list is kept in `~/.todo.json`. Use `--file PATH` (before the command) or `TODO_FILE` for another one.

## License

[MIT](LICENSE)
