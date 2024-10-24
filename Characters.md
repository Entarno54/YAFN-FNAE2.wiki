# Adding animations

As you saw in the Example Song Entry, you can set custom character animations, let me show you how its done.

First of all you need animations. Basic animations like "Idle", "SingDown", "SingLeft", "SingRight", "SingUp"
Don't forget, OPPONENT (Dad side player) has left and right sing animations switched.

You either animate them or take them from other person, it's not my business where you get them.

After you've got your animations, you go to game.ReplicatedStorage.Animations.CharacterAnimations and make a CHARACTER folder, where you add basic "Animation" objects, named "Idle", "SingDown", "SingLeft", "SingRight", "SingUp". Custom animations like DODGE, ATTACK and such are also added there.
You simply paste AnimationIds that you published there. **Make sure animations are published on your account, they wont work either way!!!**

![image](https://github.com/user-attachments/assets/e8ed0d9f-2eac-427b-ad62-b159744ac153)

You also need to add **"CharacterName" attribute** to folder you made and specify name of **character from game.ReplicatedStorage.Characters** that will be used. **You gotta add custom character rigs, faced rigs and such there.**

![image](https://github.com/user-attachments/assets/206a942e-3788-49d9-b4c3-a62ab1e9fea6)
