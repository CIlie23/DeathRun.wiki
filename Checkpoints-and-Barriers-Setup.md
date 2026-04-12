# Welcome To Checkpoints and Barriers Setup 101!

Here you will learn everything about Checkpoints and Barriers!

### Table of contents:
   * [What is a Barrier](#what-is-a-barrier)
     + [Create Barrier](#create-barrier)
   * [What is a Checkpoint](#create-barrier) 
     + [Checkpoints](#checkpoints)
     + [Deleting a Checkpoint](#checkpoints)

## What is a Barrier
The barrier is, you guessed it, a wall that keeps the players from starting out the run earlier than anyone else! You can use any blocks the barrier and you can make it as big as you wish and you can even make it in any direction! You should have gotten used to this by now, you'll need WorldEdit.

### Create Barrier
![CreateBarrier](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/createBarrier.gif)

1.Select the area you want to turn into a barrier with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go!

2.Type the following command:
```
/dr setbarrier
```
## What is a Checkpoint
A checkpoint is that line that save's a player's progress and every time they die, they get teleported to the checkpoint. The checkpoint doesn't always have to be just a line, it can also be a [Nether Portal](https://minecraft.wiki/w/Nether_Portal) and the setup is the same!

### Checkpoints
![Checkpoint](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/checkpoint.gif)

Here you will learn how to setup checkpoints!

1. View available checkpoints:
```
/dr cp list - lists the available checkpoints
```
2. Teleport to a checkpoint:
```
/dr cp tp <id> - teleports you to a specific checkpoint, alternatively you can click [TELEPORT]
```
3. Change the checkpoint order:
```
/dr cp setorder <id> <position> - changes the order of checkpoints
```
4. Move a checkpoint to your current location:
```
/dr cp move <id> - moves a checkpoint to your current location
```
5. Delete a checkpoint:
```
/dr cp delete <id> - deletes a specific checkpoint, alternatively you can click [DELETE]
```

### Deleting a Checkpoint
As mentioned above, you can teleport to and delete a checkpoint through the chat interface so you don't have to type the same commands thousands of times.

![TP&DELaLine](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/teleportingToAndDeletingPoint.gif)