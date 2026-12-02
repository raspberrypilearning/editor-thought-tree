## Choose a mood

A random number decides which message the tree sends.

## Step 1

Click on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 2

Open **Variables**, then click **Make a Variable**.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 3

Name the variable `choose mood`{:class="block3variables"}.

Select 'For all sprites', then click **OK**.

## Step 4

Set `choose mood`{:class="block3variables"} to a random number between `1` and `2` when the tree is clicked.

```blocks3
when this sprite clicked
+set [choose mood v] to (pick random (1) to (2))
hide
broadcast (happy mood v)
```

## Step 5

Add an empty `if then`{:class="block3control"} block below `hide`{:class="block3looks"}.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
+if <> then
+end
broadcast (happy mood v)
```

## Step 6

Check whether `choose mood`{:class="block3variables"} is `1`.

Use an `equals`{:class="block3operators"} block in the condition.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
end
broadcast (happy mood v)
```

## Step 7

Drag your `broadcast`{:class="block3events"} block inside the `if then`{:class="block3control"} block.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
broadcast (happy mood v)
end
```

## Step 8

Add a second `if then`{:class="block3control"} block below the first one.

Check whether `choose mood`{:class="block3variables"} is `2`.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
if <(choose mood) = (1)> then
broadcast (happy mood v)
end
+if <(choose mood) = (2)> then
+end
```

> [!DEBUG]
>
> Check that the second `if then`{:class="block3control"} block is below the first one.
>
> It should not be inside it.

## Step 9

Add a `broadcast`{:class="block3events"} block inside the second `if then`{:class="block3control"} block.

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

![The variable shows 1 and the happy tree animates.](images/step_5.gif){:width="450px"}

> [!TIP]
>
> A variable stores a value that can change.
>
> A random number can be the same more than once.
