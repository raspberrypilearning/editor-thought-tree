## End the happy thought

The happy tree sends a message when its animation finishes, then hides itself.

## Step 1

Click on the **happy tree sprite**.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 2

Add a `broadcast`{:class="block3events"} block at the end of your `happy mood`{:class="block3events"} script.

Choose **New message** and name it `end of thought`{:class="block3events"}.

```blocks3
when I receive [happy mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (happy tree1 v)
+broadcast (end of thought v)
```

## Step 3

Hide the happy tree after the broadcast.

```blocks3
when I receive [happy mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (happy tree1 v)
broadcast (end of thought v)
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that it disappears when its animation finishes.

![The happy tree disappears at the end of its animation.](images/step_12.gif){:width="450px"}
