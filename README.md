# async-listen

Promisify `server.listen` for your HTTP/HTTPS/TCP server.

## Install

```sh
npm install async-listen
```

## Usage

```typescript
import { listen } from 'async-listen';
import { createServer } from 'http';

async function main() {
	const port = 3000;
	const server = createServer();
	const address = await listen(server, port, '127.0.0.1');
	console.log(address); // => URL('http://127.0.0.1:3000')
}

main().catch(console.error);
```

Use the named `listen` import when running native Node.js ES modules, including
TypeScript projects using `module: "nodenext"`. The package is CommonJS, so in
native ES modules a default import refers to the entire exports object rather
than the `listen` function.
