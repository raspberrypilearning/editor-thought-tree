## Animate the happy tree

More costumes make the happy tree move while it is on the stage.

You're still working on the **happy tree sprite**.

![happy tree sprite](images/happy-tree-sprite.png){:width="100px"}

## Step 1

Open the **Costumes** tab and duplicate costume2.

## Step 2

Make a small change to the new costume.

Move or rotate another spiral, and keep the trunk where it is.

## Step 3

Repeat this until you have `6` costumes.

Make each costume a little different from the one before it.

![Six costumes in the costume list.](images/six-happy-costumes.png){:width="250px"}

## Step 4

Open the **Code** tab.

Remove the `switch costume to`{:class="block3looks"} block from your `happy mood`{:class="block3events"} script.

## Step 5

Change costume five times, with a short wait each time.

```blocks3
when I receive [happy mood v]
show
+repeat (5)
next costume
wait (0.5) seconds
+end
```

## Step 6

Wait `1` second after the loop, then switch back to costume1.

```blocks3
when I receive [happy mood v]
show
repeat (5)
next costume
wait (0.5) seconds
end
+wait (1) seconds
+switch costume to (costume1 v)
```

## Step 7

Add a `when I receive`{:class="block3events"} block to the code area, away from your other scripts.

Click its drop-down and choose **New message**, then name this one `end of thought`{:class="block3events"}.

## Step 8

Hide the happy tree when it receives the message.

```blocks3
when I receive [end of thought v]
+hide
```

## Now run your code

Click the **Green Flag** and click on the tree until the happy tree appears, then check that it changes costume five times, waits, and shows costume1 again.

![The happy tree changes through its six costumes.](images/step_8.gif){:width="450px"}

> [!TIP]
>
> There are six costumes.
>
> Five changes take the animation from the first costume to the last one.
