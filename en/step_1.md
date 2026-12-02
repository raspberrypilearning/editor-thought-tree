## Show and hide the tree

Hide the tree when it is clicked, so that another tree can take its place.

The starter project is open beside these instructions, with three tree sprites ready to use.

## Step 1

Click on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 2

Hide the tree when it is clicked.

```blocks3
+when this sprite clicked
+hide
```

## Step 3

Show the tree again when the **Green Flag** is clicked.

Add this as a separate script.

```blocks3
+when green flag clicked
+show
```

## Step 4

Add a `broadcast`{:class="block3events"} block below `hide`{:class="block3looks"}.

Click its drop-down and choose **New message**.

![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

## Step 5

Name the message `happy mood`{:class="block3events"}, then click **OK**.

![The New Message window with happy mood typed in.](images/name-message.png){:width="250px"}

```blocks3
when this sprite clicked
hide
+broadcast (happy mood v)
```

## Now run your code

Click the **Green Flag** and click on the tree to check that it disappears, then click the **Green Flag** again to bring it back.

![The tree disappears when it is clicked.](images/step_1.gif){:width="450px"}

> [!TIP]
>
> A broadcast sends a message to every sprite at the same time.
>
> Nothing is listening for `happy mood`{:class="block3events"} yet, so the next step adds a sprite that is.
