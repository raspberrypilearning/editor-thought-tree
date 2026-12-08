## Say something

Make the thoughts sprite say 'hello'.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Add the blocks to say a message for `3`{:class="block3looks"} seconds.

```blocks3
+when I receive [happy mood v]
+say [Hello!] for (3) seconds
```

**Test:** Click the **Green Flag**, then click on the tree until the happy tree appears. The speech bubble covers the tree.

## Step 2

Move the sprite out of the way when the **Green Flag** is clicked.

Type `40`{:class="block3motion"} in the `x`{:class="block3motion"} space and `80`{:class="block3motion"} in the `y`{:class="block3motion"} space, then try other numbers until the bubble sits where you want it.

```blocks3
+when green flag clicked
+go to x: (40) y: (80)
```

## Step 3

Right-click the `when I receive`{:class="block3events"} block and choose **duplicate**, then click in the code area to drop the copy.

![Duplicating the when I receive script.](images/duplicate-script.gif){:width="450px"}

## Step 4

Change the message in the copy to `sad mood`{:class="block3events"}.

```blocks3
+when I receive [sad mood v]
+say [Hello!] for (3) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that a speech bubble says Hello! beside either tree.

![A speech bubble saying Hello! beside the tree.](images/step_14.gif){:width="450px"}
