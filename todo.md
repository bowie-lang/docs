## TODO

- [ ] STD Lib

- [ ] Package manager

  Bowie's own package manager.

  `bowie install github.com/bowie-lang/foobarbaz`
  - This will clone repository into `.bowie_packages` folder.
  - And will create a `bowie.lock` file
  - We probably will need a manifest file, like `bowie.json`

    ```json
    {
      "name": "bowie-rest-api",
      "version": "1.0.0",
      "dependencies": {
        "github.com/bowie-lang/http-utils": "e83c5163316f89bfbde7d9ab23ca2e25604af290",
        "github.com/onurravli/clickhouse-driver": "6f39d4ff6715973bbdf6510a69fccc46f9a746b9"
      }
    }
    ```
