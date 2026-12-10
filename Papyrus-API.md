# PapyrusVM Script API

`PapyrusVM` is the Papyrus script that OpenPapyrus adds for working with the VM itself: stack IDs and parallel stacks. Everything in it is a `global native` function, so you call it as `PapyrusVM.FunctionName()`.

> **Use with caution.** These functions are powerful and can make scripts behave in ways ordinary Papyrus does not. Whether that is a good thing or bad thing comes down to the script that wields this logic. Read the notes on each function before using it.
> For multi-threading in particular, it is best to familiarize with how Papyrus handles multiple script events in thread-safe ways. A good resource to reference is https://fallout.wiki/wiki/Resource:Creation_Kit/Threading_Notes_(Papyrus)

## API versions

Every function is marked with the API version that introduced it. New functions only ever raise the version.

| API | Functions added |
|---|---|
| 1 | `GetPapyrusVMVersion`, `MyStackID`, `ShallowClone` |

## Function index

| Function | Since | Summary |
|---|---|---|
| [GetPapyrusVMVersion](#getpapyrusvmversion) | 1 | Returns the API version. Use it to detect the mod. |
| [MyStackID](#mystackid) | 1 | Returns the stack ID of the calling script. |
| [ShallowClone](#shallowclone) | 1 | Splits the calling function into two copies that run in parallel. |

---

## Information

### GetPapyrusVMVersion

Returns the current PapyrusVM API version. Use this to check that the mod is installed and new enough.

```papyrus
int Function GetPapyrusVMVersion() global native
```

**Available since API:** 1

**Parameters:** none

**Returns:** the API version as an `int`. The current version is `1`. If the mod is not installed, the call returns `0`.

**Notes**
- Check for the version you need with `>=`, not `==`, so your script keeps working when the API grows.

**Examples**

Check that the mod is installed:

```papyrus
Bool Function IsPapyrusVMAvailable() global
    return PapyrusVM.GetPapyrusVMVersion() >= 1
EndFunction
```

Fall back to normal Papyrus when the mod is missing:

```papyrus
If PapyrusVM.GetPapyrusVMVersion() >= 1
    ; use the parallel path
Else
    ; serial fallback
EndIf
```

---

### MyStackID

Returns the stack ID of the script event that calls it. Every running script event is a stack with its own ID, so this tells you which one you are on.

```papyrus
int Function MyStackID() global native
```

**Available since API:** 1

**Parameters:** none

**Returns:** the caller's stack ID as an `int`. Papyrus treats stack IDs as signed, so a negative ID is possible and valid. OpenPapyrus never uses `0` as a stack ID.

**Notes**
- The ID identifies the stack only while it is running. Do not store it long term or use it as a save key. IDs can be reused after a stack ends.

**Examples**

Tag a log line with the stack that wrote it:

```papyrus
Function LogWithStack(String asMessage) global
    Debug.Trace("[stack " + PapyrusVM.MyStackID() + "] " + asMessage)
EndFunction
```

---

## Multi-Threading

It is best to read up on Papyrus multi-threading to get the best out of the multi-threading APIs. As a general rule of thumb:

- Only one script event can run on an object at a time. Objects are locked to a specific script event/stack, and all other script events must wait their turn

```papyrus
ScriptName MyScript 

Function MyMemberFunction() 
 ; Any script in here claims the object lock. No other script can run a non-global function for this `self` object
 ; While this script runs.
 
EndFunction

Function MyGlobalFunction() global
 ; Any script in here has no object to lock. If the script event was previously holding an object lock, it is released
 ; Any number of script events can simultaneously run in here
EndFunction
```

- A script only releases its lock when calling to a function with a different or empty `self`, or when it returns

```papyrus
ScriptName MyScript
Function MyMemberFunction
  Utility.Wait(5) ; Script event releases its lock on `MyScript` object during this latent wait
  ; Script event reclaims its lock upon `Wait` return. If a different event claims the lock, it will queue and wait

  ; GetFormFromFile is "fast". The script event can release its lock, call the function, then reclaim its lock before 
  ; another script event can claim it. With OpenPapyrus, this is not a guarantee to rely on
  Form myForm = Game.GetFormFromFile(0x7) 

  ; Implicit return. If the event is returning to a caller with a different `self`, the lock is released here
  ; If the event is finished, it also releases its lock
EndFunction 
```

```papyrus
Function MyTerribleLoop
   ; Terrible function. This infinite loop permanently locks out all other script events from claiming
   ; `self` object lock, so those events are forever stuck
   While True
       Int i = 0
   Endwhile
EndFunction
```

```papyrus
Function MyGoodLoop
   ; Better function. The wait release the lock long enough for other events to run without getting stuck
   ; Although in general, polling loops like this are best done with `RegisterForUpdate` vanilla function
   While True
      ; Some logic 
      Utility.wait(1) ; Releases lock long enough to let other events in
   endwhile
EndFunction
```

### ShallowClone

Splits the calling function into two copies that run in parallel. The clone starts at the same position in the same function, with a copy of that function's variables. This is a shallow clone, not a full deep-copy. The clone dies when that function returns.

```papyrus
int Function ShallowClone() global native
```

**Available since API:** 1

**Parameters:** none

**Returns:**

| Value | Meaning |
|---|---|
| `0` | You are the clone. |
| greater than `0` or less than `0`, but not `-1` | You are the original. The value is the clone's stack ID. |
| `-1` | The clone could not be created. Only the original continues. |

**How it works**
- Only the function that calls `ShallowClone` is copied: its local variables and where it currently is. The callers further up the call chain are not copied.
- When that function returns, the clone ends. Nothing receives its return value, and it does not continue into the original's callers.
- Variables are copied by value. Objects and arrays are shared references, so the original and every clone work on the same arrays and objects.
- After the call, both copies run in parallel on separate stacks. In general the clone is the first to return from the call, but do not rely on the order.

**When it returns `-1`**
- The calling stack is an initializer (Property initializer function, or `OnInit` function). Non-clonable due to safety concerns around object initialization
- The stack is frozen. This should never happen, but is here as a safety measure
- The VM could not allocate the new stack or its frames, often due to memory constraints under very very large VM load. Should rarely occur

Always handle `-1`. A common fallback is to do the clone's work serially in the original.

**Notes**
- Both the caller and clone stacks are treated as completely normal script events
- Papyrus Engine locks objects so only a single script event can run a member function on a particular object at a time. The clone and caller continue to respect this, so true parallelization requires logic running on a `global` function. There is still concurrent speedups within member functions, but object locks stay respected so the benefits are much less

**Examples**

Fan out one clone per item, with a serial fallback, then wait for every clone to finish:

```papyrus
Function ProcessAll(Form[] akItems, Int[] aiDone) global
    Int count = akItems.Length
    Int index = 0
    Int cloneResult

    ; ---- Fan out: one clone per item. Robust and will works even if PapyrusVM is uninstalled mid-way through the logic
    ; at the cost of running the logic serially
    While index < count
        ; Initial value of "error" in case PapyrusVM is uninstalled or not available mid-way through
        cloneResult = -1;
        If PapyrusVM.GetPapyrusVMVersion() >= 1
            cloneResult = PapyrusVM.ShallowClone()
        EndIf

        If cloneResult == 0
            ; I am the clone. `index` is the item that was being started
            ProcessOne(akItems[index])
            aiDone[index] = 1
            Return ; the clone dies here
        ElseIf cloneResult == -1
            ; No clone available: do the work serially in the original
            ProcessOne(akItems[index])
            aiDone[index] = 1
        Else
            ; I am the original caller. Do any original caller logic here
        EndIf

        index += 1 ; Only serial processing and original caller repeat the loop
    EndWhile

    ; ---- Await for the clones to complete: only the original gets here
    Int cursor = 0
    While cursor < count
        If aiDone[cursor] != 0
            cursor += 1
        Else
            ; Papyrus locks this `self` to the parent caller. Clone stacks are unable to enter and set `aiDone`
            ; We must use `Wait` to release the lock long enough for the clone stacks to claim it, and
            ; set `aiDone` in the while loop
            Utility.Wait(0.05)
        EndIf
    EndWhile
EndFunction

Function ProcessOne(Form akItem) global
    ; the work for a single item.
    ; As a global function, this has no object lock to wait on. All clones run parallel in here
EndFunction
```

Run a one-off task in the background without waiting for it:

```papyrus
Function DoSlowThing() global
    Int cloneResult = PapyrusVM.ShallowClone()

    If cloneResult == 0
        ; clone: do the slow work, then end
        SlowWork()
        Return
    EndIf

    ; original (or clone failed): carry on immediately.
    ; If cloneResult is -1 the work was not started. Decide whether to run it here
EndFunction

Function SlowWork() global
EndFunction
```