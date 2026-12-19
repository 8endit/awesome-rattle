# Contributing

Thank you for helping. This list is small on purpose: it should be the shortest path to things that are worth a reader's time, not an index of every repository with "rattle" in its name.

## What gets listed

An entry must meet all of these.

- **It exists today.** The link opens, and the thing it describes is there. Roadmaps, design documents and empty repositories are not listed, however promising.
- **It is about Rattle or AnTT.** The language, the proof assistant, the x86 model, or work built with them.
- **It says honestly where it stands.** A project's README must state whether it has been built by Rattle's compiler, and whether that build was proved. "Verified" with no account of what was verified is not enough.
- **It is not only a prebuilt toolchain.** Rattle's compiler is part of what a reader trusts, and upstream warns that a check does not defend against hostile build files or forged caches. Build recipes are welcome. Repositories whose purpose is to distribute compiler binaries or proof caches are not.
- **It is not a bare fork.** A fork is listed when it adds something a reader can name, such as a new backend.

Things that are fine: early work, small work, work written by an AI model, work in any human language, and work that builds without proofs, as long as the description says so.

## How to write an entry

```markdown
- [Name](https://example.com) - What it is and what state it is in.
```

- Describe what the page contains now, in one or two sentences, starting with a capital letter and ending with a period.
- State the status in plain words when it matters: "proved", "builds without proofs", "not yet built by Rattle".
- Leave out praise. No "blazing fast", no "the first", no star counts.
- Do not copy the project's tagline. Say what a reader will find.
- Link the rendered site when there is one, and add the source as `([source](...))`.
- Add the entry at the end of the section it belongs to. Propose a new section only when three entries would go in it.

## Before you open a pull request

- Open every link you add.
- For a project, read enough of the README to confirm the status you wrote. Reproducing its claims is not required, and the list says as much at the top.
- One pull request per entry, so each can be discussed on its own.
- If you list your own project, say so in the pull request.

## Removing and correcting entries

Rattle is days old and most projects here will change quickly. Open an issue or a pull request when an entry is wrong, a status has moved, a link is dead, or a repository has turned out to be empty. Corrections are as welcome as additions.

When you recheck the whole list, update the "last checked" date at the top of the README.
