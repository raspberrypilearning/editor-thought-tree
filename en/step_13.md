## End the sad thought

The sad tree ends its animation the same way.

## Step 1

Click on the **sad tree sprite**.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

## Step 2

Broadcast `end of thought`{:class="block3events"} at the end of your `sad mood`{:class="block3events"} script.

```blocks3
when I receive [sad mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (sad mood1 v)
+broadcast (end of thought v)
```

## Step 3

Hide the sad tree after the broadcast.

```blocks3
when I receive [sad mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (sad mood1 v)
broadcast (end of thought v)
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that it disappears when its animation finishes.

![The sad tree disappears at the end of its animation.](images/step_13.gif){:width="450px"}
