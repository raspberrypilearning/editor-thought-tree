## Say a random thought

The thoughts sprite picks one of your thoughts instead of saying Hello!.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Say the first thought in the list instead of Hello!.

```blocks3
when I receive [happy mood v]
say (item (1) of [thoughts v]) for (3) seconds
```

**Test:** Click the script in the code area. Check that the speech bubble shows your first thought.

## Step 2

Change the `1` to a random number between `1` and `3`.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (3)) of [thoughts v]) for (3) seconds
```

## Step 3

Replace the `3` with a `length of`{:class="block3variables"} block set to `thoughts`{:class="block3variables"}.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v]) for (3) seconds
```

## Step 4

Make the same change in your `sad mood`{:class="block3events"} script.

```blocks3
when I receive [sad mood v]
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v]) for (3) seconds
```

## Step 5

Open **Variables** and untick `thoughts`{:class="block3variables"} to hide its display.

## Now run your code

Click the **Green Flag** and click on the tree several times to check that a different thought appears.

![Different thoughts appear in the speech bubble.](images/step_11.gif){:width="450px"}

> [!TIP]
>
> The list length is the number of thoughts in the list.
>
> Using it here means you can add more thoughts without changing your code.
