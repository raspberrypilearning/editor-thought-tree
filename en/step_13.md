## Make the random thought

A random number picks which thought the tree says.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Change the `1`{:class="block3variables"} to a random number between `1`{:class="block3operators"} and `3`{:class="block3operators"}.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (3)) of [thoughts list v]) for (2) seconds
```

## Step 2

Replace the `3`{:class="block3operators"} with a `length of`{:class="block3variables"} block set to `thoughts list`{:class="block3variables"}.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (length of [thoughts list v])) of [thoughts list v]) for (2) seconds
```

## Step 3

Make the same change in your `sad mood`{:class="block3events"} script.

```blocks3
when I receive [sad mood v]
say (item (pick random (1) to (length of [thoughts list v])) of [thoughts list v]) for (2) seconds
```

## Step 4

Open **Variables** and untick `thoughts list`{:class="block3variables"} to hide its display.

![The thoughts checkbox unticked in the Variables palette.](images/tickthoughts.png){:width="250px"}

## Now run your code

Click the **Green Flag** and click on the tree several times to check that a different thought appears with either tree.

![Different thoughts appear with both trees.](images/step_13.png){:width="450px"}

> [!TIP]
>
> The list length is the number of thoughts in the list.
>
> Using it here means you can add more thoughts without changing your code.
