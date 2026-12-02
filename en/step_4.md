## Choose a number

A random number decides which tree appears.

Click on the **original tree sprite**.

![original tree sprite](images/original-tree-sprite.png){:width="100px"}

## Step 1

Open **Variables**, then click **Make a Variable**.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Name the variable `choose mood`{:class="block3variables"}.

Select 'For all sprites', then click **OK**.

## Step 3

Set `choose mood`{:class="block3variables"} to `1` before the tree hides.

```blocks3
when this sprite clicked
+set [choose mood v] to (1)
hide
```

## Step 4

Change the `1` to a random number between `1` and `2`.

```blocks3
when this sprite clicked
set [choose mood v] to (pick random (1) to (2))
hide
```

## Now run your code

Click the **Green Flag**, then click on the tree a few times to check that the `choose mood`{:class="block3variables"} display shows `1` or `2`.

![The choose mood display on the stage showing the number 2.](images/step_4.gif){:width="450px"}

> [!TIP]
>
> A variable stores a value that can change.
>
> A random number can be the same more than once.
