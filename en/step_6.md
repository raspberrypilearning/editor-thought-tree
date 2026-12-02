## Show the sad tree

The sad tree works like the happy tree, with a message of its own.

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

Show the sad tree when it receives `sad mood`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [sad mood v]
+show
```

## Step 4

Open **Variables** and untick `choose mood`{:class="block3variables"} to hide its display.

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears in place of the original tree.

![The sad tree appears when the tree is clicked.](images/step_6.gif){:width="450px"}
