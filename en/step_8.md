## Animate the sad tree

The sad tree uses the same animation code as the happy tree.

## Step 1

Click on the **happy tree sprite**.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 2

Drag the `when I receive`{:class="block3events"} script from the code area onto the **sad tree** in the sprite list.

This copies the whole script to that sprite.

![A script dragged onto the sad tree in the sprite list.](images/drag-to-sprite.png){:width="450px"}

## Step 3

Click on the **sad tree sprite** to find your copy.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

## Step 4

Change the message in the copied script to `sad mood`{:class="block3events"}, and the costume to sad mood1.

```blocks3
when I receive [sad mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
wait (1) seconds
switch costume to (sad mood1 v)
```

## Step 5

Start the sad tree on sad mood1.

```blocks3
when green flag clicked
hide
+switch costume to (sad mood1 v)
```

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that its roots grow.

![The sad tree's roots grow longer.](images/step_8.gif){:width="450px"}

> [!TIP]
>
> Dragging a script onto a sprite in the sprite list copies it.
>
> The copy keeps its blocks, so only the drop-down choices need changing.
