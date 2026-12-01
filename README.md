# Build-a-Ticket-Triage-App-with-CCDV-F-Practice-Questions
A support analyst has twenty tickets to sort before lunch. Give her a small application that reads one ticket and proposes a queue. She needs to see the sentence that justifies the choice, and she needs to correct it before anything leaves her desk. That modest brief makes a working project for the Claude Certified Developer – Foundations (CCDV-F) exam.

As you move from one design decision to the next, use CertQueen [CCDV-F exam questions](https://www.certqueen.com/CCDV-P.html) to test whether you can recognize the same trade-off in an unfamiliar application. A developer who can explain why a queue needs an “unknown” value has learned something portable about integration.

## Match the build to the blueprint

| Domain | Weight | What to produce in the workshop |
|---|---:|---|
| Agents and Workflows | 14.7% | A diagram with an explicit stopping condition |
| Applications and Integration | 33.1% | A request, a validated response and a review screen |
| Claude Code | 3.1% | Project instructions and a repeatable development task |
| Eval, Testing, and Debugging | 2.6% | A failing fixture and a trace that explains it |
| Model Selection and Optimization | 16.8% | A comparison on identical tickets |
| Prompt and Context Engineering | 11.0% | Examples and a rule for insufficient evidence |
| Security and Safety | 8.1% | Read access limited to the current ticket |
| Tools and MCPs | 10.6% | A tool contract with an explicit failure outcome |

The July 2026 Foundations guide lists 53 questions in English, 120 minutes and a passing scaled score of 720 on a 100–1,000 scale. Single-answer and multiple-response items indicate how many options to select. Keep the largest block of project time for the API and application boundary.

## Define an answer the analyst can reject

Start with synthetic ticket text. Give the application two destination queues and a third value for cases that need review. Store a ticket identifier, the proposed queue and a short passage from the ticket. Keep the analyst's eventual decision in a separate field so an evaluation can distinguish a suggestion from an approved action.

Try a customer message that says “I received an invoice, but the trouble is that I cannot sign in to retrieve it.” A keyword match could send it to billing. Ask the reviewer to decide what the customer needs next. Record that decision before changing the prompt or comparing models.

## Trace one request from input to display

Sketch the program as a sequence of steps. Read the ticket, send a Messages API request, collect the response, validate the fields, then render the suggestion. At each step write down one way it can fail. JSON can parse successfully and still contain an unknown queue. A response can name an allowed queue and quote a sentence that occurs in a different ticket.

Use a synthetic ticket to trigger each validation check in isolation. The analyst should see a request for review when evidence is missing. On the development side, record the stage and the reason. A request identifier and a validation error can be sufficient for a test trace.

## Add a tool when the task needs one

Suppose an analyst needs to look up a queue description. Give the app a read-only lookup with a narrow input and a defined “no match” result. Explain who authorizes the lookup, who executes it and how the result returns to the model. If the assistant can finish after one lookup, draw that exit. Repeating an unsuccessful lookup should also have a clear end.

In Claude Code, keep the accepted queue identifiers and the instruction to run the fixture tests in versioned project notes. Work on a small change such as renaming a displayed queue while keeping its identifier stable. Review the diff and run the ambiguous-ticket example again.

## Record a decision someone else can reproduce

For one test ticket, keep the input, expected queue, quoted evidence and reviewer's reasoning on a single page. Ask another developer to implement the validation from that page alone. If their implementation accepts a quotation from an unrelated ticket, tighten the acceptance criterion. If it rejects a valid paraphrase, decide whether the reviewer needs an exact quotation or only a reference to the original message. Write the decision down before comparing scores. Otherwise two implementations can produce different results while both appear to follow the assignment.

## Compare two runs and defend your choice

Use the same held-out examples for both runs. Record correct routing, unsupported quotations, elapsed time and token use. If the cheaper run misses ambiguous requests, study those examples before deciding whether a different model, a clearer prompt or a better review path would help.

For a final rehearsal, close your notes and explain three decisions to another developer. Why can the app return “unknown”? Why does the lookup need so little access? What evidence would justify changing the model? Keep the smallest failing test alongside the project so you can demonstrate the engineering judgment behind the Foundations credential.
