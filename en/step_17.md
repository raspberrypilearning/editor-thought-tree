## Make the random thought

A random number picks which thought the tree says.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Change the `1` to a random number between `1` and `3`.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (3)) of [thoughts v]) for (3) seconds
```

## Step 2

Replace the `3` with a `length of`{:class="block3variables"} block set to `thoughts`{:class="block3variables"}.

```blocks3
when I receive [happy mood v]
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v]) for (3) seconds
```

## Step 3

Right-click the `when I receive`{:class="block3events"} block and choose **duplicate**, then click in the code area to drop the copy.

![The block menu with duplicate selected.](images/duplicate-script.png){:width="250px"}

## Step 4

Change the message in the copy to `sad mood`{:class="block3events"}.

```blocks3
+when I receive [sad mood v]
+say (item (pick random (1) to (length of [thoughts v])) of [thoughts v]) for (3) seconds
```

## Step 5

Open **Variables** and untick `thoughts`{:class="block3variables"} to hide its display.

## Now run your code

Click the **Green Flag** and click on the tree several times to check that a different thought appears with either tree.

![Different thoughts appear with both trees.](images/step_17.gif){:width="450px"}

> [!TIP]
>
> The list length is the number of thoughts in the list.
>
> Using it here means you can add more thoughts without changing your code.
