# n8n lab observations

Name:

Answer each question in a few sentences, under its heading. Paste a number or a short piece of output where it helps, but keep it short.

## Part 1 — Your first workflow

### 1. How many items came out of **Get cases**, and how many out of **Split into cases**? In your own words, what is an item?


### 2. Each case has a field named `expected`. What's in it? In Part 4 a model will read these cases. What would go wrong if it could read that field?


### 3. Look at the trigger list again (**+** at the top right of the canvas, then **Add another trigger**, then close it without adding one). Which trigger would Summit Ridge use if this ran for real, and what would have to exist for it to work?


## Part 2 — The rules, as boxes

### 4. What did you score with all six rules? Which cases are on the **false** output, and what do they have in common?


### 5. Open **Executions** at the top and find your last run. How long did it take? Your best Lab 1 run on the same 20 cases took a minute or two. Why the difference?


### 6. Every case in this set breaks at most one rule. Suppose an invoice arrived from an inactive vendor, for $4,000, with no PO. Which branch would it take? What in this workflow decides which reason wins, and where did that order come from?


### 7. Remove the "`recurring_contract_charge` is false" condition from `not_received` and run again. Which case breaks? Where in `policy.md` is the sentence that condition implements? Put it back.


### 8. Someone at Summit Ridge asks why invoice H-13 was held. How would you show them, using this workflow? Could you have done that with your Lab 1 prompt?


## Part 3 — One step that needs to read

### 9. What's your score now? How long did the run take, compared with the rules-only run?


### 10. How many of the 20 invoices did the model see? Summit Ridge handles about 5,000 invoices a month. Why does that number matter more than the model's speed?


### 11. What happened with thinking off? Does that match what you saw in Lab 1?


### 12. You could have skipped the model and added a rule: the note **contains** `bank`. It would have caught both cases. Write one note a vendor might send that this rule would miss, and one harmless note it would wrongly flag. Which approach would you ship?


### 13. One case is still wrong. Read it and the duplicate section of `policy.md`. Would you fix it with a rule or with a model step? Say why, then do it if you have time ([stretch](#stretch-get-to-20)).


## Part 4 — The same job as an agent

### 14. What did the agent score on the five cases, and how long did it take per case? What did the rules workflow score on those same five, and how long did they take?


### 15. In **Logs**, open one case. How many times was the model called? Did the agent use the calculator? Did it need to?


### 16. Look at a case the agent got wrong. Was the decision wrong, or was the answer in the wrong format? How would the rest of an automation cope with an answer in the wrong format?


### 17. Why did the prompt list the fields one by one, and not send the whole item?


### 18. Fill in the table for Summit Ridge's invoice triage:

| | Rules only | Rules + model step | Agent |
|---|---|---|---|
| Score | | | |
| Time for 20 invoices (estimate the agent's) | | | |
| Can you show why a decision was made? | | | |
| What happens when the policy changes? | | | |


### 19. **Last question.** In three or four sentences: when is a workflow the right design, when is an agent, and what does "use a model only for the step that needs one" mean? Use an example from today.


## Part 5 — Export, commit and push

### 20. What does the exported file say about your credential? If this had been an OpenAI key, would it be safe to commit this file? Why did n8n design it that way?
