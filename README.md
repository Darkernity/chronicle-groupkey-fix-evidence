# Chronicle group-key collision fix — evidence layer

Evidence for a finished fix for
[josedab/chronicle#122](https://github.com/josedab/chronicle/issues/122):
aggregation group keys collide when tag values contain `|` or `=`, silently
merging different series into one bucket.

The patch itself is the core deliverable and is handed over as a PR on the
maintainer's confirmation (terms in the issue comment). This repo holds the
reproducible evidence so the fix can be judged before anything is agreed.

## The bug, reproduced on the unmodified code

`BEFORE-COLLISION.txt` — a regression test run against the original code:

```
distinct tags map["a":"x|b=y" "b":"z"] and map["a":"x" "b":"y|b=z"]
produced the same key "a=x|b=y|b=z"   --- FAIL: TestGroupKeyCollision
```

Both tag sets land in one bucket (sum 30 instead of separate 10 and 20).

## After the fix

`AFTER-TESTS.txt` — the same test passes; the two sets keep separate buckets
and sums. Full `go test ./internal/query/...` passes and `go build ./...`
passes. The patch was also applied to a fresh copy of the original commit:
it applies cleanly, the changed files match the verified working copy
byte-for-byte, and a generated sweep of 24,336 tag groups produced unique
keys with exact round-trips.

## The fix in one paragraph

Escape `\`, `|` and `=` in keys and values when building the group key, and
parse respecting the escapes. Keys and values without delimiters keep the
exact legacy byte format, so existing stored keys are unaffected. The patch
touches two files: `internal/query/aggregation.go` (encoding, parsing, and
the `Finalize` ordering key, which used the same ambiguous string) and a new
`internal/query/groupkey_test.go`.

Independent review re-ran all of the above, including edge cases (trailing
backslash, empty value, `=` in a key, a value that is only `|`, unicode) —
all round-trip correctly; verdict PASS.

SHA-256 of the patch as verified:
`00d188aadf853ca34cbc059cffb6a6fc900052a551650664caf2402136d33f7d`
