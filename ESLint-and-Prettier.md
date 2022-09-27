## Purposes
Prettier, a code formatter, enforces consistent code style/format such as indentation, line length, sorting imports, etc...

ESLint, a linter, enforces coding practices and prevents common errors such as unused import/function, shadowed variables, unreachable or dead code

## How to use

3 of many ways to use this. I use second option but use whatever suits you.

1. Run as one time off
```bash
# if you have installed node locally
npm run format
npm run lint
# run in docker
docker-compose exec frontend npm run format
docker-compose exec frontend npm run lint
docker-compose exec backend npm run format
docker-compose exec backend npm run lint
```
2. Format and lint on save
- Install the recommended VSCode extensions
- Add the following setting into your VSCode setting json (⌘ Shift ⇧ -> Search for Settings json)
```json
	"editor.formatOnSave": true,
	"editor.codeActionsOnSave": {
		"source.fixAll.eslint": true
	},
	"[typescript]": {
		"editor.defaultFormatter": "esbenp.prettier-vscode"
	},
	"[vue]": {
		"editor.defaultFormatter": "esbenp.prettier-vscode"
	}
```
- Note: It only runs format and lint on save (⌘ S) not auto-save, for on auto-save consult Google as it requires more configuration
3. Set up a pre-commit hook that run ESLint and Prettier. Consult Google for this.

## Ignore
To ignore ESLint for 1 line code, put this comment before this line

```js
/* eslint-disable */
```

To ignore type error for 1 line code, put this comment before this line

```js
/* eslint-disable */
// @ts-ignore
```