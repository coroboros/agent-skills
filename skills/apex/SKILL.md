---
name: apex
description: Carries a substantial change to code, documents or data from request to proven result in one run. Maps what already exists, makes the smallest complete change, proves each requirement and reports plainly. Use when a change spans related files and must end with every requirement checked.
disable-model-invocation: true
argument-hint: "<task, or the path of a spec to implement>"
license: MIT
metadata:
  author: coroboros
  sources: "github.com/Melvynx/aiblueprint"
---

# Apex

Carry the request to a finished, proven change in this run. Where it leaves a choice open, take the option a careful maintainer of this project would take, record it as an assumption and keep going. Ask before an action that cannot be undone or a decision that belongs to the user, after finishing the rest of the work.

## 1. Map what exists

Before designing the change, read:

- the code that owns the behavior, its callers and its tests;
- every other place that computes, shows or documents the same value or procedure;
- the helpers, types and conventions the change can reuse;
- the rules the project writes down: README, docs, comments, configuration;
- the data the change will meet, missing, empty and boundary values included;
- the working tree's starting state (`git status`): the user's own changes, staged ones included, stay as they are and out of any commit you make.

Done when you can list each requirement, each place that must change and each existing piece you will reuse.

## 2. Make the smallest complete change

For new or changed behavior, write the test first and watch it fail, then write the code. Reuse before you write: an existing helper, then the standard library or framework, then an installed dependency, new code last. Give each rule, value and procedure one owner and make every other place use it or point to it. Change only what the request needs: problems you did not cause stay as they are and go in the report.

Done when every requirement holds in every place step 1 found.

## 3. Prove it

- Run the project's tests and checks. Fix the failures you caused; leave the baseline failures, those present before your change, and name them.
- Check each requirement against the final diff rather than your plan.
- Check everything that points at what you changed: callers, imports, links and anchors.

Done when each requirement has evidence: a command and its result, or the line of the diff that meets it.

## 4. Report plainly

Write in the language of the request. Lead with the outcome, then each check with its command and result, the assumptions you made, and what is left undone or unverified, with what you recommend.
