# Use [commitizen](https://commitizen-tools.github.io/commitizen/) syntax for commits

No need to install the tool, just write commits with this syntax:

```
type(where): details
```
where
* `type` is one of _fix_ (fix to bug/something broken), _docs_ (readme, logging, code comments), _feat_ (something new), _tests_ ...
* `where` is where the code change applies, e.g. _summarizer_, _readme_, _orchestrator_, _utils_ etc
* details give a summary 

e.g. `fix(summarizer): fixed endless querying`, `feat(question): added ability to get paper title in input`, `docs(utils): added more logging`

# Branches

Prefix the branch name with issue number, e.g. `33-fix-summariser-querying`


# PR rules

* Squash commits before merging: so we have a shorter history and we know what went in, this is particularly useful for release notes
* Delete branch when you merge (unless there's a reason to keep it)

# Issue raising

* Follow the issue template
* Always attach a label
* Move it in the Kanban of the project (attach a status)
