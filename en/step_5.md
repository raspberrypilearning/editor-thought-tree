## End animation

The happy tree sends a message when the animation finishes, then hides.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

You're still working on the **happy tree sprite**.

## Step 1

Add a `broadcast`{:class="block3events"} block and make a new message called `end`{:class="block3events"}.

## Step 2

Hide the happy tree after the broadcast.

```blocks3
when I receive [happy mood v]
show
repeat (10)
next costume
wait (0.2) seconds
end
+broadcast (end v)
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that it disappears when the animation finishes.

![The happy tree disappears at the end of its animation.](images/step_5.gif){:width="450px"}
