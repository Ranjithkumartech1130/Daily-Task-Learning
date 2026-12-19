# LLM Tool Calling (Function Calling) and the Agent Loop

**Date:** 2026-12-19 · **Category:** AI

## What it is
Tool calling lets a language model ask your program to run a function. You describe
the available tools (name, purpose, JSON Schema for the arguments). Instead of only
replying with text, the model can reply with a structured request such as
`{"name": "get_weather", "arguments": {"city": "Chennai"}}`. **Your code** runs the
function and sends the result back; the model then uses it to write the answer.

## Why it matters
A model alone can't see live data, do exact maths reliably, or take actions. Tools
connect it to databases, APIs, calculators and search. Almost every "AI agent" is a
loop around this one mechanism, so understanding it makes agent frameworks much less
magical.

## How it works
1. Send the user message plus the tool definitions.
2. The model either answers in text (done) or returns one or more tool calls.
3. Your code validates the arguments, runs the matching function, and appends the
   result to the conversation (linked to the call's id).
4. Send the updated conversation back. Repeat until the model answers in text, or
   until a maximum number of steps is reached.

## Key points
- The model never executes anything. It only proposes; your code decides.
- Write clear tool descriptions: the model picks tools from the description text.
- Validate arguments before running a tool. Models can produce wrong types or
  values that don't exist.
- Return errors as tool results ("city not found") instead of crashing, so the model
  can recover or ask the user.
- Always cap the loop (e.g. 5–10 steps) to avoid runaway cost.
- Ask a human to confirm risky actions (sending email, payments, deletes).
- Tool results are untrusted text: a web page can contain instructions that try to
  hijack the model (prompt injection). Never give tools more power than needed.

## Example: the loop, with a fake model
Real providers differ in their exact request format, but the loop is the same. Here a
scripted stand-in plays the model so the code runs offline:
```python
import json

TOOLS = {
    "get_exchange_rate": {
        "description": "Get the rate to convert 1 unit of `base` into `quote`.",
        "parameters": {"type": "object",
                       "properties": {"base": {"type": "string"}, "quote": {"type": "string"}},
                       "required": ["base", "quote"]},
    }
}
RATES = {("USD", "INR"): 84.0}   # demo data, not a live rate

def get_exchange_rate(base, quote):
    rate = RATES.get((base.upper(), quote.upper()))
    return {"rate": rate} if rate else {"error": f"no rate for {base}->{quote}"}

def fake_model(messages, tools):
    """Stand-in for an LLM API call: first asks for a tool, then answers."""
    last = messages[-1]
    if last["role"] == "user":
        return {"tool_calls": [{"id": "call_1", "name": "get_exchange_rate",
                                "arguments": json.dumps({"base": "USD", "quote": "INR"})}]}
    result = json.loads(last["content"])
    return {"text": f"250 USD is about {250 * result['rate']:.0f} INR at the demo rate."}

def run_agent(user_text, max_steps=5):
    messages = [{"role": "user", "content": user_text}]
    for _ in range(max_steps):
        reply = fake_model(messages, TOOLS)
        if "text" in reply:
            return reply["text"]
        for call in reply["tool_calls"]:
            args = json.loads(call["arguments"])
            missing = set(TOOLS[call["name"]]["parameters"]["required"]) - args.keys()
            result = {"error": f"missing {missing}"} if missing else get_exchange_rate(**args)
            messages.append({"role": "tool", "tool_call_id": call["id"],
                             "content": json.dumps(result)})
    return "Stopped: too many steps."

print(run_agent("How much is 250 USD in rupees?"))
```
Output: `250 USD is about 21000 INR at the demo rate.` Swap `fake_model` for a real
API client and the structure stays the same.

## Takeaway
Tool calling = the model proposes a structured call, your code executes and returns
the result, repeat. Keep tools small and well described, validate every argument,
cap the loop, and treat tool output as untrusted.
