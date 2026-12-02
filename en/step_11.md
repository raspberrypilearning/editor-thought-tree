## Add a speech sprite

A separate sprite holds the speech bubble, so the words stay still while the tree changes costume.

## Step 1

Hover over **Choose a Sprite**, then click **Paint**.

![The Choose a Sprite menu with Paint selected.](images/sprite-paint.png){:width="250px"}

## Step 2

Name the new sprite **speech**.

Leave its costume empty.

![speech sprite](images/speech-sprite.png){:width="100px"}

## Step 3

Set the sprite's **x** position to `40` and its **y** position to `80`.

![The sprite panel with x set to 40 and y set to 80.](images/speech-position.png){:width="250px"}

## Step 4

Open the **Code** tab.

Clear the speech bubble and hide the sprite when the **Green Flag** is clicked.

Leave the text space in the `say`{:class="block3looks"} block empty.

```blocks3
+when green flag clicked
+say []
+hide
```

## Step 5

Show a message when the speech sprite receives `happy mood`{:class="block3events"}.

Add this as a separate script.

```blocks3
+when I receive [happy mood v]
+show
+say [Hello!]
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that a speech bubble says Hello! while the tree changes costume.

![A speech bubble saying Hello! beside the happy tree.](images/step_11.gif){:width="450px"}

> [!TIP]
>
> The sprite has an empty costume, so only its speech bubble is visible.
>
> It still needs a `show`{:class="block3looks"} block before the bubble appears.
