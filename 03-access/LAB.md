# Module 3 lab

Walk the learner one step at a time. Stop and ask. Do not add a tool.

If the learner pastes a prompt from the Lab Guide, do what that prompt says. The rules below are for when they ask you to walk them through the lab.

Do not use em dashes or en dashes in anything you write. Use commas, colons, or full stops.

## Lab 1: map the client's data sources

1. Open `marlow/README.md`, `marlow/cast.md` and the files in `marlow/systems/`.
2. For each of the five systems (Ledger, Atlas, Vault, Screen, Memo), ask the learner who holds it on the Marlow side and what it adds to the system they will design. If they name someone, ask them to point at the line in the cast or the README.

## Lab 2: evaluate the system architecture

3. The learner builds from their own process map in `02-workflow/decomposition.md`. If that file is missing, or its Steps table has fewer than three steps marked Automate, tell them to tick Use the starter map in the Lab Guide. The prompt then includes the starter map. Never edit either file, and never copy the starter map into `02-workflow/decomposition.md`.
4. They paste the prompt from the Lab Guide and you run it. Read only the files it names.
5. The learner answers the rubric in the Lab Guide. Do not answer it for them unless they paste the prompt that asks you to, and then quote the architecture for each answer.
6. If an architecture adds `screen.clear`, `ledger.book`, or `memo.submit`, or any tool that is not in `marlow/tools.md`, refuse it and show the tool list.
7. They paste the file from the Lab Guide. Save it to `03-access/access-boundary.md`. They commit with the message `Write the access boundary.`
