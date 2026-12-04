## Add a thoughts sprite

A separate sprite holds the speech bubble, so the words stay still while the tree changes costume.

## Step 1

Hover over **Choose a Sprite**, then click **Paint**.

![The Choose a Sprite menu with Paint selected.](images/sprite-paint.png){:width="250px"}

## Step 2

Name the new sprite **thoughts**.

Leave its costume empty.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

## Step 3

Set the sprite's **x** position to `40` and its **y** position to `80`.

![The sprite panel with x set to 40 and y set to 80.](images/thought-position.png){:width="250px"}

## Step 4

Open the **Code** tab.

Say a message for `3` seconds when the thoughts sprite receives `happy mood`{:class="block3events"}.

```blocks3
+when I receive [happy mood v]
+say [Hello!] for (3) seconds
```

## Step 5

Right-click the `when I receive`{:class="block3events"} block and choose **duplicate**, then click in the code area to drop the copy.

![The block menu with duplicate selected.](images/duplicate-script.png){:width="250px"}

## Step 6

Change the message in the copy to `sad mood`{:class="block3events"}.

```blocks3
+when I receive [sad mood v]
+say [Hello!] for (3) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that a speech bubble says Hello! with either tree.

![A speech bubble saying Hello! beside the tree.](images/step_10.gif){:width="450px"}

> [!TIP]
>
> The sprite has an empty costume, so only its speech bubble is visible.
