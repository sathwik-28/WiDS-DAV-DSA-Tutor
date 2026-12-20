# LLM Basics

A gentle introduction. No math. About 20 minutes.

## The big idea

A **Large Language Model (LLM)**, like ChatGPT, Gemini or Llama, is a program that has read an enormous amount of text and learned one skill:

> **Given some text, predict what comes next.**

That's it. Answering questions, writing code and explaining Dijkstra all come from doing that one thing extremely well.

## A game you already know

Finish this sentence: *"To find the shortest path in a graph with non-negative weights, use ..."*

You probably thought "Dijkstra". You didn't look it up; you've just seen that pattern many times. An LLM does the same, at a massive scale: it has seen so much text that its guesses are usually very good.

But notice: **guessing what usually comes next is not the same as checking what is true.** Keep that in mind, because it explains most of what goes wrong.

## Five ideas you need

### 1. Tokens
LLMs don't read letters or whole words. They read **tokens**, small chunks of text. Common words are one token; rare words get split up:

```
"Dijkstra's algorithm is fast"  →  ["D", "ijk", "stra", "'s", " algorithm", " is", " fast"]
```

(The exact split depends on the model.) Limits and prices are counted in tokens. Roughly, 1 token ≈ ¾ of an English word.

> 🔍 **Try it:** paste a sentence and some C++ code into a tokenizer viewer such as [tiktokenizer.vercel.app](https://tiktokenizer.vercel.app) and see how it gets cut.

### 2. Next-token prediction
The model writes **one token at a time**. For each step it looks at everything so far, picks a likely next token, adds it, and repeats:

```
"Binary search runs in"            → " O"
"Binary search runs in O"          → "(log"
"Binary search runs in O(log"      → " n"
"Binary search runs in O(log n"    → ")"
```

A whole answer is just this loop, repeated a few hundred times.

### 3. Context window
The model can only "see" a limited amount of text at once (your question, any extra material you give it, and its own answer). That limit is the **context window**. Modern ones are large, but you still can't paste a whole library into every question, and the more you paste, the slower and more expensive it gets.

### 4. Hallucination
Because the model predicts *likely-sounding* text, it sometimes produces **confident, fluent, wrong** answers. This is called **hallucination**. In DSA this looks like:

- the wrong time complexity, stated very confidently
- a "fix" to your code that doesn't fix anything
- a made-up name for an algorithm or a made-up reference

The model is not lying. It doesn't know it's wrong, because it never checked anything.

### 5. Talking to an LLM from code
On a website you type into a chat box. In our project, **Python code** sends the question through an **API** (a doorway between programs) and gets the reply back. A request looks like this:

```python
messages = [
    {"role": "system", "content": "You are a DSA tutor. Be short and clear."},  # the rules
    {"role": "user",   "content": "What is a heap?"},                           # the question
]
```

- The **system** message sets the rules for the whole conversation.
- The **user** message is the question.
- The model replies with an **assistant** message.
- **Temperature** controls randomness. We use `0` so the same question gives (almost) the same answer, which makes experiments fair.

You'll write exactly this in Task 0.

## So why build a "knowledge base"?

We can't stop the model from guessing, but we can **give it the right material to read first**.

| | Plain LLM | LLM + knowledge base (RAG) |
|---|---|---|
| Where the answer comes from | The model's memory | Pages from our trusted notes |
| Can you check it? | Not really | Yes: every sentence cites a source |
| When the notes don't cover it | Makes something up anyway | Can say "I couldn't find this in my notes" |
| Exam analogy | Closed book | Open book |

That's this week: **build the open book, teach the bot to find the right page, and make it show its sources.**

## Common misconceptions

**"The LLM looks things up on the internet."** Not by itself. A plain LLM only uses what it learned during training. (Some chat apps add web search on top. That's a retrieval system, much like the one you're building.)

**"If it sounds confident, it's probably right."** Confidence tells you nothing. Fluency is exactly what the model is trained for.

**"Bigger models don't hallucinate."** They hallucinate less, but not never. Checking against sources is still needed.

**"RAG makes the model always correct."** No. If the search finds the wrong page, the answer will be wrong too, which is why we measure the search itself (Task 4).

## Check yourself

Can you answer these in your own words? (Some of them go in your report.)

1. What is the one thing an LLM is trained to do? //to be fluent
2. Why does that cause hallucinations? //it trained to be fluent and be confident so even the wrong answer sounds right
3. What's the difference between the system message and the user message?//system message is the set of rules the llm should follow in its response and user message is the question.
4. Why do we set temperature to 0 for experiments?to make same questions give same answer(almost)(0 randomness).
5. In one sentence: how does RAG reduce hallucinations?because it uses data from knowledge bases and gives citations but still if the data is incomplete in the knowlwdge base itself it hallucinatea.

---

**Next:** watch one video from the [Week 1 resources](../README.md#-resources), then do **[Task 0](../tasks/task0_first_llm_call.md)**.
