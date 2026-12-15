# Week 13 Evidence

Fill this in as you go. Parts 0–3 and Part 5 are graded on the **measurement**, not the prose.

**Every counting command pipes through `scripts/codeonly.py`.** The reference solution's own
javadoc contains the strings `getChest()` and `private Chest chest`. Grep the code, not the
commentary.

---

## 0. The Sprint 9 carry-over (US-9.4)

Open `events/DamageMeter.java` and find where its warning level comes from.

**Paste that line.** ______

**`playerStartingHp` is a constant in `config.json`. In one sentence: what is the meter supposed
to be asking, and who is it asking instead?**


**Now try to write a test that proves it is wrong.**

**What stops you?** ______

**One sentence: why did this defect survive four sprints?**


---

## 1. BEFORE — count the files

```bash
for f in $(find src/main/java -name '*.java'); do
  python3 scripts/codeonly.py "$f" | grep -qE 'getChest\(\)|hasChest\(\)|setChest\(' && echo "$f"
done
```

**List them:** ______

````bash
for f in $(find src/main/java -name '*.java'); do
python3 scripts/codeonly.py "$f" | grep -qE 'getChest\(\)|hasChest\(\)|setChest\(' && echo "$f"
done
src/main/java/dungeonforge/commands/CommandParser.java
src/main/java/dungeonforge/commands/TakeCommand.java
src/main/java/dungeonforge/commands/TurnSnapshot.java
src/main/java/dungeonforge/core/Room.java
src/main/java/dungeonforge/core/GameWorld.java
src/main/java/dungeonforge/factory/RoomPopulator.java
````

**How many?** ___6___

