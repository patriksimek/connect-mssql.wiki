**Contributions are very welcome!** I will happily accept your pull request if it:

- has tests
- looks reasonable
- does not break backwards compatibility

## Compiling

To compile coffee sources, use:

```
npm run-script compile
```

## Testing

First create configuration file `test/.mssql.json` with this content:

```json
{
	"user": "...",
	"password": "...",
	"server": "localhost",
	"database": "master"
}
```

To run integration tests, use:

```shell
npm run-script test-integration
```