## Choose the sad tree

The number `2` sends the `sad mood`{:class="block3events"} message.

You're still working on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 1

Add a second empty `if then`{:class="block3control"} block below the first one.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
broadcast (happy mood v)
end
+if <> then
+end
```

> [!DEBUG]
>
> Check that the second `if then`{:class="block3control"} block is below the first one.
>
> It should not be inside it.

## Step 2

Check whether `choose mood`{:class="block3variables"} is `2`.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
broadcast (happy mood v)
end
if <(choose mood) = (2)> then
end
```

## Step 3

Broadcast `sad mood`{:class="block3events"} inside the second `if then`{:class="block3control"} block.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
broadcast (happy mood v)
end
if <(choose mood) = (2)> then
+broadcast (sad mood v)
end
```

## Step 4

Open **Variables** and untick `choose mood`{:class="block3variables"} to hide its display.

## Now run your code

Click the **Green Flag** and click on the tree to check that either the happy tree or the sad tree appears, then click the **Green Flag** again to try for the other one.

![The happy tree appears, then the sad tree appears.](images/step_6.gif){:width="450px"}
