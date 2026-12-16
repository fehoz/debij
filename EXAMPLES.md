# debij examples

Worked examples for debij: each one shows a small input with a etag weak scan problem and the exact report it produces.

## Example 1

```
$ debij sample1.txt
debij: request 1: ok (etag weak scan)
```

Exit status: 0.

## Example 2

```
$ debij sample2.txt
debij: request 2: ok (etag weak scan)
```

Exit status: 0.

## Example 3

```
$ debij sample3.txt
debij: request 3: warn (etag weak scan)
```

Exit status: 1.

