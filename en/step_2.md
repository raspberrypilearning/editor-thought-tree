## Show the happy tree

The happy tree stays hidden until it receives a message.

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

Show the happy tree when it receives a new message called `happy mood`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [happy mood v]
+show
```

> [!TIP]
>
> A broadcast sends a message to every sprite.
>
> If `happy mood`{:class="block3events"} is not in the menu, click **New message** and type the name.

## Now run your code

Click the **Green Flag**, click on the tree, then click your `when I receive`{:class="block3events"} script in the code area to check that the happy tree appears.

![The happy tree appears on the stage.](images/step_2.gif){:width="450px"}
