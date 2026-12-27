# Decision records

Each record states a decision, why it was needed, and what it rejected. To
change one, add a record that supersedes it. Undecided matters belong in
[open-questions.md](../open-questions.md).

A proposed record is a decision put forward and not made. The protocol
document and the implementation say nothing of it until it is accepted.

The records are the numbered files in this folder; there is no list to keep,
so two branches that each add a record do not conflict. To add one, take the
next number, name the file `NNNN-short-title.md`, and begin it with
`# NNNN. Title` and a `Status:` line. `make check` refuses a record without
them, and two records with one number. For every number and title:

```sh
grep -h '^# [0-9]' docs/decisions/0*.md
```
