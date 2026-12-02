## Show the sad tree

The sad tree works in the same way, with a message of its own.

## Step 1

Click on the **sad tree sprite**.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

## Step 2

Hide the sad tree when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+hide
```

## Step 3

Add a `when I receive`{:class="block3events"} block to the code area, away from your first script.

Click its drop-down and choose **New message**, then name this one `sad mood`{:class="block3events"}.

## Step 4

Show the sad tree when it receives the message.

```blocks3
when I receive [sad mood v]
+show
```

## Now run your code

Click the **Green Flag**, click on the tree, then click your `when I receive`{:class="block3events"} script in the code area to check that the sad tree appears.

![The sad tree appears on the stage.](images/step_3.gif){:width="450px"}
