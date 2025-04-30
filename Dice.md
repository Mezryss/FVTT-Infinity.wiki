The following Dice conventions are available in the system.

## Combat Dice

Combat dice are added to the system as `dN`. To roll combat dice manually, you simply need to `/roll 5dN`. The dice expressions also accept modifiers, so you could do `/roll 3dN+2`.

The chat message will total your 1s, 2s, and 6s. 3–5 will be ignored. 6s will additionally tally the Effects they add, separate from the number they add to the roll total.

<img width="312" alt="image" src="https://github.com/user-attachments/assets/ad70e5dc-09a8-4418-8be1-1fc1a618a43a" />

You can even include multiple sets of dNs into one roll. For example, if you made an attack with a "3+2N" weapon, and have a damage bonus of "+1N", you could roll `3+2dN+1dN` for the following:

<img width="309" alt="image" src="https://github.com/user-attachments/assets/54f63237-510c-44ae-bf27-02cbabdc02ee" />

## D20 Pools

Rolling pools of d20s can also be done manually. To do this, roll one of:

### `/roll 3d20inf.13`
Rolls 3d20, counting successes for any results <= **13**.
Rolls of **1** will count as two successes.
Complications will count on a **20**.

### `/roll 3d20inf.13.3`
Rolls 3d20, counting successes for any results <= **13**.
Rolls of **3** or less will count as two successes.
Complications will count on a **20**.

### `/roll 2d20inf.13.3.18`
Rolls 2d20, counting successes for any results <= **13**.
Rolls of **3** or less will count as two successes.
Complications will count on **18** or higher.

<img width="307" alt="image" src="https://github.com/user-attachments/assets/a55788d9-8a89-4a8b-b1c9-7a778ff8685e" />
