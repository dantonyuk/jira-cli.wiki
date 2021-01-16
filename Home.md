Frequent operations:

- [x] Create a subtask
- [ ] Parent issue
- [ ] Name
- [ ] Description
- [ ] Assignee (me)
- [x] Log time
- [ ] Description
- [x] Done
- [ ] Log time
- [ ] Comment
- [x] Change Status (In Progress / Review / In QA)
- [x] Write a comment
- [x] Read description
- [x] Read comments
- [x] Show subtasks
- [x] My open issues
- [ ] Summary
- [ ] Priority
- [ ] Sprint
  
* On adding a comment --open
* On adding a subtask --open
* Add --debug mode
* Save last comment/subtask/whatever

## Command Line

My open issues

```bash
> jira search 'assignee=currentUser() AND resolution = Unresolved order by updated DESC'
PROD-1234 P-1 18.4 Blahblahblah
```

Show an Issue

```bash
> jira issue|show PROD-1234
...
```

Log Work Time

```bash
> jira log PROD-1234 '3h 20m' 'assdadsd'
Time: 3h 20m
Description: assdadsd
```

Resolve an Issue

```bash
> jira done PROD-1234
Description:
```

Add a Comment to an Issue

```bash
> jira comment PROD-1234
[vim]
```

Display All Comments

```bash
> jira comments PROD-1234
...
```

Alias Management

```bash
> jira config alias
> jira alias mine
> jira alias mine "search 'assignee=currentUser() AND resolution = Unresolved order by updated DESC'"
```

## Alias management


## What about github?

`github pr` and select with fuzzy search all the reviewers and mark buttons. let's think later.


## Debug mode

`--debug` to see all requests and responses.