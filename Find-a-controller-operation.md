Use these commands with an installed copy of NAIM CLI. They read the operation list and its description from the program.

1. Check your CLI version and open the command help.

```bash
naim-cli --version
naim-cli --help
```

2. List the operations in the `planes` module.

```bash
naim-cli op list --module planes
```

3. Show the input for the operation that lists planes.

```bash
naim-cli op describe planes.list
naim-cli op describe planes.list --output json
```

Use the JSON output when another program must read the operation schema. See the [CLI tests](https://github.com/Chainzano/naim-cli/blob/main/src/cli_app_tests.cpp) for more examples.
