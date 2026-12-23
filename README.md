# Trust Surface Ratchet

Some security settings are lists: which permission modes exist, which fields get redacted. A routine edit can add an entry while every normal test still passes. This project pins each list in a test, so any change to it fails until someone updates the expected list on purpose.

## Quick start

Use Node.js 22 or 24. No package installation is required. From the clone root:

```sh
npm test
npm run check:lockdowns
```

See the [permission-mode example](examples/permission-modes/) and the canonical
[practice](practice.md) for adoption steps, review questions, and stopping
conditions.

## See it catch a change

Add `"admin"` to `PERMISSION_MODE_VALUES` in `examples/permission-modes/lib/permission-modes.mjs` and run `npm test`:

```text
AssertionError [ERR_ASSERTION]: PERMISSION_MODE_VALUES changed. If this change is intentional:
  1. Update EXPECTED in examples/permission-modes/tests/permission-modes.test.mjs.
  2. Update the threat-naming comment in examples/permission-modes/lib/permission-modes.mjs
```

Restore the file after you try this.

## What the gate checks

Within configured .mjs source roots and supported syntax, the gate:

- reports uncategorized frozen exports;
- reports stale, duplicate, or ambiguous manifest entries;
- rejects invalid, escaping, overlapping, or symlinked configured paths;
- checks that each registered export points to a readable test file naming
  the symbol and containing a deep-equality assertion.

Run the real tests. See [gate configuration, syntax, and optional strictPins mode](gate/README.md#strict-pins).

## Limits

This is a review aid. It makes list changes visible. A person still decides whether a change is safe. It is a reference pattern with a JavaScript example, tested in my own projects only.

Maintainers can change or override the checks. Approving a bad expected list moves the tripwire in the wrong direction.

The [guide](guide/README.md) contains a case study, two diagrams, and a fixture.

## License and participation

Code is [Apache-2.0](LICENSE); guide prose and diagrams are CC BY 4.0. See [NOTICE](NOTICE) and [guide/LICENSE](guide/LICENSE).

See [Security](SECURITY.md) for vulnerability reporting and [Contributing](CONTRIBUTING.md) for checks and contribution guidance.
