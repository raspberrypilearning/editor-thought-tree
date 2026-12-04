## Show the happy tree

The happy tree stays hidden until it receives the `happy mood`{:class="block3events"} message.

## Step 1

Click on the **happy tree sprite**.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 2

Show the happy tree when it receives `happy mood`{:class="block3events"}.

```blocks3
+when I receive [happy mood v]
+show
```

## Step 3

Hide the happy tree when the **Green Flag** is clicked, so it is ready to appear again.

```blocks3
+when green flag clicked
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until `choose mood`{:class="block3variables"} is `1`, then check that the happy tree appears.

![The happy tree appears when the tree is clicked.](images/step_4.gif){:width="450px"}
