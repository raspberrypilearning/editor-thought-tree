## Choose the mood

Use the random number to decide which mood the tree is in.

![tree sprite](images/tree-sprite.png){:width="100px"}

You're still working on the **tree sprite**.

## Step 1

Add two empty `if then`{:class="block3control"} blocks below `hide`{:class="block3looks"}.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
+if <> then
+end
+if <> then
+end
broadcast (happy mood v)
```

## Step 2

The first block checks whether `choose mood`{:class="block3variables"} is `1`{:class="block3operators"}, and the second checks whether it is `2`{:class="block3operators"}.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
end
if <(choose mood) = (2)> then
end
broadcast (happy mood v)
```

## Step 3

Move the `happy mood`{:class="block3events"} broadcast inside the first `if`{:class="block3control"} block.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
+broadcast (happy mood v)
end
if <(choose mood) = (2)> then
end
```

## Step 4

Add a `broadcast`{:class="block3events"} block to the code area.

Click its drop-down, choose **New message** and name it `sad mood`{:class="block3events"}.

![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

## Step 5

Drag the new broadcast inside the second `if then`{:class="block3control"} block.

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

## Now run your code

Click the **Green Flag**, then click on the tree. When `choose mood`{:class="block3variables"} is 1 the happy tree animates, and when it is 2 the **Stage** is blank. Click the **Green Flag** to bring the tree back.

![The variable shows 1 and the happy tree animates.](images/step_8.gif){:width="450px"}