**Now the sentence. Name the count and say what it is a count OF.** *(Two points. "Six files use
getChest" is not it — six files know *something*, and naming that thing is the answer.)*

> The count is of the six files that know a room keeps its items in exactly two places.

**And one more count:**

```bash
grep -rln "carriedWeight\|totalWeight" src/main/java/
```

**Result:** ___60kg___

**Every `Item` has declared `getWeight()` since Week 1. In one sentence, what does that result
mean about the number on your status line?**

It means that so far the weight number on our status line has meant nothing to the player. 

---

## 2. BEFORE — the two halves

Open `commands/TakeCommand.java`. Put `takeFromFloor()` and `takeFromChest()` side by side.

**Paste both:**

```java
    private Item takeFromFloor() {
        for (Item i : room().getFloorItems()) {
            if (matches(i)) { room().getFloorItems().remove(i); return i; }
        }
        return null;
    }

    private Item takeFromChest() {
        if (!room().hasChest()) return null;
        for (Item i : room().getChest().getContents()) {
            if (matches(i)) { room().getChest().getContents().remove(i); return i; }
        }
        return null;
    }
```

**Ignoring the collection each one walks, how many lines actually differ?** ___2___

**Now play the game.** `mvn -q exec:java`, then: go north, kill whatever is there, `look`,
`take <the chest's name>`.

**Paste those four lines of output:**

```
hit

  You hit Barrow Wight for 10.
  ACHIEVEMENT: First Blood -- Defeat your first monster
  Barrow Wight dies. +14 XP.
  The room falls quiet.
look

  [L1R1] Level 1: Crypt
  "Damp stone. Something drips in the dark, patiently."
  Iron-bound Chest:
    - Vial of Still Water [heals 21] (0.4kg, 25g)
    - Vampiric Bone Shortsword [dmg 6] [drain 1] (2.0kg, 140g
    - Grave Shroud [def 3] (3.0kg, 43g)
  Exits: south, north
take Iron-bound

  There is nothing like that here.
```

**The game listed a chest, let you take something out of it, and then said it does not exist.
Which of those three statements is false?**

That the chest doesn't exist is false. It clearly exists with look. 

**Open `items/Chest.java` and read the comment at the top. When was it written?** ___Week 4___


---

## 3. BEFORE — the counting

```bash
C="python3 scripts/codeonly.py"
$C src/main/java/dungeonforge/core/Room.java | grep -cE 'List<Item> floorItems|private Chest chest'
$C src/main/java/dungeonforge/commands/TakeCommand.java | grep -cE 'private Item takeFrom'
$C src/main/java/dungeonforge/items/Chest.java | grep -c 'implements Item'
```

| | Before | After |
|---|---|---|
| files that know a room has two containers |6 |0 |
| collections a `Room` keeps items in | 2| 1|
| search methods in `TakeCommand` | 2| 1|
| `Chest` is an `Item` (yes/no) |no | yes|
| files that sum item weight | 0| 2 (Player & TakeCommand)|
| `take <chest>` works (yes/no) |no |yes |
| `totalLoot()` after dropping two items |unchanged |+2, updates with floorItems now |

*(After column at the end of the sprint. **Nothing in it may be a guess.**)*

---

## 4. The gap US-10.2 leaves on purpose

Finish US-10.2, then play the game again and try `take <the chest's name>`.

**What happened?** ___"There is no item like that"___

**Complete this sentence:**

> A chest is an `Item` now and I still cannot pick one up, because __________we have not changed the game to offer the chest as a item in a room.__________


**Which story owns that, and which of its acceptance criteria?** ___10.3 AC1/AC3___

---

## 5. AFTER — the receipt

### The deletion

```bash
ls src/main/java/dungeonforge/core/RoomContentsIterator.java
grep -rl 'RoomContentsIterator' src/
mvn test
```

**Paste all three.**

```
oneWalkReachesItemsWhereverTheRoomKeepsThem
countingLootNoLongerForgetsTheFloor
removeTakesTheItemOutOfWhicheverCollectionItWasIn
```

**US-10.1's tests were written against a class that no longer exists, and they still pass. In one
sentence: what were they actually asserting?**

They were asserting how the a room's items behave and what happens when an item is added or removed from a floor.
Tests are were asserting against a class/pattern had to change.

### The bug nobody reported

**Read the version of `totalLoot()` you started the week with. What did it count?** ___totalLoot() counts the number of
items in room's chests throughout a floor___

**What did it NOT count?** ___items on the floor, items player picked up or dropped___

**Why was that invisible?** ___totalLoot() was looking in at the chests contents without taking a second search to look 
at the floorItems___

**Paste your before-and-after measurement** — `totalLoot()` with nothing on the floor, then after
dropping two items.

```
before: 0
after : 2
```

**One sentence, and be careful with it: did Iterator FIND this bug?** *(There is a wrong answer
that sounds good.)*

Iterator did not find this bug as it needed to be corrected from a functional standpoint, Iterator just gave us a 
tool to change how the bug was occurring. 

---

## 6. AFTER — what an iterator cannot do

**After US-10.1, how many files still knew a room had two containers?** ___2___

**Name them, and for each one say why `Room.contents()` could not serve it:**

| File | Why not |
|---|---|
| TurnSnapshot| its purpose is to revert a game's state so it needs to know exactly how to undo any changes|
| CompositeIterator|it is trasversing through the whole tree and checks if each node is actually a leaf/child |
| | |

**One of those three still reads the room's collections directly in your finished code. Which,
and is that a failure to finish the refactor? Answer yes or no and defend it.**


**For the other two: what fixed them — a better iterator, or something else?**


---

## 7. AFTER — the honest accounting

### Composite's trade

**Head First puts `add()` on the Component and lets leaves throw (p. 364). You did not.**

**Name one thing a caller cannot write because of that choice.** ___cannot throw a error exception to catch___

**Name one thing that cannot go wrong at run time because of it.** ___any errors will be caught at compile time instead
of runtime because of where add/remove is for us___

**Which would you choose for a library used by strangers? Is that the same answer you gave for
this codebase?**

I would rather use add() on a leaf vs a component because it implies safety and gives us a guard against just compiling 
the code and finding out at runtime that we have an error.


### The two walks

| | walks | means |
|---|---|---|
| `take <name>` |the tree |walks through the tree and through any composites(and their composites if there were any) |
| `loot` | surface level| grabs the items it sees first on its walk, grabs chests not its contents|

**One sentence: what goes wrong if `loot` walks the tree?**

If loot walks the tree then after the chest is taken, loot searches for the items that were in the chest but are now 
still in the chest but the player has the chest, not the floor.

### Leaves

**How many Leaf classes did you change this week?** ___0___

**One sentence on what that number says about the pattern.**

The Iterator and composite pattern work together to uphold the open closed principle, as we can change how the walk is 
taken while not changing the leaves and nodes themselves.

### Retro line

| Pattern | Gave | Took |
|---|---|---|
| Iterator | access to a tree without knowing what containers are in tree|separate containers for chests and floorItems |
| Composite | lets us treat chests as an item too so that a player can take the entire chest instad of just its conents|flexibilty to have chests be treated differently than other items(required method implementation as it implements items now) |

**And: the composite walk yields a container before its contents. Name the player-facing bug
that comes back if you reverse it.**

If we reverse the order of the composite walk we get the chest's contents being taken before a chest and the player will
be unable to pick up a chest just as before as the compositeIterator will skip over the empty chest.
