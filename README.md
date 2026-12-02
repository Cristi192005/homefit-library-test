# homefit-library-test

[![Tests](https://github.com/Cristi192005/homefit-library-test/actions/workflows/test.yml/badge.svg)](https://github.com/Cristi192005/homefit-library-test/actions/workflows/test.yml)
[![Coverage Status](https://coveralls.io/repos/github/Cristi192005/homefit-library-test/badge.svg?branch=main)](https://coveralls.io/github/Cristi192005/homefit-library-test?branch=main)

Unit tests for the 10 most critical functions of a JavaScript utility library, chosen for the HomeFit home workout app.

## Tested functions

| Priority | Function | File |
|---|---|---|
| Must | flattenOneLevel | src/arrays/transformArrayUtils.js |
| Must | filter | src/collections/groupCollectionUtils.js |
| Must | groupBy | src/collections/groupCollectionUtils.js |
| Must | clamp | src/logic/rangeUtils.js |
| Must | contains | src/arrays/searchArrayUtils.js |
| Should | removeDuplicates | src/arrays/filterArrayUtils.js |
| Should | multiply | src/math/basicMathUtils.js |
| Should | isEmpty | src/arrays/basicArrayUtils.js |
| Should | roundTo | src/math/roundingUtils.js |
| Should | lowercase | src/strings/caseUtils.js |

Bugs found by the tests are listed in [Issues](https://github.com/Cristi192005/homefit-library-test/issues).

## Running the tests

```bash
npm install
npm test           # run the unit tests
npm run coverage   # run the tests and create a coverage report
```

Tests run automatically on every push with GitHub Actions, and the coverage is sent to Coveralls.

## Tools

- [Mocha](https://mochajs.org/) – test runner
- [Chai](https://www.chaijs.com/) – assertions
- [c8](https://github.com/bcoe/c8) – code coverage

## License

The library in `src/` is © Petri Rantanen, licensed under the Apache License 2.0 (see [LICENSE](LICENSE)).