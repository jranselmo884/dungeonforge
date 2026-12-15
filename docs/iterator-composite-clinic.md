# The Iterator / Composite Clinic — Week 13, Part D

Ten points. Graded on **measurement and precision**, not prose. The rule from Week 9 still
holds: **a number without the command that produced it earns half marks.**

---

## D1 — The class that was right and then was wrong · 3 pts 🔎

**Step 1.** `git log --oneline` your own branches. Find the commit where you created
`RoomContentsIterator` and the commit where you deleted it. **How many commits apart?** ___3(deleting with clinic PR)___

**Step 2.** Nothing was wrong with that class. Write down, in one sentence, **what changed about
the data** that made a correct class the wrong class.

When we implemented the Composite Pattern we made a Chest an item so our iterator had to change the iterator as it had 
to iterate over a tree of objects vs two flat lists. Without the change we would never be able to pick up a chest at 
all.

**Step 3.** Run US-10.1's tests against the finished build.

**Command:** ___mvn test___ 

**Result:**

___Tests run: 183, Failures: 0, Errors: 0, Skipped: 0___

**Step 4 — the one worth the points.** Those tests were written against a class that no longer
exists, and they never changed. **What were they asserting?**

> removeBeforeNextIsAnErrorRatherThanAGuess - makes sure that if remove() is called before the next() method runs then
> we expect an IllegalStateException error.
> 
> takeCommandHasExactlyOneSearchPath - this checks to make sure we deleted the old code where we expected two lists 
> before the iterator pattern, as well as checking that there is only one path/walk.
> 
> countingLootNoLongerForgetsTheFloor - Fixes the weird issues we had with dropping an item and the "floorItems" not 
> being updated.
> 
> 

**Step 5.** Write one sentence a future you could use as a rule, beginning *"A test should assert
…"*.

A test should assert the relationships between classes and the function but should not assert so deep that a refactor 
is always going to break tests.

---

## D2 — Transparency versus safety · 3 pts

**Step 1.** Paste the declaration of `children()` from your `Item`.

```java
    default java.util.Iterator<Item> children() {
        return java.util.Collections.emptyIterator();
    }

```

**Step 2.** Head First p. 364 puts `add()` on the Component. Write the two-line version of what
`Potion.add(x)` would have to do in that design.

```java
public void add(Item item) {
    throw new UnsupportedOperationException("a potion is not a composite and holds no children");
}
```

**Step 3.** Fill this in:

| | our version | Head First's |
|---|---|---|
| `item.add(thing)` compiles? | no|yes |
| `potion.add(thing)` throws at run time? |does not compile |yes |
| a caller putting something away needs | to know if it is a composite(Chest in our game)| nothing|

**Step 4.** In Week 12 you met the same trade twice — `Arrays.asList(...).add()` and
`EnumerationIterator.remove()`. **Which column were those in?** ___Head First's___

**Step 5 — the one worth the points.** You are shipping this as a library. A thousand strangers
will write against `Item`. **Which column do you pick, and does your answer change?** Two
sentences, and the second one has to name what changed.

To ship as a library I would pick our column, as it fits a safer approach and keeps any issues against the compiler. 
We prevent runtime errors that would otherwise pass through the compiler.

---

## D3 — Why `remove()` could not throw · 2 pts 🔨

**Step 1.** Head First's composite iterator throws on `remove()` (p. 368). Paste your
`CompositeIterator.remove()`.

```java
   @Override
    public void remove() {
        if (lastUsed == null) throw new IllegalStateException("remove() before next()");
        if (descendInto != null && stack.peek() == descendInto) stack.pop();
        lastUsed.remove();
        lastUsed = null;
        descendInto = null;
    }
```

**Step 2 — the experiment.** Replace its body with
`throw new UnsupportedOperationException();` and run `mvn test`.

**How many tests fail?** ___1 (8 errors)___ **Name two.**

````bash
[ERROR] Failures: 
[ERROR]   IteratorCompositeTest.removeBeforeNextIsAnErrorRatherThanAGuess:172 Unexpected exception type thrown, expected: <java.lang.IllegalStateException> but was: <java.lang.UnsupportedOperationException>                                                                                        
[ERROR] Errors: 
[ERROR]   CommandTest.aMacroPicksUpEverythingAndUndoPutsItAllBack:228->run:54 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.carriedWeightSumsWhatYouAreHoldingAndStopsWhenItIsTooMuch:408->run:59 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.lootTakesTheTopLevelBecauseTheBoxCarriesItsOwnContents:425->run:59 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.removeTakesTheItemOutOfWhicheverCollectionItWasIn:155 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.removingAContainerStopsTheWalkDescendingIntoIt:321 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.undoRestoresANestedContainersContents:386->run:59 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.undoRestoresWhatWasInsideAContainer:366->run:59 » UnsupportedOperation
[ERROR]   IteratorCompositeTest.youCanPickUpTheChestTheGameToldYouAboutAndAlsoReachInsideIt:345->run:59 » UnsupportedOperation
[INFO] 
````


**Put it back.**

**Step 3.** `TakeCommand` is the caller that forced this. **If `remove()` threw, what would
`TakeCommand` have to do instead?** One sentence.

TakeCommand would have to add another if statement to check where the item is stored them remove it from the container..

**Step 4.** That answer is the exact thing the iterator was introduced to stop. Write the rule in
one sentence, beginning *"Whether an iterator supports removal is a question about …"*.

Whether an iterator supports removal is a question about how we decide we are going to handle "leaves" whether remove() is
potentially called on one and how that behavior is impacted by where/how we decide to use remove().

---

## D4 — The two walks and the leaves · 2 pts

**Step 1.**

| | walks | one example of something it must find |
|---|---|---|
| `take <name>` |whole tree |shortsword in a chest, specific item |
| `loot` |surface level |an item or a chest(composite which brings its children with it)  |

**Step 2.** Change `loot` to walk the tree. Run it in a room with a chest holding two items.

**What happens, and why?** 

___When we change loot to walk the entire tree we get unintended behavior, the chest gets taken first(as in the order 
we fixed in) and while loot looks for  chest's contents it doesn't find them.___

**Put it back.**

**Step 3.** `git diff --stat` the whole sprint.

**How many Leaf classes did you change?** ___0___ **How many lines of `Potion.java`?** ___0___

**One sentence on what those numbers say.**

The leaves do not need to know about how the tree is traversed and remain untouched while the walk itself can change.

**Step 4 — the sentence to take into the final.**

| Pattern | What it is actually for |
|---|---|
| Iterator |having the ability to walk a tree/list/array no matter the kind and with clients also not knowing which. |
| Composite |treating an object container as an object of the same type to have operations possible on "nodes" and "leaves" |

**And: which of the two did your codebase genuinely need this week, and which was mostly setup
for the other? Defend it with a number from Part 3.**

We genuinely needed the composite pattern to treat our chests as items so that a player can either pick up a chest or 
loot a floor and pick chests instead of just the items from the chest. The numbers from part 3 support this because we 
are making the chest an item without any other class knowing they are in a chest in a room. The iterator supports this by allowing
us to walk the tree whether its a leaf or node that we come across. Both patterns together get us to 0 files knowing 
a room has two containers.

---

## Turning it in

Commit `docs/iterator-composite-clinic.md` with D1–D4 complete, the failure list in D3 Step 2
pasted verbatim, and **both experiments put back** — `CompositeIterator.remove()` working and
`loot` walking the top level.
