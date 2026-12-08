## Say something

A separate sprite holds the speech bubble, so the words stay still while the tree changes costume.

## Step 1

Hover over **Choose a Sprite**, then click **Paint**.

![The Choose a Sprite menu with Paint selected.](images/sprite-paint.png){:width="250px"}

## Step 2

Name the new sprite **thoughts**.

![The sprite name field with thoughts typed in.](images/renamethoughts.png){:width="250px"}

> [!TIP]
>
> The sprite has an empty costume, so only its speech bubble will be visible.

## Step 3

![thoughts sprite](images/thought-sprite.png){:width="100px"}

Add the blocks to say a message for `2`{:class="block3looks"} seconds.

```blocks3
when I receive [happy mood v]
say [Hello!] for (2) seconds
```

**Test:** Click the **Green Flag**, then click on the tree until the happy tree appears. The speech bubble covers the tree.

## Step 4

Move the sprite out of the way when the **Green Flag** is clicked.

Type `40`{:class="block3motion"} in the `x`{:class="block3motion"} space and `80`{:class="block3motion"} in the `y`{:class="block3motion"} space, then try other numbers until the bubble sits where you want it.

```blocks3
when green flag clicked
go to x: (40) y: (80)
```

## Step 5

Right-click the `when I receive`{:class="block3events"} block and choose **duplicate**, then click in the code area to drop the copy.

![Duplicating the when I receive script.](images/duplicate-script.gif){:width="450px"}

## Step 6

Change the message in the copy to `sad mood`{:class="block3events"}.

```blocks3
when I receive [sad mood v]
say [Hello!] for (2) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that a speech bubble says Hello! beside either tree.

![A speech bubble saying Hello! beside the tree.](images/step_11.gif){:width="450px"}
