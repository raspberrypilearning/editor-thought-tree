## Show and hide the tree

Hide the tree when it is clicked, so that another tree can take its place.

The starter project is open beside these instructions, with three tree sprites ready to use.

## Step 1

Click on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 2

Show the tree in front of the other sprites when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+go to [front v] layer
+show
```

## Step 3

Hide the tree when it is clicked.

Add this as a separate script.

```blocks3
+when this sprite clicked
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree to check that it disappears.

![The tree disappears when it is clicked.](images/step_1.gif){:width="450px"}
