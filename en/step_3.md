## Animate frames

Make a second costume for the happy tree, then swap between the two.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

You're still working on the **happy tree sprite**.

## Step 1

Open the **Costumes** tab.

![The Costumes tab in Scratch.](images/costumes-tab.png){:width="450px"}

## Step 2

Right-click `happy tree1`{:class="block3looks"} and choose **duplicate**.

![Duplicating the happy tree1 costume.](images/duplicate-costume.gif){:width="450px"}

## Step 3

Use the **Select** tool to move the spirals a small amount in the new costume.

![Moving one spiral a small amount in happy tree2.](images/move-spiral.gif){:width="450px"}

## Step 4

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 5

Change costume `10`{:class="block3control"} times, with a short wait each time.

```blocks3
when I receive [happy mood v]
show
+repeat (10)
next costume
wait (0.2) seconds
+end
```

## Now run your code

Click on the tree to check that the happy tree animates.

![The happy tree swaps between its two costumes.](images/step_3.gif){:width="450px"}

> [!TIP]
>
> Change the number in the `repeat`{:class="block3control"} block to make the animation longer or shorter.
