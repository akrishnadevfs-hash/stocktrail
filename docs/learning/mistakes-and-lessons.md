# Mistakes and Lessons

Every mistake here is a lesson learned, not a failure. Professional engineers
keep notes like this too; they call them "post-mortems" or "lessons learned".

## How to read each entry

- **What happened:** the mistake.
- **Why it happens:** the underlying cause.
- **Lesson:** what to do next time.

---

## 1. Forgetting the "other" cases (Phase 0, Lesson 1, Exercise 1)

**What happened:** The first set of robot instructions said what to do when
there were fewer than 3 phones, but not what to do when there were enough or
when there were none. Both cases were added straight afterwards, on the
learner's own initiative. Still open: what to do if there is no iPhone 13 shelf
at all, and the order in which the checks happen (see entry 2).

**Why it happens:** When we think about a problem, we picture the most common
situation (the "happy path"). Computers have no common sense to fill the gaps;
if a situation isn't covered, the program does nothing, or does the wrong thing.

**Lesson:** After writing steps, ask: *"What are all the possible situations?"*
List them (enough stock, not enough, none at all, item doesn't exist) and make
sure every one has an instruction. These unusual situations are called
**edge cases**.

---

## 2. Checking conditions in the wrong order (Phase 0, Lesson 1, Exercise 1)

**What happened:** The "count is 0 → not available" check was written *after*
the "count less than 3 → only N available" check. Since 0 is also less than 3,
a literal robot hits the first matching rule and says "Only 0 iPhone 13s
available", never reaching the "not available" rule.

**Why it happens:** Some conditions overlap: every 0 is also "less than 3".
A computer checks rules top to bottom and acts on the first one that matches.

**Lesson:** When conditions overlap, put the **most specific** one first
(count is 0) and the more general one after it (count is less than 3).

---

## 3. Hard-coding a value that should vary (Phase 0, Lesson 1, Exercise 1)

**What happened:** The instructions compared stock against a fixed **3**. For a
customer wanting 5 with 4 in stock, the robot said "Available", which is wrong.
A test where the customer wanted 5 and 5 were in stock *passed by luck*,
hiding the bug.

**Why it happens:** We write the steps for the example in front of us and
forget that the next customer will be different.

**Lesson:** If a value can change (order quantity, price, product name), give it
a name (a **variable**) and use the name. Also test more than one situation,
because one passing test can hide a bug. Fixed by introducing `r`, the required
quantity.

---

## 4. Blaming the file instead of the runtime (Phase 0, Lesson 2, Exercise 1)

**What happened:** Asked why code that reads a file works in Node.js but fails
in the browser, the first answer was that the file was meant for Node and not
for the browser. The place was right (Node versus browser), but not the reason.

**Why it happens:** The code and the file are what we can see. The runtime
around them is easy to forget, because it does its work quietly.

**Lesson:** The language is the same everywhere, but the **runtime** decides
what the code can reach. When code works in one place and fails in another,
ask: *"Does this kitchen have that tool?"*
