# Skill: AI and Automation

Load this skill when building features that integrate LLMs, build AI pipelines, automate workflows with AI, or work with embeddings and retrieval systems. This covers the practical engineering side, not the research side.

## Core Principles

### LLM Integration
- Treat LLM calls as unreliable external services. They can fail, return garbage, or take a long time. Design accordingly.
- Always set timeouts on LLM API calls. A hanging call should not hang your entire application.
- Implement retries with exponential backoff for transient failures (rate limits, server errors).
- Never put user secrets or PII directly into prompts unless the use case explicitly requires it and you have accounted for data handling.

### Prompt Design
- Be specific and direct. Tell the model exactly what format you want the output in.
- Use system messages to set behavior, user messages for the actual request.
- Provide examples (few-shot) when the output format is non-obvious.
- Constrain output format: "Respond with valid JSON matching this schema" is better than "give me the data."
- Test prompts with edge cases: empty input, very long input, adversarial input, input in unexpected languages.

### Chain and Pipeline Architecture
- Break complex tasks into discrete steps, each with a clear input and output.
- Validate the output of each step before feeding it to the next. Do not assume the LLM returned what you asked for.
- Make steps independently testable. You should be able to run step 3 with a hardcoded input without running steps 1 and 2.
- Log inputs and outputs at each step for debugging. AI pipelines are hard to debug without observability.

### Error Handling for AI Calls
- Parse and validate LLM output before using it. If you asked for JSON, parse it and check the schema.
- Have fallback behavior for when the LLM returns unparseable or wrong output. Retry once, then degrade gracefully.
- Distinguish between "the API is down" (retry) and "the model returned bad output" (may need prompt fix).
- Set a maximum retry count. Infinite retry loops on bad prompts will burn your budget.

## Common Patterns

### RAG (Retrieval-Augmented Generation)
- Chunk documents into pieces small enough to be relevant but large enough to contain context (500-1500 tokens is a common range).
- Overlap chunks by 10-20% to avoid losing context at boundaries.
- Retrieve more chunks than you need, then re-rank or filter before stuffing into the prompt.
- Always include source attribution in the response so the user can verify.
- Measure retrieval quality separately from generation quality. Bad retrieval means bad answers regardless of the model.

### Tool Use / Function Calling
- Define tools with clear, unambiguous descriptions. The model picks tools based on the description.
- Validate tool arguments before executing. The model may hallucinate parameter values.
- Implement tool execution timeouts. Do not let a rogue tool call run forever.
- Return tool results in a structured format the model can parse.

### Streaming
- Use streaming for user-facing responses to reduce perceived latency.
- Handle stream interruptions (network drops, user cancellation) gracefully.
- Buffer output if you need to validate or transform it before showing to the user.
- For programmatic use (not user-facing), batch mode is simpler and easier to debug.

### Batch Processing
- Process items in batches, not one at a time. Most APIs have batch or concurrent request options.
- Implement progress tracking for long-running batch jobs.
- Save intermediate results so you can resume if the job fails partway through.
- Set per-item and total-job budgets to avoid runaway costs.

## Cost and Token Awareness

- Track token usage per request. Log it. You cannot optimize what you do not measure.
- Use the cheapest model that gets the job done. Start with the fastest/cheapest and only upgrade if quality is insufficient.
- Cache identical or near-identical requests. Many applications send the same queries repeatedly.
- Trim context to what is actually needed. Sending your entire database as context is expensive and hurts quality.
- Set budget alerts. A bug in a loop can burn through hundreds of dollars in minutes.

## Quality Checklist

Before considering AI/automation work complete:

- [ ] LLM calls have timeouts and retry logic
- [ ] LLM output is validated/parsed before use
- [ ] Fallback behavior exists for bad or missing LLM output
- [ ] Prompts are tested with edge cases (empty, long, adversarial input)
- [ ] Token usage is logged
- [ ] Cost per operation is estimated and acceptable
- [ ] Pipeline steps are independently testable
- [ ] Sensitive data is not leaked into prompts or logs
- [ ] Streaming handles interruptions gracefully (if applicable)
- [ ] Batch jobs can resume from failure (if applicable)
