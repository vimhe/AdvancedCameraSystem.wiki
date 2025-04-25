Welcome to the AdvancedCameraSystem wiki!

# How to  run example project .

 1.  Buy plugins "ACT Camera System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "AdvancedCameraSystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "AdvancedCameraSystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/83fc2a61-9902-4dfb-a636-6dce270d7b09)

# How to configuring camera system

1.Play Level Sequencer

Find DT_CameraSequence, Add Level Sequence

![image](https://github.com/user-attachments/assets/5bc9269b-928e-4b28-bd9a-6fabb70d2207)

Call ZPlayerCameraManager.PlaySequence Function.

![image](https://github.com/user-attachments/assets/2885b045-3efb-4803-aad1-0022ef62a75f)

2.Config Camera Param

![image](https://github.com/user-attachments/assets/dac49411-878f-4fe2-a543-d0e308e15d8b)

Default Camera Param is Idle ,  When Speed > 0 Camera Param is Walk  

3. Config Ability Camera 

Add Camera State Param, and ANS_ChangeCameraParam notify state

![image](https://github.com/user-attachments/assets/a5b5e04e-8648-4126-b853-789d9f21dd09)

![image](https://github.com/user-attachments/assets/77211f24-0a0d-468d-bddb-4c2e2324552d)

# How to Configuring the combat system

document : https://github.com/vimhe/AdvancedEnemyAI/wiki

# How to add character ability 

document : https://github.com/vimhe/AdvancedAbilitySystem/wiki

# How to add one projectile.

document : https://github.com/vimhe/ProjectileSystem/wiki

# Blueprint Description

* Assets: Character,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage,Projectile
* Config: Character,Projectile
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/JYu9n6HUCpg)