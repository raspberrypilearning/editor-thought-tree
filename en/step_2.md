## Show the happy tree

The happy tree stays hidden until it receives the `happy mood`{:class="block3events"} message.

## Step 1

Click on the **happy tree sprite**.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 2

Hide the happy tree when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+hide
```

## Step 3

Show the happy tree when it receives `happy mood`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [happy mood v]
+show
```

## Now run your code

Click the **Green Flag** and click on the tree to check that the happy tree appears in its place.

![The happy tree appears when the tree is clicked.](images/step_2.gif){:width="450px"}
