## Show the sad tree

The sad tree works like the happy tree, with a message of its own.

## Step 1

Click on the **sad tree sprite**.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

## Step 2

Show the sad tree when it receives `sad mood`{:class="block3events"}.

```blocks3
+when I receive [sad mood v]
+show
```

## Step 3

Hide the sad tree when the **Green Flag** is clicked, so it is ready to appear again.

```blocks3
+when green flag clicked
+hide
```

## Step 4

Open **Variables** and untick `choose mood`{:class="block3variables"} to hide its display, now that choosing a mood works.

![The choose mood checkbox unticked in the Variables palette.](images/tickchosemood.png){:width="250px"}

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears in place of the tree.

![The sad tree appears when the tree is clicked.](images/step_9.gif){:width="450px"}
