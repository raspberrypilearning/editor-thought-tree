## Choose the mood

TO DO!!!
figure out when to add sad move and show to the sad move sptite - needs to happen before this step so that this step does somehting. 

Use the random number to decide which mood the tree is in.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

You're still working on the **original tree sprite**.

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

The first block checks whether `choose mood`{:class="block3variables"} is `1`, and the second checks `if`{:class="block3control"} it is equal to `2`.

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

Move the `happy mood`{:class="block3events"} broadcast inside the firsts `if`{:class="block3control"} block.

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

Make a second broadcast and add it to the other `if`{:class="block3control"} block. 

Choose **New message** and name it `sad mood`{:class="block3events"}.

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

Click the **Green Flag** and click on the tree until `choose mood`{:class="block3variables"} is `1`, then check that the happy tree animates.

![The variable shows 1 and the happy tree animates.](images/step_6.gif){:width="450px"}