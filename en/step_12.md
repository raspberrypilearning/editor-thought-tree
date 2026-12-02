## Choose a thought

A list holds the thoughts, and the code picks one of them at random.

You're still working on the **speech sprite**.

![speech sprite](images/speech-sprite.png){:width="100px"}

## Step 1

Open **Variables**, then click **Make a List**.

![The Make a List button in Scratch.](images/make-a-list.png){:width="250px"}

## Step 2

Name the list `thoughts`{:class="block3variables"}.

Select 'For all sprites', then click **OK**.

## Step 3

Click the **+** button on the list display to add three thoughts.

Write your own, or use these ones.

- It is okay to have a wobbly day.
- Someone is glad you are here today.
- Rest is part of growing too.

![The thoughts list on the stage with three thoughts in it.](images/thoughts-list.png){:width="250px"}

## Step 4

Say the first thought in the list instead of Hello!.

```blocks3
when I receive [happy mood v]
show
say (item (1) of [thoughts v])
```

**Test:** Click the script in the code area.

Check that the speech bubble shows your first thought.

## Step 5

Change the `1` to a random number between `1` and `3`.

```blocks3
when I receive [happy mood v]
show
say (item (pick random (1) to (3)) of [thoughts v])
```

## Step 6

Replace the `3` with a `length of`{:class="block3variables"} block set to `thoughts`{:class="block3variables"}.

```blocks3
when I receive [happy mood v]
show
say (item (pick random (1) to (length of [thoughts v])) of [thoughts v])
```

## Step 7

Open **Variables** and untick `thoughts`{:class="block3variables"} to hide its display.

## Now run your code

Click your script in the code area a few times to check that a different thought appears.

![Different thoughts appear in the speech bubble.](images/step_12.gif){:width="450px"}

> [!TIP]
>
> The list length is the number of thoughts in the list.
>
> Using it here means you can add more thoughts without changing your code.
