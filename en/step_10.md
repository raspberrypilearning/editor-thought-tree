## Animate the sad tree

The roots get longer, then the sad tree disappears.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

You're still working on the **sad tree sprite**.

## Step 1

Open the **Costumes** tab and duplicate sad mood2.

## Step 2

Use the **Reshape** tool to make another small change to the roots.

## Step 3

Repeat this until you have `6` costumes.

Make the roots a little longer in each costume.

![Six costumes in the costume list.](images/six-sad-costumes.png){:width="250px"}

## Step 4

Open the **Code** tab.

Remove the `switch costume to`{:class="block3looks"} block from your `sad mood`{:class="block3events"} script.

## Step 5

Change costume five times, with a short wait each time.

```blocks3
when I receive [sad mood v]
show
+repeat (5)
next costume
wait (0.5) seconds
+end
```

## Step 6

Wait `1` second after the loop, then switch back to sad mood.

```blocks3
when I receive [sad mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
+wait (1) seconds
+switch costume to (sad mood v)
```

## Step 7

Broadcast `end of thought`{:class="block3events"} at the end, then hide the sad tree.

```blocks3
when I receive [sad mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (sad mood v)
+broadcast (end of thought v)
+hide
```

## Step 8

Hide the sad tree when it receives `end of thought`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [end of thought v]
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that the roots get longer before it disappears.

![The sad tree's roots get longer, then it disappears.](images/step_10.gif){:width="450px"}
