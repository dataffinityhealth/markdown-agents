For a given ticket {ticket_id}, you will do the following:

1. Check the current branch (starting branch)
2. If we are on a branch that is the {ticket_id}, then continue
3. If not, then create a new branch {ticket_id} and switch to it

Next, you will go through the following plan, passing in the {ticket_id} to each agent as you call it.  Before calling each agent, use bash to print the current time in format "YYYY-MM-DD HH:MM:SS."

**Important**:  If the file ```.claude/workplans/{ticket_id}/documents/initial_workplan.md``` already exists, then skip step 1 and immediately move onto step 2 (tdd-workplan-executor).
 

## Step 1 - Analysis 
call the ```atlassian-ticket-analyzer``` agent with the {ticket_id}

**Important**:  If the file with the format ```.claude/workplans/{ticket_id}/documents/status_report_short_{version}.txt``` exists and the contents are COMPLETE, then go directly to the test-suite-runner (look for all files that match ```.claude/workplans/{ticket_id}/documents/status_report_short_*```)
If there exists one or more files with the format ```.claude/workplans/{ticket_id}/documents/status_report_short_{version}.txt```, then look at the one with the highest {version}, and check the contents.  If the contents are COMPLETE, then skip to step 4.  Otherwise proceed to step 2.

## Step 2 - Execution
Call the ```tdd-workplan-executor``` agent with the {ticket_id}.

## Step 3 - Ticket Validation
Call the ```ticket-validation-inspector``` agent with the {ticket_id}.

After the ticket-validation-inspector has completed, you will check the status of the ticket by reading the
latest `.claude/workplans/{ticket_id}/documents/status_report_short_[version].txt` file.

If status is INCOMPLETE: Execute the following workflow in order:
Go back to step 2 (Execution) and loop through again.

Continue doing this if necessary until the status is COMPLETE, or the status is INCOMPLETE and the version is >= 5.
If the status is INCOMPLETE and the version is >= 5, then you will: 
    - commit your code with the the message: ```[ticket_id]: Ticket is incomplete after 5 iterations, exiting.```
    - exit this entire process

If it is COMPLETE, then move onto the next steps:

## Step 4 - Test Suite Execution
Call the ```test-suite-runner``` agent with the {ticket_id}.

Once this is done, look at the `.claude/workplans/{ticket_id}/documents/test_report_[version].txt` file for the latest version.  
If it is empty, then you may skip step 5 (test-failure-resolver) and move directly to the Post Test Passing section.

If it is not empty, then move onto step 5 (test-failure-resolver).  

## Step 5 - Test Failure Resolution (Only if there are persistently failing tests)
Call the ```test-failure-resolver``` agent with the {ticket_id}.

Once the test-failure-resolver has completed, then move back to step 4 (Test Suite Execution) and loop through again.

**Important** If you have looped through steps 4 & 5 more than 5 times (i.e. the version of the `.claude/workplans/{ticket_id}/documents/test_report_[version].txt` file is >= 5), then you will commit your
code with the message format: ```[ticket_id]: Tests failed after implementation```, and you will exit.  

## Post Test Passing
Once all tests have passed, commit your code with the message format: ```[ticket_id]: Tests passed after implementation```.

Then, continue, calling the agents below:

## Step 6 - Test Suite Consolidation
Call the ```test-suite-consolidator``` agent with the {ticket_id}.

Once the test-suite-consolidator has concluded, then commit your code with the message format: ```[ticket_id]: Implementation complete - [description of work]```, and exit.
