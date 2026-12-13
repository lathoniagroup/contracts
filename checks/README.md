# checks/

Each file here is an executable script named after a Lathonia check (for example `simulation` for
`lathonia/simulation`). CI runs the scripts the gate needs for a pull request. A missing script fails
the check on purpose, so nothing passes by default.
