# Checklist

## Author PR Checklist
Items that the author of the PR is responsible for checking before submitted the PR.

### General:
- [ ] The commit message passes [all quality commit message standards](https://github.com/NCIOCPL/ncids/wiki/Creating-Quality-Commit-Messages).
- [ ] Each single commit closes exactly one ticket.
- [ ] I have reviewed the accepted criteria defined in the ticket and ensured the work has been completed.
- [ ] Things have not regressed on non new features.

### Accessibility: 
- [ ] WCAG 2.1 Level AA requirements have been met.

### Development:
- [ ] Any new or updated javascript code has appropriate unit test coverage.
- [ ] New or updated breakpoints regressions added
- [ ] Stories + regressions
- [ ] Breaking changes have been thoroughly documented.

## Product Reviewer PR Checklist
Items the product team is responsible for reviewing.

### General:
- [ ] There are no unexpected or unapproved regression image changes. 
### Accessibility: 
- [ ] AxeDev Tools: there are no new or outstanding accessibility issues introduced in this PR. (Specify)
- [ ] Lighthouse: scores have not noticeably decreased during this PR. (Specify)
- [ ] Wave: there are no new errors or contrast errors introduced in this PR. (Specify)

## Design Reviewer PR Checklist
Items the design team is responsible for reviewing.  

### General:
- [ ] New or updated features introduced in this PR are mobile-first.
- [ ] Breakpoint changes and regression images match those breakpoints ;D
- [ ] This PR has been tested in all supported browsers at all breakpoints.

## Developer Reviewer PR Checklist
Items the developer team is responsible for reviewing. 

### General:
- [ ] Code TODO
- [ ] Stories TODO
- [ ] Tests TODO

### Accessibility: 
- [ ] VoiceOver: Described content matches with what was expected. 
- [ ] Keyboard navigation: new or updated features and content are navigable via the keyboard.