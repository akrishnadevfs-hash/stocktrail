# Computer Basics

Notes from Phase 0. Written in plain language; each section starts with an
analogy, then the precise idea.

---

## Lesson 1: What is software?

### Hardware vs software

| | Hardware | Software |
|---|---|---|
| What it is | The physical parts of a computer | Instructions that tell the hardware what to do |
| Can you touch it? | Yes | No, it's information |
| Examples | Screen, keyboard, processor (CPU), memory (RAM), disk | Windows, WhatsApp, Excel, StockTrail |

**Analogy: a piano and sheet music.** The piano (hardware) can make sound but
does nothing alone. The sheet music (software) says which notes to play. The
same piano plays different songs with different sheet music, just as the same
laptop runs different programs.

### Applications and the operating system

- An **application** (app) is software that helps a person do a specific task:
  messaging, maps, spreadsheets, or managing phone inventory (StockTrail).
- The **operating system** (OS), such as Windows or macOS, is software that
  manages the hardware so that applications can use it.

**Analogy:** the OS is the *building manager* (controls electricity, water,
rooms); applications are the *tenants* who use those services.

### Source code

The processor understands only very simple instructions encoded as numbers
(ultimately 1s and 0s). Writing whole apps that way would be like building a
house one grain of sand at a time.

**Source code** is the human-readable text that programmers write instead. It's
stored in ordinary text files.

```javascript
let phonesInStock = 12;
console.log(phonesInStock);
```

You don't need to understand this yet; notice only that it's readable text.

### Programming languages

A **programming language** is a set of words and grammar rules for writing
source code. Examples: JavaScript, Python, Java, C++, Go.

**Analogy:** the same cake recipe can be written in English or Hindi; the same
program can be written in JavaScript or C++.

**Key difference from human languages:** computers are completely literal. A
spelling mistake or misplaced symbol usually stops the program with an error;
the computer does not guess what you meant.

**Why JavaScript for StockTrail?** It's the only language that runs directly in
web browsers *and* also runs on servers, so one language covers the whole
application.

### What happens when a program runs

```
  You write
     │
     ▼
 SOURCE CODE  (human-readable text)
     │  translated (Lesson 2: compilers, interpreters, runtimes)
     ▼
 MACHINE-LEVEL INSTRUCTIONS
     │  carried out step by step
     ▼
 CPU + MEMORY  (the hardware does the work)
     │
     ▼
 RESULT  (text on screen, a saved file, a web page…)
```

1. Instructions run **in order**, top to bottom, unless the code says
   otherwise (decisions and repetition come later).
2. A running program keeps temporary information in **memory (RAM)**, like a
   chef's countertop. It's wiped when the program closes.
3. To keep information permanently, it must be saved to **storage** (a disk or,
   later, a database), like putting ingredients back in the pantry.

### Algorithms

An **algorithm** is a precise set of steps for solving a problem. A good
algorithm covers *every* situation, not only the common one.

Example from Exercise 1, "Do we have enough iPhone 13s?", must handle:

- enough stock
- some, but not enough stock
- zero stock
- no such product at all

Unusual situations like the last two are called **edge cases**.

Final version written in Exercise 1:

```
0. Let r be the number of phones the customer requires.
1. Search for the shelf.
   If not found → say "Unavailable".
   If found → search for model "iPhone 13".
2. If model not found → say "Unavailable".
3. If model found → count the phones; call the result n.
4. If n = 0 → say "Unavailable".
5. If n is not 0 but less than r → say "Insufficient phones, only n available".
6. If n >= r → say "Available".
```

| What it contains | Programming name |
|---|---|
| Precise steps | Algorithm |
| Named values `n`, `r` | Variables |
| "If… then…" rules | Conditional statements |
| `=`, `<`, `>=` | Comparison operators |
| Shelf/model not found, zero stock | Edge cases |
| Zero checked before "less than r" | Condition ordering: most specific first |
| Trying several situations, including "exactly enough" | Testing, boundary testing |

Note: in JavaScript, names are **case-sensitive**: `n` and `N` are different.

### Common beginner mistakes

1. Thinking computers understand what you *mean*. They follow what you *say*.
2. Confusing the app (what the user experiences) with the source code (the
   instructions behind it).
3. Trying to memorise everything. Professionals look things up constantly.
4. Mixing up memory (temporary) and storage (permanent).
5. Writing steps only for the "happy path" and forgetting edge cases.

### Summary

- Hardware = physical parts; software = instructions.
- Application = software for a user task; OS = software that manages hardware.
- Source code = human-readable instructions in text files.
- Programming language = vocabulary and grammar for source code; taken literally.
- Running a program = instructions carried out in order, using memory
  temporarily and storage permanently.

---

## Lesson 2: Compilers, interpreters and runtimes

### The problem

People write source code, but the processor understands only very simple number
instructions. Something has to translate.

**Analogy:** a recipe written in Malayalam, and a chef who reads only English.

| | What it does | In the kitchen |
|---|---|---|
| **Compiler** | Translates the whole program before it runs | The full recipe is translated first, then handed to the chef |
| **Interpreter** | Translates while the program runs | Someone stands beside the chef, translating line by line |
| **Runtime** | Provides everything the program needs while it runs | The kitchen itself: stove, water, tools |

C++ is normally compiled.

### When are mistakes found?

- **Compiler:** while translating, before the program runs at all.
- **Interpreter:** often only when the program reaches the faulty line.

A compiler catches only some kinds of mistakes:

- **Caught:** broken grammar (a missing bracket) and mixed-up types (text where
  a number should go).
- **Missed:** wrong logic. The fixed 3 in Lesson 1's exercise would compile and
  still give the wrong answer. If the recipe says salt instead of sugar, the
  translator faithfully translates "salt".

That's why programs still need testing.

### Where JavaScript fits

JavaScript does a bit of both. Its engine starts quickly, like an interpreter,
then compiles the parts that run often to make them faster. This is called
**just-in-time (JIT) compilation**.

It checks the grammar of a whole file before running it, but most other
mistakes appear only when the faulty line runs. TypeScript (Phase 4) adds a
check before running to catch more of them early.

### JavaScript's two main runtimes

| Runtime | Can do | Example in StockTrail |
|---|---|---|
| **Browser** | Change what's on a web page | Show a red low-stock warning |
| **Node.js** | Read and save files, run servers | Save a daily stock report on the server |

A web page can't freely read files from your computer. This is for safety: any
website could otherwise take your private files. A page gets a file only when
you hand it over, such as when you choose a photo to upload.

In a real app the two work together: Node.js checks the stock count and sends
it to the browser, and the browser shows the warning.

### Summary

- Compiler = translates everything before the program runs.
- Interpreter = translates as the program runs.
- Runtime = the kitchen; it decides which tools the code can use.
- JavaScript's two main runtimes are the browser and Node.js.
- When code works in one place and fails in another, ask: "Does this kitchen
  have that tool?"
