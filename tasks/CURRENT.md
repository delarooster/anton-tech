# anton-tech :: CURRENT

State, not narrative. Updated in each branch's closeout commit, never by an uncommitted edit
in the main checkout.

## Now

- [ ] Nothing in flight.

## Waiting on the operator

- None.

## Next

- Groom the first stories into `tasks/stories/2_ready/`.
- File a B|Site story: pin `github.com/imfing/hextra` in `go.mod`/`go.sum`. With no `require`
  (removed in e03c82f), every `hugo` build writes the newest hextra version and dirties the
  tree. Category: dependencies.
- File a B|Site story: a pull-request build check running the Test command, so a clean
  verdict has CI behind it. Category: deploy/CI (human-only).
