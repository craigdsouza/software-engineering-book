---
prose_through: 168
---

:::callout
**Trees is now its own page** — it outgrew being a section here once BST mechanics needed a section of their own. See [Trees](data-structures/trees.html).
:::

:::callout
**Stacks and Queues are now their own page.** They were two short sections here. They now sit together on [Stacks & Queues](data-structures/stacks-and-queues.html), with room for the harder material about them.
:::

## Arrays {#arrays}

Contiguous memory layout — elements sit back-to-back in memory, which is what makes indexed access O(1): the address of element *i* can be computed directly from the base address (base + *i* × element size), no searching required. In a chat app that holds its last 10,000 messages in an array, showing message 7,342 is one calculation, not a search. That same contiguity is the cost: inserting or resizing can require shifting or copying everything, O(n).

**Deleting from the front.** Suppose the oldest message (position 0) must go. Overwriting it with a placeholder such as "NA" is O(1), but it is not a real delete. The slot still exists, the oldest real message is now at position 1 (so "position 0 is the oldest" is no longer true), and every further delete leaves another hole at the front. A real delete keeps the array packed with no holes, so all 9,999 remaining messages shift one slot left: O(n), because contiguity forces the whole block to stay packed. Tempting but wrong: treating "overwrite with a placeholder" as the cost of deleting. The way around the shifting is to remember where the data now starts instead of moving it, which is the idea behind a [queue](data-structures/stacks-and-queues.html#queues).

**Why a resize must copy.** Take an array of 100 numbers in addresses 1000 to 1399, with another program's data starting at 1400.

```
[ 1000 ......... 1399 ][ 1400 .... other data .... ]
   your array (full)       someone else's memory
```

The array cannot claim address 1400, because it is in use, so it must be copied into a new, bigger block. The alternative would be to let an array's items sit anywhere there was room. That would save the copying, but the O(1) index formula only works because every item sits at a fixed spacing in one block. Scatter the items and you lose O(1) lookup and have to traverse.

**Dynamic arrays** (the kind behind Python's `list`, Java's `ArrayList`, etc.) hide that resize cost behind an amortized guarantee. Appending is "amortized O(1)" even though any individual append might trigger a full copy. There are two cases for a single append: if there is spare room it costs 1 step, and if the array is full it costs one copy of every item (about 10,000 steps for the chat app), once.

The reason the average stays small is specifically a *multiplying* growth strategy, not just "resizing infrequently." Growing by a fixed increment each time (say, +4 slots) makes the resize copy-costs an arithmetic sequence — 4, 8, 12, 16, ... — that sums to roughly n²/(2k) over n appends: the average cost per append keeps climbing as n grows, which is O(n), not O(1). Growing by doubling makes the copy-costs a geometric sequence — 1, 2, 4, 8, ... — that sums to roughly 2n: bounded by a constant multiple of n forever, so the average cost per append settles at a constant (around 2 units of work per append) no matter how large the array gets. Worked by hand over 16 appends (step by step: fixed growth totals 40, doubling totals 31) and projected to n=64 to see the trend diverge — fixed growth's average kept climbing (≈8.5) while doubling's stayed flat (≈1.98). The dividing line is arithmetic vs. geometric growth in the resize schedule, not resize frequency alone.

**Any fixed growth factor works, with a different constant.** The cleanest way to see it is one cycle at a time. Copying n items buys some number of free appends, and the average is the cycle's total work divided by the number of appends *in that cycle* (not by the array's size):

```
growth    full at n = 100, grows to    free appends    work per cycle        average per append
x2        200                          100  (n)        n + n     = 2n        2
x1.5      150                           50  (0.5n)     n + 0.5n  = 1.5n      1.5n / 0.5n  = 3
x1.25     125                           25  (0.25n)    n + 0.25n = 1.25n     1.25n / 0.25n = 5
```

Every cycle is the same shape scaled up (at 10,000 slots, ×1.5 is 15,000 of work over 5,000 appends, still 3), so the average is constant for any fixed factor above 1. In general a factor of g costs g/(g−1) per append. The reason is the same one-cycle count as in the table. Copying n items buys (g − 1) × n free appends, so one cycle costs n + (g − 1) × n = g × n of work over (g − 1) × n appends, and g × n ÷ (g − 1) × n = g/(g−1). Check with ×3 on a full array of 60 slots: the resize copies 60 items and buys 120 free appends, so the cycle costs 60 + 120 = 180 over 120 appends, which is 1.5, and 3 ÷ 2 is also 1.5. Tempting but wrong: dividing the cycle's work by the array's size, which gives 1.5 for ×1.5 and would make it look cheaper than doubling. A smaller factor means more frequent resizes, so it must cost *more* per append (3 versus 2), not less. The growth factor changes the size of the constant, not the O(1) label. That is the trade-off real implementations make: ×1.5 wastes less memory than ×2 but costs more per append. The formal proof across all cycles at once uses the sum of a geometric series (see Intermediate & Advanced Topics below).

## Sets {#sets}

