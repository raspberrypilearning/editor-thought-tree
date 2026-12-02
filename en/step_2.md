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

Add a `when I receive`{:class="block3events"} block to the code area, away from your first script.

Click its drop-down and choose **New message**.

![The when I receive drop-down with New message.](images/new-message.png){:width="450px"}

## Step 4

Name the message `happy mood`{:class="block3events"}, then click **OK**.

![The New Message window with happy mood typed in.](images/name-message.png){:width="250px"}

## Step 5

Show the happy tree when it receives the message.

```blocks3
when I receive [happy mood v]
+show
```

> [!TIP]
>
> A broadcast sends a message to every sprite at the same time.
>
> The message is how one sprite starts another sprite's code.

## Now run your code

Click the **Green Flag**, click on the tree, then click your `when I receive`{:class="block3events"} script in the code area to check that the happy tree appears.

![The happy tree appears on the stage.](images/step_2.gif){:width="450px"}
