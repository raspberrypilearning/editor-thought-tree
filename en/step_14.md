## Show the original tree again

The original tree comes back when the thought ends, ready to be clicked again.

## Step 1

Click on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 2

Show this sprite when it receives `end of thought`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [end of thought v]
+show
```

## Now run your code

Click the **Green Flag** and click on the tree to check that the original tree comes back at the end, then click it again for another thought.

![The original tree comes back after the animation.](images/step_14.gif){:width="450px"}