A set is a collection where no value appears twice. How the set is stored decides what that rule costs. The first way covered here is the array-based set, which builds directly on [Arrays](#arrays). Most real sets are built on [Hash Tables](#hash-tables) instead, because a hash table can check for a duplicate far faster.

### Array-based sets {#array-based-sets}

An array-based set is a plain array with one extra rule: before any value goes in, check that it is not already there. Everything else stays the same. The cells are still one contiguous block, reading by index is still 1 step, and shifting is still how the front gets opened up or closed.

The rule costs something because an array has no index of its values, only of positions. To know whether "apple" is already present, the only tool is a search, and a search for an absent value must read every cell. So every insert pays a full search first. For 100 elements, that is 100 steps spent only to learn the value is new.

```
operation                 array    array-based set (100 elements)
read by index               1            1
search (value absent)      100          100
insert at the end           1           101   (100 to check + 1 to insert)
insert at the beginning    101          201   (100 to check + 100 shifts + 1 to insert)
delete at the beginning    100          100   (1 delete + 99 shifts)
delete at the end           1            1
```

Where the cost goes:

```
array insert at front:  [ shift N cells ][ 1 insert ]                  = N + 1
set   insert at front:  [ search N ][ shift N cells ][ 1 insert ]      = 2N + 1
set   insert at end:    [ search N ][ 1 insert ]                       = N + 1
```

Deletes do not change. To delete, the value is already known to be in the set, because we are pointing at it, so there is nothing to check for duplicates. A delete costs what it costs in a plain array: 1 step at the end, and N steps at the beginning (1 delete plus N - 1 shifts left).

**The counterintuitive part.** In a plain array, insert at the end is the cheap case at 1 step. In an array-based set it is not: it is N + 1, because the duplicate check dominates. Tempting but wrong: counting a set insert at the end as 1 step because the array does. Take a set of 100 names and insert "Dana". All 100 cells must be read to prove "Dana" is absent, so the insert takes 101 steps, not 1. These counts are for a new value. If the value is already in the set, the set rejects it after the search, in at most N steps, and nothing is inserted. A resize of a full array is a separate, rare cost that applies to arrays and sets alike and is counted as amortized, so it is left out of these numbers.

**A rejected duplicate gets no write.** If the value is already in the 40th cell, the insert costs 40 steps: the 40th check finds it and nothing is written. Re-adding the value in the first of 1,000 cells costs 1 step.

**Uniqueness allows an early stop.** With 800 ticket IDs and T-77 in the 10th cell, counting its appearances takes 10 steps in a set. A plain array takes 800, because a later cell could hold another copy. Deleting T-77 from the set by value, keeping order with no gap, costs 10 comparisons, 1 delete and 790 shifts, 801 steps.

The same "no early exit" idea shows up in search. Searching for the *first* instance of a value can stop early, so it takes between 1 and N steps. Finding *every* instance, such as counting all the "apple"s in N items, always takes N steps, because any unread cell could still hold another match.

Contrast: [Hash Tables](#hash-tables). A hash table can check whether a value is present in about 1 step instead of N, which is why most real sets are built on hash tables. Source: exercises 2 and 3 of Chapter 1 of Wengrow, *A Common-Sense Guide to Data Structures and Algorithms in Python*.

## Linked Lists {#linked-lists}

Each node holds two things: a data field and a `next` pointer to the following node. Nodes can sit anywhere in memory — there's no requirement that they be adjacent, unlike an array's contiguous block. A pointer here doesn't mean an address you can do arithmetic on to jump elsewhere; it means "the address of the next node," found by dereferencing, not computing. (Pointer vs. reference: a pointer explicitly stores an address, can be reassigned or left invalid, and supports arithmetic; a reference is more like an alias, usually non-reassignable, no arithmetic. Both are addresses under the hood — the theory here only needs "finds the next node" rather than "contains it.")

**Traversal is O(n)** — the direct cost of not being contiguous. An array's address is `base + index × size`, pure arithmetic, O(1) regardless of which element. A linked list has no such formula: reaching the 5th node means walking head → next → next → next → next, because the only way to find node N is to already be standing at node N−1. Random access ("give me element #47") is O(n), full stop — the one thing arrays will always win at.

**Insert and delete split into genuinely different cases**, not one blanket "O(1), it's just relinking":

```
Insert at head:              O(1) — always beats an array, which must shift everything right
Insert at tail:              O(1) with a tail pointer, O(n) without (must walk to find the last node)
Insert in the middle:        O(1) to splice once located, O(n) to locate if not already there
Delete, given predecessor:   O(1) — A.next = C skips the deleted node entirely
Delete, given target only:   O(n) in a singly-linked list — see below
```

**The deletion gotcha:** holding a direct pointer to the node you want to delete does not make deletion O(1) in a singly-linked list. Concretely: node 5999 lives at address 0x1A00 with `.next = 0x3000`; node 6000 lives at 0x3000 with `.next = 0x5000`. A pointer `p = 0x3000` lets you read and even rewrite node 6000's own fields in O(1) — but deleting 6000 means rewriting node *5999's* `.next` field, at address 0x1A00, and `p` says nothing about where that is. There is no backward link. The only way to find 5999 is to start at `head` and walk forward checking each node's `.next` until one equals `0x3000` — an O(n) walk, unavoidable, regardless of already holding a pointer straight at the node being deleted. Tempting but wrong: assuming a pointer to a node also grants access to its predecessor — it doesn't, and holding the target node harder doesn't get you there.

**Reordering by content pays for the search too.** Moving a named song to the top of a 10,000-song playlist stored as a singly-linked list is O(n), not O(1). The splice itself is cheap (`previous.next = target.next`, then `target.next = head`, then `head = target`), but it needs the node *before* the target, and with only a title to go on the only way to find it is to walk forward from the head, remembering the previous node as you go. Knowing the song's index doesn't help: a linked list has no direct access by position, so the walk is still O(n). Holding a direct pointer to the target doesn't help either, for the same reason as the deletion gotcha above. Tempting but wrong: assuming the O(1) splice cost applies to any rearrangement, when the search for the splice point is usually where the cost lives.

**Even where both are O(n)** — searching by position with no pointer already held — arrays tend to win in practice: shifting contiguous memory is cache-friendly, while chasing pointers to scattered nodes tends to miss the CPU cache on every hop (cache locality — see Intermediate & Advanced Topics below).

**Where linked lists actually win** — never by searching for a position, always by avoiding the search entirely:

- **Known-end operations:** a stack or queue never searches — push/pop at the head, or enqueue/dequeue with a tracked tail pointer, are always O(1).
- **Paired with O(1) lookup:** a hash map from key → node pointer hands you the splice point for free — the pattern behind an LRU cache (advanced — see below).
- **Merging/splitting whole lists:** relink a few pointers instead of copying every element — part of why merge sort works well on linked lists.

Contrasts directly with [Arrays](#arrays): contiguous + O(1) index vs. scattered + O(1) splice-at-a-known-point. Unlocks [Trees](data-structures/trees.html) — a tree node is a linked-list node with two `next` pointers (left, right) instead of one, and everything about pointer-chasing and no-random-access here carries straight over. See also [Doubly-Linked Lists](#doubly-linked-lists), added specifically to patch the deletion gotcha above.

## Doubly-Linked Lists {#doubly-linked-lists}

Each node adds a third field, `prev`, alongside `data` and `next` — every node now knows both what comes after it and what comes before it. This directly patches the [singly-linked deletion gotcha](#linked-lists): given a direct pointer to a node, its predecessor is sitting right there in `.prev`, no traversal required. Deletion given a direct node pointer becomes genuinely O(1).

Not free, in two concrete ways: **pointer overhead roughly doubles** per node (8 bytes for one pointer vs. 16 for two, on a typical 64-bit system — pure overhead paid on every node whether the backward link is ever used or not), and **every splice touches more pointers** — insertion writes 4 (the new node's `prev` and `next`, plus each neighbor's one link back to it), middle-node deletion writes 2. "Just always use doubly-linked, it's strictly more capable" isn't quite right: it trades memory and bookkeeping for backward navigation and O(1) deletion-by-pointer — worth it exactly when one of those is actually needed.

**Count the memory by slots reserved, not slots in use.** Every node reserves a `prev` slot, including the first node, where it holds "nothing". For 20,000 orders at 8 bytes per pointer, the back-pointers cost 20,000 × 8 = 160,000 bytes, not 19,999 × 8.

**The bookkeeping pointers are easy to forget.** Describing only the neighbor links leaves the list broken. Adding or removing at the end must also move the tail pointer. Moving a node to the front takes more than unlinking it. The old first node's `prev` must be set to the moved node, the moved node's own `prev` must be set to nothing, and the head pointer must point at the moved node. Skip these and a backward walk from the old first node steps over the moved node.

**When the extra pointers buy nothing.** If you must walk to a node anyway, you can carry a trailing pointer to its predecessor, so a singly-linked list deletes just as cheaply. A stack that only adds and removes at the front never uses a back-pointer. A doubly-linked list also gives no fast lookup, so it does not help when lookup is the need.

**Deletion, case by case** — this is where the extra field earns its keep:

```
Middle node B, given a pointer straight to B:
  B.prev.next = B.next     (predecessor now points forward past B)
  B.next.prev = B.prev     (successor now points backward past B)
  — 2 writes, O(1), no traversal, because B already names both neighbors.

Head node A (no predecessor to update):
  head = A.next
  A.next.prev = null
  — the "update predecessor's next" step doesn't exist; a distinct branch, not the same 2 lines.

Tail node (mirror image, no successor to update):
  tail = tail.prev
  tail.next = null

Single-node list (both neighbors absent simultaneously):
  head = null; tail = null
  — neither the head-case nor the tail-case line applies; needs an explicit guard or it dereferences null.
```

**The general rule: does the operation need a search?** In a 10,000-line document stored as a doubly-linked list, with the cursor on line 5,000 and a pointer already held to that node, "delete the current line" is O(1): no search is needed, and both neighbours are reachable from the node itself. "Find the line containing TODO and delete it" is O(n): the search dominates, and the cheap delete that follows doesn't change that. For any linked-list operation, if it needs a search for the item or for its predecessor, it costs O(n); if it doesn't, the cost is just the splice. A doubly-linked list isn't the only way to skip the search: a singly-linked list can also delete in O(1) if you already hold a pointer to the node *before* the target. The real condition is being able to reach the previous node without searching, and a doubly-linked list guarantees that for every node.

**What it doesn't fix:** doubly-linked gives no O(1) random access — "give me the 500th element" is still O(n), just with the option to walk from whichever end is closer. It fixes navigation direction and deletion-by-pointer, not indexed lookup; "it has more pointers now" doesn't mean "it behaves like an array."

**A stale back-pointer.** Remove a middle song from a doubly-linked play queue but forget to update the next song's `prev`. Playing forwards skips the removed song. Playing backwards still steps to it. If its memory is intact, it silently reappears. If the memory was freed or reused, the result is unpredictable: stale data, wrong data or a crash.

**Browser history.** If visiting adds a page at the end and going back removes it, a singly-linked list must walk from the head to find the second-last page on every "back". A doubly-linked list reaches it through `prev`. Removing the only page sets both head and tail to nothing.

**A lookup table plus a list.** Take 1,000 recent contacts and a lookup table that finds any contact in about 1 step and returns a pointer to its node. Moving the contact at position 700 to the front costs:

- **Doubly-linked:** O(1) after the lookup, because the node names both neighbors and the splice is a few pointer changes.
- **Singly-linked:** O(n), about 699 steps. The table hands back the node but not its predecessor, so you walk from the start to find the node whose `next` must change.
- **Array:** O(n), about 700 shifts. The 700 contacts in front each move one slot toward the back and the moved contact goes into slot 0. The 300 behind it never move.

The canonical real-world synthesis: an LRU cache pairs a hash map (key → node pointer, O(1) lookup) with a doubly-linked list (O(1) move-to-front / evict-from-tail) — advanced, since it composes two already-taught structures together (see Intermediate & Advanced Topics below).

Deps: [Linked Lists](#linked-lists). Contrasts: [Linked Lists](#linked-lists) (singly vs. doubly) — see that section for the deletion gotcha this one exists to solve.

## Big O Notation {#big-o}

The core concept is growth rate — how the cost of an operation scales as input size grows, not the exact cost at any one size. O(1), O(log n), O(n) and O(n²) come first; O(n log n) is covered at the end of this section.

**Constant factors are dropped** — Big-O describes the *shape* of growth, not an exact operation count. This is why the base of a logarithm never appears in the notation: O(log₂ n) and O(log₁₀ n) are the same class, since log₂(n) = log₁₀(n) / log₁₀(2) — a constant multiplier apart, nothing more. By convention log-time algorithms are described (and usually analyzed) in base 2, because most of them work by repeatedly halving the problem.

**Why halving specifically makes logs so cheap:** log_b(n) answers "how many times can I divide n by b before reaching 1?" That's a count of halvings, not a count of items. The mechanical consequence: *doubling n only costs one more step* — n = 1000 → 2000 costs exactly one extra halving, the same way n = 1,000,000 → 2,000,000 does. Linear cost has no such shortcut: doubling n doubles the work, full stop. That asymmetry — one more step vs. twice the steps, for the identical change to the input — is the entire reason O(log n) is considered "cheap" and O(n) isn't.

**Reading a loop: how does the counter move?** How many passes a loop makes depends on how its counter changes, not only on the size of the input. A counter that adds a fixed amount each pass takes passes in proportion to N. Start at 1, add 3 each pass, and stop at N = 1,000,000: that is about 333,333 passes, so O(N). A counter that is multiplied or divided by a fixed factor each pass takes about log N passes. Take a function that starts a counter at 1 and doubles it each pass until it reaches N (the book's chessboard example, which finds the square that holds a given number of rice grains). It takes 4 passes for 16 grains, 10 for 1,024, 20 for 1,000,000 and 30 for 1,000,000,000. Doubling the input adds only 1 pass. This is binary search in reverse: binary search halves the work each pass, and this loop doubles the counter each pass. Tempting but wrong: "more input means more passes, so it is O(N)". That is true of every loop, and it does not say how many more.

**Example: the log base does not change the label.** Take the same loop with the counter tripling each pass (1, 3, 9, 27, and so on) until it reaches N = 1,000,000. It takes about 13 passes, because 3^12 = 531,441 is still below 1,000,000 and 3^13 = 1,594,323 is above it. The doubling loop takes 20 passes for the same N. The tripling loop is log base 3 and the doubling loop is log base 2, yet both are O(log N). The reason is the constant-factor rule above: log base 3 of N is log base 2 of N divided by about 1.585, a constant, and 20 ÷ 1.585 is about 12.6, which rounds up to the 13 passes. Changing the base changes the count by a fixed multiple, so it never changes the label.

**Best, worst, and average case** are separate axes from the growth-rate classes above — any of O(1)/O(log n)/O(n)/O(n²) can be attached to any of the three. When a Big-O is stated with no case named, the convention is **worst case** — the one guarantee that holds regardless of what the input looks like, unlike average case, which depends on assumptions about the input distribution that may not hold in practice.

*Linear search* (scan an unsorted list of n items for a target) makes the three cases concrete:

```
Best case:    target is item[0]                    → 1 comparison     → O(1)
Worst case:   target is item[n-1], or absent         → n comparisons    → O(n)
Average case: target equally likely anywhere          → ~n/2 comparisons → O(n)
              (or absent half the time)
```

Here average and worst both simplify to O(n) — the constant ½ gets dropped, same rule as the log-base point above. The distinction matters more elsewhere: a well-known example contrasts an algorithm whose *average*-case class is better than its *worst*-case class, which is exactly the kind of gap that makes "unspecified defaults to worst case" a meaningful convention rather than a technicality — quicksort, at the end of this section, is that example.

**Simplifying a step count.** Keep only the fastest-growing term, then drop its constant multiplier. 3N² + 2N + 1 steps is O(N²): at N = 1,000 that is 3,000,000 steps against 2,000 and 1 for the smaller terms. 4N + 16 is O(N). The 16 is a constant term (something added) and the 4 is a constant factor (something multiplied). A loop that handles each item twice, or three prints per item, is 2N or 3N steps, still O(N). Two loops one after the other add (N + N = 2N), and loops inside loops multiply. N + log N is O(N) as well. log N grows so slowly that at N = 1,000,000 it is only about 20, so the total is 1,000,020 and the log part is about 0.002% of it. Doubling N adds just 1 to log N but adds N more steps to the N part. The same logic runs backwards: an O(N²) function that takes 256 steps has N = 16, since N² = 256.

**Counting what the code does.** Count how many times the innermost line runs, not how long each loop's counter is. A loop that stops halfway (a left index walking up and a right index walking down until they meet) takes about N/2 passes, so it is O(N). A function that runs a full inner loop at only every other position takes about N²/2 steps, so it is O(N²). Three nested loops are O(N³) even when each inner loop starts later than the one outside it (j starts at i + 1, k starts at j + 1). The innermost line runs once for every way of picking 3 positions out of N, which is about N³/6: 161,700 steps at N = 100 and about 166,000,000 at N = 1,000. Tempting but wrong: calling such loops O(N) because "each loop only checks that its counter is not at the end".

**Two inputs, two letters.** When a function takes two inputs of different sizes, answer in both letters. Merging two sorted arrays (N and M items) with one loop and two pointers that only move forward takes N + M passes, because every pass adds exactly one item to the result: 1,000 + 500 = 1,500 passes. It is O(N + M). Nesting would give N × M, and nothing here is nested. Looking for a needle of M characters in a haystack of N characters tries N − M + 1 start positions with up to M comparisons each, so the worst case is O(N × M). For fixed sizes, best, average and worst case depend on what is inside the inputs, not how long they are. With N = 1,000 and M = 5 the best case is the needle at position 0 (about M comparisons) and the worst is a haystack of all "a" with a needle "aaaab", where every start position runs nearly all M comparisons. Tempting but wrong: calling "M = 1" or "M = N" the best case. Those are sizes, and with M = 1 and no match the loop still makes N passes.

**Cases for a plain double loop.** A function that compares every pair of positions (i, j) with i ≠ j and stops when a pair adds up to 10 has a best case of O(1): the first comparison, array[0] with array[0], is skipped by the i ≠ j check, so the best case is the second one, array[0] + array[1]. The worst case, with no such pair, is O(N²): about 1,000,000 checks at N = 1,000. The average case is about N²/4 checks, still O(N²), because the 1/4 drops out. A function that scans a whole string for an "X" and only sets a flag is O(N) in the best, average and worst case, because the loop has no early exit. Returning as soon as an X is seen (and returning False after the loop) makes the best case O(1), and the average case about N/2 checks, which Big O still writes as O(N). Halving the pile each pass, as in a function that alternately keeps the top half and the bottom half of 1,000,000 resumes, takes about 20 passes: O(log N). In Python, slicing copies the half that is kept, so the real running time also pays about N/2 + N/4 + … = N steps for copying. Exercises that count passes only expect O(log N).

**O(n log n)** is what you get from n operations that each independently cost O(log n) — no rare spikes, just n multiplied by a uniform per-operation log n cost. Concrete case: building a balanced BST from scratch by inserting n items one at a time. The i-th insert lands in a tree that already holds i−1 items, so it costs ~log₂(i):

```
insert #    tree size before    cost (~log2 of insert #)    running total
1           0                    0                            0
2           1                    1                            1
3           2                    2                            3
4           3                    2                            5
5           4                    3                            8
6           5                    3                           11
7           6                    3                           14
8           7                    3                           17
```

The running total (17) tracks the naive n·log₂n estimate (8×3=24) in shape, not exact value — the gap is a lower-order term (the exact sum is log₂(n!), which works out to n log₂n minus a smaller correction), dropped by Big-O the same way constant factors are. Projected to n=64: naive estimate 384, actual sum ≈292 — same "n log n" shape holds as n grows, gap and all.

**This is not amortized analysis**, despite both being about totals across a sequence of operations. Amortized analysis (see [Arrays](#arrays) above) specifically handles a sequence where individual costs are *skewed* — most operations cheap, a few expensive — and proves the skew averages out to something better than worst-single-op × n. The balanced-tree build has no such skew: every insert genuinely costs O(log n), individually, no exceptions. The tell: are costs uniform across the sequence (→ just multiply), or is there a rare-expensive/frequent-cheap split being smoothed over (→ that's when "amortized" actually applies)? Worked on the doubling array: each cycle is one copy of about 1,024 items plus about 1,023 one-step appends, roughly 2 steps per append, and because resizes get rarer as fast as they get bigger the average stays flat. Amortized cost depends on where an operation falls in a sequence; best/worst/average depends on the input.

**Merge sort** (split the list in half recursively down to singletons, then merge sorted halves back together, walking two pointers and always taking the smaller front element) reaches O(n log n) by a different route than the tree-build case, but stays in the uniform-cost bucket for the same reason: log n levels of splitting, and at *every* level, the total merge work across that level is O(n) — proportional to n regardless of how the split fell, since merging is just a linear walk. log n levels × O(n) per level = O(n log n), identical in the best, worst, *and* average case — nothing about merge sort's cost is input-dependent, so there's no best/worst/average distinction to draw for it at all. Guarantees worst-case O(n log n), which is why it's used where predictable performance matters (real-time systems); its purely sequential access pattern is why it also works well on linked lists and in external sorting (merging sorted chunks too large to fit in memory, e.g. from disk). Costs O(n) extra space for the temporary merge buffers, and is stable (equal elements keep their original relative order).

**Quicksort** (pick a pivot, partition the rest into less-than/greater-than, recurse each side — no merge step needed once both sides are sorted) is where O(n log n) vs. O(n²) actually lands on the *best/worst/average* axis above, not the amortized axis. Well-chosen pivot → partitions stay roughly balanced → log n levels, O(n) partitioning work per level, same shape as merge sort: O(n log n), both the average and best case. Badly-chosen pivot against an adversarial input (e.g. an already-sorted array with a naive first-element pivot) → partitions become maximally unbalanced, one side empty every time → recursion depth n instead of log n, each level still doing O(n) partitioning work → O(n²) worst case. This worst case is **not amortized** — a single sort call either gets unlucky pivots for that specific input or it doesn't; there's no sequence of many separate operations being averaged together within one sort call, which is the actual test for whether "amortized" applies (tempting but wrong: calling that worst case "amortized" — spiky-and-input-dependent is the best/worst/average axis, not the amortized one). Quicksort is the concrete case that makes "unspecified Big-O defaults to worst case" a meaningful convention rather than a technicality: its average case (O(n log n)) genuinely beats its worst case (O(n²)), so quoting its complexity without naming the case would be actively misleading. In practice the worst case is rare and mitigated (randomized or median-of-three pivot selection), and quicksort's in-place operation (O(log n) extra space vs. merge sort's O(n)) plus better cache locality make it the more common default in language standard libraries despite the theoretically worse worst case.

## Hash Tables {#hash-tables}

A hash function maps a key to a bucket. Two keys can land in the same bucket — collision — resolved either by chaining (each bucket holds a small list) or open addressing (probe for the next free slot). Load factor tracks how full the table is, and rehashing (growing the table and redistributing everything) keeps performance from degrading as it fills up.

**Load factor, exactly.** Load factor is keys ÷ slots. A table with 15 keys in 20 slots has a load factor of 0.75. Under chaining it can go above 1 and equals the average chain length: 40 keys spread evenly over 8 buckets is a load factor of 5, so each chain holds about 5 keys. Under open addressing it can never exceed 1, because each slot holds one key. Fifty keys do not fit in 10 slots, and the most it can reach is 1. Tempting but wrong: reading the load factor as a percentage, so that 40 keys in 8 buckets looks "100% full" and "saturated". Chaining has no such limit. A chained table is never "full". Its chains just get longer.

**Does a long chain break the O(1) claim?** What matters is whether the load factor stays bounded, not how big it is today. Take two chained tables with 100 slots and keys spread evenly. At 300 keys the load factor is 3, so a missing key walks about 3 keys (a key that is present is found about halfway down). At 3,000 keys it is 30, so about 30 keys. Both are small fixed numbers. But if the slots never grow, 30,000 keys give chains about 300 long and 300,000 keys give chains about 3,000 long, so lookup time rises in step with the number of keys. That is O(n), just with a small constant in front. The fix is to add slots as keys arrive and re-place every key, so the load factor stays bounded. This holds for the 300-key table too: it is constant time only as long as its keys stay near 300.

**What growing costs, in numbers.** Say a chained table starts with 4 slots and doubles its slots whenever it is about to hold more keys than slots. Inserting 16 keys one at a time makes it grow before key 5 (to 8 slots) and before key 9 (to 16 slots). The growths re-place 4 and then 8 existing keys, 12 in total, which is 0.75 extra moves per insert. Over a long run the extra work approaches 1 move per insert, so about 2 steps of work per insert counting the insert itself. One insert can be expensive (the 9th costs 8 moves), but the average stays constant. That is amortized O(1), the same argument as the doubling array.

**Why a rehash cannot copy keys into the same slot numbers.** Grow a table from 10 slots (key mod 10) to 20 slots (key mod 20). Key 38 sat in slot 8 and now belongs in slot 18. If every key kept its old slot number, a later insert of 28 would collide in slot 8, and a lookup for 38 would check slot 18 and wrongly report it absent. So every key is placed again, which makes a rehash O(n).

**What a hash table is not good at.** It keeps no order. Neighboring keys sit in unrelated slots. Finding all IDs from 4,000 to 4,500 among 100,000 means 501 separate lookups if you can list the 501 values, and otherwise a scan of all 100,000. A balanced BST needs about 17 steps to reach 4,000 and then reads the IDs in order. A hash table is strongest at exact-key lookup, and its O(1) insertion holds only while the load factor is low.

Chaining insertion stays O(1) regardless of load factor — a collision just extends the bucket's list, no searching required to write. Chaining lookup slows in proportion to chain length. Open addressing is different in kind: a lookup retraces the exact same probe sequence used at insertion, so insert and lookup cost aren't separate — they're the same walk, meaning whatever slows one slows the other identically.

The detail that is easy to get wrong: each slot holds one key, but a key does *not* always sit in its own hashed slot. A colliding key is pushed to a later slot, so a lookup can't stop after checking the slot the key hashes to. Take 10 slots (numbered 0 to 9), the hash "key mod 10" (the last digit), and linear probing (if a slot is taken, try the next one, wrapping from slot 9 back to slot 0):

```
Insert 13 → hashes to slot 3, free                  → goes in slot 3
Insert 23 → hashes to slot 3, taken → slot 4        → goes in slot 4
Insert 33 → hashes to slot 3, taken → 4 taken → 5   → goes in slot 5

slot:   3    4    5    6
       13   23   33   (empty)

Lookup 33: slot 3 holds 13, not 33 → slot 4 holds 23 → slot 5 holds 33. Found.
Lookup 53 (not in the table, also hashes to 3): slots 3, 4, 5 don't hold it,
slot 6 is empty → stop. Absent after 4 checks.
```

**The stopping rule:** a lookup walks until it finds the key or reaches an **empty slot**. An empty slot proves the key is absent, because if the key had ever been inserted it would have taken this same walk and been placed in that empty slot or earlier. Walking the entire table is only the worst case, when no empty slot exists. At a load factor of 0.9 on 10 slots, only one slot is empty, so looking up a missing key can mean checking up to 10 slots. Tempting but wrong: "lookups stay O(1) while only inserts slow down." Lookups are O(1) on average only while the load factor stays low; near a full table they pay the same long walk as inserts. Occupied slots also tend to bunch into runs (**primary clustering**) — think of cars forced into the next open spot when their assigned one is taken: a cluster of collisions swallows the next arrival too, and grows. This is why open addressing tends to degrade *faster* than chaining as the table fills.

The walk also wraps around the end of the table. Take 8 slots (0 to 7), the hash "key mod 8", and linear probing. Keys 5, 13 and 21 all hash to slot 5 and land in slots 5, 6 and 7, with slot 0 empty. Finding 21 means checking 5, then 6, then 7, because slot 5 is not the only place a key can live. Looking up the absent key 29 (it also hashes to 5) checks 5, 6, 7, then wraps to 0, where the empty slot stops the search: 4 checks, not 8. It is safe to stop because an inserted 29 would have taken the same walk and landed in slot 0 or earlier.

**Deleting a key from an open-addressing table.** Emptying the slot is the obvious move, and it is wrong, because the stopping rule treats an empty slot as proof that a key is absent. Take 8 slots, the hash "key mod 8", and linear probing. Keys 3, 11 and 19 all hash to slot 3 and land in slots 3, 4 and 5, with slot 6 empty. Delete 11 by emptying slot 4, then look up 19. The walk checks slot 3 (it holds 3, not 19), then slot 4, which is empty, so it stops and reports 19 absent. But 19 sits in slot 5. The empty slot cut the walk in two.

Tempting but wrong: shifting every later key one slot left to close the gap. A key must never sit before its home slot, because a lookup starts at the home slot and walks right. Say slot 3 holds 3, slot 4 holds 11, slot 5 holds 5 (home slot 5), slot 6 holds 13 (home slot 5), and slot 7 is empty. Delete 11 and shift: 5 moves to slot 4 and 13 moves to slot 5, leaving slot 6 empty. Now look up 5. The walk starts at its home slot 5, finds 13, moves to slot 6, finds it empty and stops. It reports 5 absent, though 5 now sits in slot 4, before its home slot. (A shift also stops at the first empty slot, so it never wraps around the whole table.)

The standard fix is a **deleted marker** (also called a tombstone). The slot is not emptied. It is marked "something was here". A lookup walks past a marker and keeps going, because unlike an empty slot a marker does not prove the key is absent. An insert may reuse a marker's slot, and the next rehash clears the markers out. The marker keeps both rules intact: lookups still stop only at a truly empty slot, and no key moves before its home slot. A careful backward shift, which moves only keys that stay at or after their home slot, is another option.

**An insert is a full lookup first.** Reusing a marker is safe only after confirming the key is not already further along. Walk to the first empty slot. If the key is found, update it. If not, write into the first marker passed, or else into the empty slot. Take 10 slots with "key mod 10": 62 was inserted while 22 sat in slot 3, so it landed in slot 6, past slots 4 and 5. Later 22 is deleted, leaving a marker. Inserting 62 straight into that marker would create two copies, and deleting 62 once would leave the stale one findable.

**Too many markers.** Take 100 slots with 10 live keys, 80 markers and 10 empty slots. The live load factor is 0.1, but a lookup for a missing key must walk to a truly empty slot, so the table behaves like load factor 0.9: about 50 checks per miss with linear probing, against about 1. Tempting but wrong: turning the markers back to empty in place. That cuts the walk to keys placed past a marker. The fix is a rebuild: make a fresh empty table and re-insert only the live keys. That is O(n), about 110 steps here. Tables often do this when live keys plus markers pass a threshold such as two-thirds of the slots.

**What makes a hash function good.** Take a chained table with 1,000 slots holding every 4-digit number from 1000 to 9999 (9,000 keys). If the hash is the first digit, only slots 1 to 9 are ever used and each chain is about 1,000 keys long, so a lookup that hits checks about 500 keys. If the hash is the key mod 1000, all 1,000 slots are used and each chain is about 9 keys long, so a hit checks about 4.5. Same table, about 100 times the work in the first design. A good hash function spreads keys evenly over all the slots. It must also give the same slot for the same key every time, and be cheap to compute.

**A hash table as a set.** If you only need to ask "is this key present?", store the key with a placeholder value such as true. All the information is in whether the key is there. A list of 50,000 paid student IDs checks one ID in about 1 step, against up to 50,000 for a scan of a plain list. For finding duplicates among 10,000 phone numbers, look each number up first. If it is there, a duplicate is found. If not, insert it. That is about 10,000 steps, against about 50 million (n(n-1)/2) comparing every pair. What you give up is reading an item by position, and order, and some extra memory for the placeholders and empty slots.

**The precise claim, and its limit:** "open addressing degrades faster than chaining at the same load factor" is an *average-case* statement that assumes a well-distributed (simple uniform) hash function — each key equally likely to land in any bucket. Under that assumption chain lengths cluster tightly around the load factor, so a long chain is rare. But chaining has no structural cap: a bad or adversarial hash function (**hash flooding** — deliberately choosing keys that all collide, a real denial-of-service technique used against web frameworks with predictable hash seeds) can put every key in one bucket, giving O(n) worst-case lookup. Open addressing can't do that — since each slot holds exactly one key, no lookup ever needs more than *m* probes (the table size), regardless of hash quality. So worst-case, the ranking flips: chaining's downside is unbounded, open addressing's isn't. *Uniform hashing* and *hash flooding* haven't been studied in depth yet (see Intermediate & Advanced Topics below).

## Heaps & Priority Queues {#heaps}

A **priority queue** is a queue that hands back the most urgent item, not the oldest. Think of a hospital emergency room, or an operating system choosing which task to run next. A **heap** is the structure that makes this fast. The priority queue is the idea; the heap is how you build it.

With 1,000,000 waiting items, the two obvious structures each make one operation painful:

| Structure | Add an item | Find the smallest |
|---|---|---|
| Unsorted array | 1 step | Scan all 1,000,000 |
| Sorted array | Shift up to 1,000,000 items | 1 step |
| Heap | About 20 steps | 1 step |

**What a heap is.** A heap is a binary tree with two rules. This page uses the min-heap version, where the smallest item is the most urgent.

- **Shape rule:** fill the tree one level at a time, left to right, with no gaps.
- **Order rule:** every parent is smaller than or equal to its children.

```
          3
        /   \
       8     5
      / \   / \
    12   9 7   6
```

**A heap is not a binary search tree.** A BST puts everything smaller on the left and everything larger on the right. A heap promises nothing between siblings. In the tree above, 8 is on the left and 5, the smaller one, is on the right. Only the root is guaranteed to be the smallest.

**Searching a heap.** Searching a BST halves what is left at every step, because one comparison tells you which child to go to. With 1,000,000 numbers that is about 20 steps: 1,000,000, then 500,000, then 250,000, and so on. A heap gives you no such signal, because one comparison cannot tell you which child holds the value. A value like 7 could sit in either subtree. So finding an arbitrary value can mean checking every item: O(n), against O(log n) in a balanced [BST](data-structures/trees.html#bst).

The only skipping a heap allows is this. If a node is already larger than the value you want, everything below that node is larger too, so you can skip its whole subtree. Take the heap `[2, 9, 3, 10, 11, 4, 5]` and search for 5. The root 2 is smaller, so keep looking. The 9 is larger than 5, so skip everything under it. The 3 is smaller, so check its children 4 and 5, and 5 is found. But if every number is smaller than your target, nothing can be skipped, so the worst case stays O(n).

What a heap is good at is adding items and removing the smallest, quickly. That pair of operations is what makes it a priority queue.

**Where the small items can sit.** Every item in a min-heap is larger than all of its ancestors, the items on the path up to the root. An item on level *k* (the root is level 1) has *k* − 1 ancestors, all smaller than it. So it is at least the *k*-th smallest. Turn that around, and the *k*-th smallest item can sit on level *k* or higher up, never deeper.

- The second-smallest has only the root above it, so it is one of the root's two children. You have to compare both to know which.
- The third-smallest has at most 2 smaller numbers, so at most 2 ancestors. It sits on level 2 or level 3. In `[1, 2, 3, 9, 5, 8, 7]` the 2 and the 3 are both children of the root, on the same level. The third-smallest could also have been a child of the 2.
- The fifth-smallest has at most 4 ancestors, so it sits on levels 2 to 5. It can be on level 2 if it is the root's other child and the second to fourth smallest all sit under the first child.
- In a heap of 1,000,000 items, a level-20 item has 19 ancestors. It is at least the 20th smallest, so the third-smallest can never be down there.

**Tempting but wrong: the third-smallest must be one level below the second-smallest.** It looks tidy, but the example above breaks it. The 2 and the 3 sit on the same level.

**Stored in an array.** The shape rule leaves no gaps, so the tree flattens into an [array](#arrays) level by level, with no pointers:

```
index:   0   1   2   3    4   5   6
value:  [3,  8,  5,  12,  9,  7,  6]
```

The children of index *i* are at 2*i* + 1 and 2*i* + 2. The parent of index *i* is at (*i* − 1) divided by 2, rounded down. Check with real numbers: the children of index 1 (the value 8) are indexes 3 and 4, which hold 12 and 9. The parent of index 5 (the value 7) is index 2, which holds 5.

**Adding an item (sift up).** Put the new item at the end of the array. That is the next open slot, so the shape rule stays true. Then swap it up while it is smaller than its parent. Add 4 to the heap above:

```
[3, 8, 5, 12, 9, 7, 6, 4]    4 lands at index 7, under 12
4 < 12  → swap               4 is now under 8
4 < 8   → swap               4 is now under 3
4 > 3   → stop
[3, 4, 5, 8, 9, 7, 6, 12]
```

An item can climb at most the height of the tree. A heap of 1,000,000 items has about 20 levels, because each level doubles the number of slots and 20 levels hold about a million. So an add costs at most about 20 swaps: O(log n). It is the halving idea of binary search, run in reverse. The worst case is a new item smaller than everything else, which climbs every level.

**Removing the smallest (sift down).** The smallest item is at index 0, so looking at it is 1 step. Removing it leaves a hole at the top. The method is to move the **last** item of the array to the root, then swap it down with its **smaller** child until it fits. Remove the 3 from the original heap:

```
[3, 8, 5, 12, 9, 7, 6]
move the last item (6) to the root:  [6, 8, 5, 12, 9, 7]
children of 6 are 8 and 5; smaller is 5; 6 > 5 → swap:  [5, 8, 6, 12, 9, 7]
6 now has one child, 7; 6 < 7 → stop
```

It also costs at most one swap per level, so O(log n). Take the smaller child because the new parent must be less than or equal to *both* children. Swapping with the larger child (8) would put 8 above 5 and break the order rule. A second example: removing the 2 from `[2, 5, 4, 9, 6, 7]` moves 7 to the root, giving `[7, 5, 4, 9, 6]`. Then 7 swaps with the smaller child 4 and sits at index 2. Its would-be child slot, index 5, no longer exists, so it stops at `[4, 5, 7, 9, 6]`.

**A removal usually costs the full height; an add usually does not.** The item moved to the root comes from the bottom level, where the big items live, so it usually sinks almost all the way back down. A random new item usually stops after a swap or two. Take 10,000 adds and 10,000 removals on a waiting list of up to 10,000 patients (log₂ 10,000 is about 13). A heap needs at most about 260,000 steps. A sorted array with the most urgent at the end removes in 1 step, but its adds shift about 5,000 items each, about 50 million steps in the day.

**Tempting but wrong: slide a child up into the empty hole.** This looks natural. Promote a child into the root, then a grandchild into that hole, and so on. It is not as expensive as it looks, because the hole travels down one path, about log n slides and not n. The real problem is the shape rule. The hole ends up somewhere in the middle of the bottom level instead of at the end of the array. The array then has a gap, and the arithmetic for finding parents and children stops working. Here is a concrete break. Take `[1, 2, 5, 4, 3, 9, 8]` and slide children up after removing the 1. You get `[2, 3, 5, 4, gap, 9, 8]`, which holds 6 items. The next open slot by count is slot 6, but slot 6 already holds the 8. So adding a new item would overwrite it. Other operations go wrong too. Scanning by item count misses the last item, and remove-smallest picks the wrong item as the "last" one. Only reading the smallest at slot 0 still works.

The gap also threatens the log n bound. The shape rule is what keeps the tree as short as possible, about 20 levels for 1,000,000 items. But the first thing a gap breaks is the index arithmetic.

Moving the last item keeps the array gap-free, so only the order rule needs repairing afterward. On the same array that gives `[8, 2, 5, 4, 3, 9]`. Then 8 swaps with the smaller child 2, and then with the smaller child 3, ending at `[2, 3, 5, 4, 8, 9]`. There are no gaps, and every parent is smaller than its children.

**Where this wins.**

- A hospital triage queue or an operating system scheduler always needs the most urgent item next.
- To keep the 10 largest values from a stream of billions, hold a min-heap of size 10. Each new value only has to be compared with the smallest of your current 10.
- Shortest-path algorithms, such as route-finding, repeatedly need the closest unexplored place.

Compared with a [queue](data-structures/stacks-and-queues.html#queues), which serves the oldest item first, a priority queue serves the most urgent. The heap lives in an array, and its height comes from the same level-by-level shape that gives a balanced tree its log n bound.

## Graphs {#graphs}

Many real things are dots joined by lines, not lists or trees. People and friendships. Cities and roads. Web pages and links. A **graph** is the structure for that.

**What a graph is.** A graph is two things: a set of **vertices** (the dots) and a set of **edges** (the lines between them). Take five people, Asha, Ben, Chen, Dev and Esha. There are four friendships: Asha-Ben, Asha-Chen, Ben-Chen and Chen-Dev. Esha has no friends yet. That makes 5 vertices and 4 edges.

```
   Asha ---- Ben
     \       /
      \     /
       Chen ---- Dev

   Esha
```

A few words come up again and again:

- **Neighbors:** two vertices joined by an edge. Chen's neighbors are Asha, Ben and Dev.
- **Degree:** how many edges touch a vertex. Chen has degree 3, Dev has 1, Esha has 0.
- **Path:** a walk along edges. Dev, Chen, Asha is a path of 2 edges.
- **Cycle:** a path that ends where it started. Asha, Ben, Chen, Asha is a cycle of 3 edges.
- **Connected:** every vertex can reach every other. This graph is not connected. Esha is cut off, so the graph has 2 separate pieces, called components.

**Not a list, not a tree.** A [linked list](#linked-lists) gives each item at most one next item, but Chen has three friends. A [tree](data-structures/trees.html) has exactly one path between any two nodes, so it can never contain a cycle. A cycle would give two different paths between the same pair. The Asha-Ben-Chen triangle is a cycle, so this graph is not a tree. Put another way, a tree is a graph that is connected and has no cycles. A linked list is a graph where each vertex has at most one outgoing edge. A graph is what you get when you drop those rules. It may be disconnected, and it may contain cycles.

**Storing a graph.** A graph is only an idea, dots and lines. Memory holds numbers, not drawings. So before you can ask a graph anything ("are these two friends?", "what is a route between two cities?"), you have to write it into memory in some layout. The two standard layouts are the adjacency list and the adjacency matrix, described next. The graph is the *what*. The layout is the *how*. Every graph algorithm asks questions like "who are this vertex's neighbors?" or "are these two linked?", and how fast it can ask depends on the layout you chose.

### Adjacency List vs Matrix {#representations}

Both layouts store the same graph, the five people and four friendships above.

**Adjacency list.** Each vertex gets its own array of neighbors.

```
Asha: Ben, Chen
Ben:  Asha, Chen
Chen: Asha, Ben, Dev
Dev:  Chen
Esha: (empty)
```

Every friendship appears twice, once in each person's array, because the line goes both ways. Four friendships make 8 entries. Memory is about the number of vertices plus twice the number of edges.

**Adjacency matrix.** A grid with the vertices down the side and across the top. A 1 means the two are joined. A 0 means they are not.

```
          Asha Ben Chen Dev Esha
   Asha     0    1   1    0   0
   Ben      1    0   1    0   0
   Chen     1    1   0    1   0
   Dev      0    0   1    0   0
   Esha     0    0   0    0   0
```

The matrix always has V × V cells, however few friendships exist. Here that is 5 × 5 = 25 cells. Only 8 of them are 1s (4 friendships, each written twice). The other 17 are 0s that store nothing useful.

Neither layout is a new structure. A matrix is an [array](#arrays) of arrays, and a row number plus a column number reaches a cell. A list layout is an array whose slots each hold a list of neighbors.

**Are Asha and Dev friends?** In the matrix, Asha is row 1 and Dev is column 4. You jump straight to that cell and read it. That is 1 step, however big the graph is, because both positions are known, just like indexing into an array. In the list, you scan Asha's array (2 names) or Dev's (1 name, so you would pick the shorter). The cost grows with how many friends a person has. If Asha had 1,000 friends, it could take up to about 1,000 steps. On this question, the matrix wins.

**Tempting but wrong: "the matrix answers faster, so it is the better design."** Take a social network of 1,000,000 people with about 200 friends each.

| Layout | Memory |
|---|---|
| Matrix | 1,000,000 × 1,000,000 = 1,000,000,000,000 cells (1 trillion). About 125 GB even at 1 bit per cell. |
| Lists | 1,000,000 × 200 = 200,000,000 entries (200 million). That is 5,000 times fewer. |

Each person knows only 200 of the 1,000,000 possible people, so nearly every matrix cell is 0. A graph with few edges compared with the most it could have is called **sparse**.

**Choosing.** A sparse graph favors the list. It is compact, and an edge check costs at most about 200 steps, which is tiny next to 1,000,000. A **dense** graph, where nearly every pair is connected, favors the matrix. Take a group chat of 50 people who are all friends with each other. The matrix has 50 × 50 = 2,500 cells. The lists hold 50 × 49 = 2,450 entries, because nobody is their own friend, so each person has 49 friends, not 50. The matrix agrees: its 50 diagonal cells, each person against themselves, are 0, so only 2,450 of its 2,500 cells are 1s. A common slip is to count 50 × 50 = 2,500 list entries, which treats each person as their own neighbor. The two layouts store almost the same amount here. So the matrix gives the 1-step check at almost no extra memory cost, and it wastes almost nothing. In one line: the list saves memory and pays with slower "are these two linked?" checks. The matrix gives the 1-step check and pays with memory.

**Counting a dense graph in bytes.** Take 2,000 airports where about 60% of pairs have a direct flight. The matrix has 4 million cells, which at 1 bit each is 0.5 MB. The lists hold about 2.4 million entries, which at 4 bytes per airport ID is 9.6 MB. A direct-flight check is 1 step in the matrix. In an unsorted list averaging 1,200 entries, a "no" reads about 1,200 and a "yes" about 600 on average.

**Listing neighbors and walking the graph.** Take 100,000 road junctions with about 4 two-way roads each. Listing one junction's neighbors reads about 4 list entries, or a whole matrix row of 100,000 cells. A walk that visits every reachable junction once costs at most about 500,000 steps with lists (400,000 entries plus 100,000 junctions), against 10 billion cell reads with the matrix.

**Adding a vertex.** A matrix is square, so a new vertex needs a new row and a new column. Going from 1,000 computers to 1,001 takes the grid from 1,000,000 cells to 1,002,001. A matrix is usually one fixed-size block of memory, so in practice the whole grid is copied into a bigger block. For 100,000 junctions that is about 10 billion cells. With lists, you add one new list and a few entries. Each two-way edge is recorded twice: cabling the new computer to 5 others adds 5 entries to its list and 1 to each of the 5 neighbors' lists, 10 in total. In the matrix, both (new, Y) and (Y, new) are set.

**One-way edges.** Suppose follows go one way: A follows B, A follows C, B follows C, and D follows A. Adjacency lists that store who each person follows answer "who does A follow?" by reading one list. They answer "who follows C?" only by scanning every list for C. The fix is to also keep a reverse list of who follows each person. In the matrix, one row answers one direction and one column answers the other. Which axis is the follower is only a convention: row = follower, column = followed is common, but the reverse is also valid, so state it. Either way, one question is a row read and the other is a column read.

One trick softens the list's cost. Keep each person's friends in a [hash table](#hash-tables) instead of a plain array, and the "are these two friends?" check drops back to about 1 step.

### Directed, Weighted & Acyclic Graphs {#graph-kinds}

So far every edge worked both ways. Real graphs bend that rule in two ways, and add a third idea.

**Directed edges.** A directed edge has a direction and is drawn as an arrow. If Asha follows a celebrity on Instagram, the celebrity does not automatically follow Asha back. One-way streets work the same way. So do links between web pages: page A can link to B without B linking back.

Storage changes in a neat way. An undirected friendship was stored twice. A directed arrow from Asha to Ben is stored once, in Asha's list only. In the matrix, the Asha row and Ben column holds a 1, and the Ben row and Asha column stays 0. So a directed matrix is no longer a mirror image of itself.

Here is an example with three web pages. A links to B, B links to C, and C links to A.

```
        A  B  C
   A    0  1  0
   B    0  0  1
   C    1  0  0
```

Row B has a 0 under A, a 1 under C, and a 0 under B itself, because B does not link to itself. Follow the arrows A, B, C, A and you are back at the start. So this graph contains a cycle.

**Two-way connections.** A graph can mix one-way and two-way connections and is still a directed graph. A two-way connection is just two arrows, one each way, such as Asha following Ben and Ben following Asha. No special edge type is needed. An undirected graph is the special case where every arrow comes paired with its twin. That is why an undirected friendship is stored twice.

**Weighted edges.** A weight is a number on an edge. On a road map, two roads can both touch Mumbai, one 150 kilometers long and the other 900. A weight can be distance, travel time or cost. In an adjacency list, store pairs instead of plain names, so Asha's entry might read "Pune, 150". In a matrix, the cell holds the weight instead of a 1, and you need a marker for "no road". Infinity works, and so does a null (empty) value. 0 works only if no real edge can weigh 0. Finding the cheapest route on a weighted graph is the job of [Shortest Paths](algorithms.html#shortest-paths).

**Why 0 can be a bad "no edge" marker.** Take a transit map where each weight is the fare for one hop. Most hops cost 10 to 40 rupees, but some platform transfers are free. If empty cells also hold 0, a free transfer and a missing connection look the same, and a route-finder may think it can ride somewhere for free when there is no direct link at all. Infinity suits route-finding, because an infinitely expensive edge never wins a cheapest-route comparison. With null, the code must check for it before adding or comparing.

**A cell records only the direct edge.** Say a flight matrix holds Pune to Delhi at 4,000 rupees, Delhi to Leh at 6,000, and infinity for Pune to Leh. You can still fly from Pune to Leh with a stop. Infinity means "no direct flight", not "no way there". Tempting but wrong: writing 10,000 into the Pune to Leh cell. That invents a non-stop flight. It goes stale if Delhi to Leh rises to 9,000, when the real trip costs 13,000. It may also stop being the cheapest if an 8,500 route via Mumbai appears. Route costs are calculated from the matrix by a search algorithm. Saved results belong in a separate table of cheapest fares. The same holds for a follow graph: if Asha follows Ben and Ben follows Chitra, the (Asha, Chitra) cell stays 0. An app finds the two-hop link by reading everyone Asha follows and checking whether any of them follows Chitra.

**A mirror-image matrix.** If every cell (X, Y) of a directed graph's matrix equals cell (Y, X), every arrow has its twin. The graph can be stored as an undirected graph without losing information.

**Acyclic graphs and DAGs.** Acyclic means no cycles. A directed graph with no cycles is a **DAG**, short for directed acyclic graph. Getting dressed is the classic example. Socks come before shoes, and shirt before jacket. Each arrow means "this must happen before that".

**Why a cycle breaks a plan.** Say a build system has task A needing B, B needing C, and C needing A. No task can go first, because every task is waiting on another task in the loop. That is a deadlock. So any "do this before that" ordering has to be a DAG. Putting tasks into a valid order is called topological sort, covered under [Types of Problems](algorithms.html#problem-types).

## Intermediate & Advanced Topics (forward pointers)

Concepts mentioned along the way that go beyond this page's current depth — tracked here deliberately rather than left as scattered asides, to return to on purpose later.

| Concept | Tier | Surfaced under | Why it matters |
|---|---|---|---|
| General geometric/arithmetic series summation | Intermediate | [Arrays](#arrays) | The per-cycle argument already shows amortized O(1) for any fixed growth factor (×2, ×1.5, ×1.25). The formal proof across all cycles at once is the sum of a geometric series, which fits once Discrete Math covers series. |
| Sorted array-based sets | Intermediate | [Array-based sets](#array-based-sets) | If the array is kept sorted, the duplicate check can use binary search (about log N steps instead of N). An insert still has to shift cells, so a sorted set checks faster but inserts at the same cost. Hash-table sets cut both steps to about 1. |
| Cache locality | Intermediate | [Linked Lists](#linked-lists) | Why arrays tend to beat linked lists in wall-clock time even at equal Big-O, once real hardware/cache behavior enters the picture. |
| Uniform hashing assumption & hash flooding | Advanced | [Hash Tables](#hash-tables) | Why the chaining-vs-open-addressing comparison assumes a well-distributed hash function, and how adversarial input (a real DoS technique) breaks that assumption. |
| Building a heap from n items in O(n), and heapsort | Intermediate | [Heaps & Priority Queues](#heaps) | Adding n items one at a time costs O(n log n). There is a way to build a heap in O(n), and a sorting method (heapsort) built on repeated removal of the smallest. |
| Decrease-key | Intermediate | [Heaps & Priority Queues](#heaps) | Shortest-path algorithms need to lower the priority of an item already inside the heap, which the add and remove-smallest operations here do not cover. |
| LRU cache (hash map + doubly-linked list) | Advanced | [Doubly-Linked Lists](#doubly-linked-lists) | The canonical applied pattern combining O(1) hash-map lookup with O(1) doubly-linked-list splice — composes two already-taught structures into one. |

## Where things stand

Arrays, Linked Lists and Doubly-Linked Lists are solid. Sets, and Array-based sets under it, need review. Arrays came through a clean review of the slips that came up before. Craig explains the doubling argument in his own words and works out several growth factors with the per-cycle method (×3 on 60 slots gives 1.5 per append), dividing the cycle's work by the number of appends and not by the array's size. He says a front insert or a real delete moves every item and costs O(n) every time, because the array is one contiguous block and cannot grow to the left. He also says an append at the end is amortized O(1) and not always O(1), because of the occasional resize. One precision point: when the array has a free slot at the end, the items shift one place inside the same block, and a new block is needed only at a resize. A later clean review confirmed it on fresh numbers: ×4 growth on 80 slots gives about 1.33 per append, a delete at position 1,200 of 5,000 moves 3,799 items one slot left, and he explained that reading by position is one step because the formula turns a position into an address, while a search by value has no such formula and checks slot by slot. Array-based sets has now had a second quiz. Step counts for inserts at a given position, runs of inserts, early stops and deletion by value were right. The one slip was counting a write for a rejected duplicate, and a fresh case right afterwards was correct. The next steps are another review of Array-based sets, then inserting in the middle of an array, and cache behaviour. For Linked Lists, the two earlier misconceptions (that reordering by content is O(1), and that a pointer to a node also reaches the node before it) did not come back, and the rule "it depends on whether you already hold the pointer or must search for it" is now stated unprompted. One refinement remains: a singly-linked list can also delete in O(1) when you hold a pointer to the previous node. For Doubly-Linked Lists, the latest quiz was clean: pointer changes at the front and end, including head and tail, removal of a middle node, and what a forgotten back-pointer does. The earlier slip of leaving out bookkeeping pointers is resolved. One detail to keep stating is that a new front node's own `prev` is set to nothing. Hash Tables need review. Two earlier slips about load factor are resolved, and so is the stopping rule on a table with a deleted marker in the middle of a run of keys. Two slips are open. Before reusing a marker on insert, the table must first be searched to the first empty slot to rule out a duplicate. And markers cannot be cleaned up by emptying them in place; the table has to be rebuilt from its live keys. A question on finding a date range in a hash table was asked but not yet answered. Big O needs review. The step-counting exercises from the book's Chapters 4 and 5 were all right: log values for N = 100 and 2,000, the size N for an O(N²) function that takes 256 steps, nested loops, a one-pass rewrite of a nested maximum, and dropping constants such as 4N + 16 and 2N². Simplifying 3N² + 2N + 1 was right too. The Chapter 6 and 7 exercises had misses. Craig gave the right answer for N + log N but could not say why log N is dropped, and the reason has been taught (log N is about 20 at N = 1,000,000, so it vanishes next to N). He mixed up the best, average and worst case with the sizes of the inputs in a needle-in-haystack search, when for fixed sizes the cases depend on what is inside the strings, and he did not give the answer in both letters, O(N × M). He also called three nested loops O(N), because the inner loops start later, when they still multiply to about N³/6. Counting how many times the innermost line runs is the test. Earlier work on a loop whose counter doubles each pass (O(log N)), on a tripling loop, and on separating best, worst and average case from amortized cost was right. The next steps are a fresh two-input function, a nested loop where the inner start depends on the outer counter, and a fresh check on dropping a log term, such as N log N + N. Stacks and Queues now have their own page, see [Stacks & Queues](data-structures/stacks-and-queues.html) for status. Heaps & Priority Queues need review. The latest quiz showed that the rule on where the *k*-th smallest item can sit is now solid, and a removal was walked through correctly on a 15-item heap. The slip was estimating a removal at about half the height, when it usually costs nearly the full height. It was applied correctly right afterwards and is worth one more check. Graphs and Directed, Weighted & Acyclic Graphs need review. Adjacency List vs Matrix is solid: the size gap for a sparse graph, the choice for a dense one, and what adding a vertex changes in both layouts (a new row and a new column; each two-way edge stored twice) have all been answered correctly. For Directed, Weighted & Acyclic Graphs, a symmetric matrix and the clash between a 0 "no edge" marker and a real free edge are now handled correctly. One slip is open and has come up twice: treating a matrix cell as the answer to "can I get there?" and writing a computed route cost into it. A follow-up question on a follow graph was answered correctly. The next step is a fresh check on that. Trees has grown into its own page, see [Trees](data-structures/trees.html) for status.

## Related pages

- [Stacks & Queues](data-structures/stacks-and-queues.html) — grew out of this page; a queue is the fix for the front-delete cost in arrays.
- [Trees](data-structures/trees.html) — grew out of this page; reuses Stacks and Queues covered here for traversal, and a heap is a tree stored in an array.
- [Algorithms](algorithms.html) — graph traversal, topological sort and shortest paths all run on graphs stored in the layouts above.
- [APIs](../backend/apis.html) — the "likes" race condition and hash-table collision resolution are both instances of "two things want the same slot, now what?"
- [Review Schedule](../review-schedule.html) — spaced-repetition status.
