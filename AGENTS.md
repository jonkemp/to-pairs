# Working on to-pairs

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

The function turns Object.keys output into key/value pairs in enumeration order. Include integer-like keys in ordering tests and check that inherited and non-enumerable properties are excluded.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Mocha.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.
