## Mood variable

Store a random number that can be used to choose the tree's mood.

## Step 1

Click on the **tree sprite**.

![tree sprite](images/tree-sprite.png){:width="100px"}

## Step 2

Open **Variables**, then click **Make a Variable**.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 3

Name the variable `choose mood`{:class="block3variables"}.

Select **For all sprites**, then click **OK**.

![Name variable button in Scratch.](images/choose-mood.png){:width="250px"}

## Step 4

Set `choose mood`{:class="block3variables"} to a random number between `1`{:class="block3operators"} and `2`{:class="block3operators"} when the tree is clicked.

```blocks3
when this sprite clicked
+set [choose mood v] to (pick random (1) to (2))
hide
broadcast (happy mood v)
```


## Now run your code

Click the **Green Flag** and click on the tree to check that `choose mood`{:class="block3variables"} is either 1 or 2.

![The variable shows 1 and the happy tree animates.](images/step_7.gif){:width="450px"}

> [!TIP]
>
> A random number can be the same more than once. You might need to click a few times before seeing it change from 1 to 2. 
