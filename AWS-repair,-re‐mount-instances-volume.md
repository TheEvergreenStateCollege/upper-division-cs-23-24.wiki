## If you ever get logged out of your AWS instance by accidentally changing the firewall setting like me or just so happen to lose your PEM files, these are the 2 only ways to save what you already have, based on my experience of losing my instances 2 times in a row

## Mounting volumes (Only ways to save if you lost a PEM file)
1. Go to your EC2 dashboard (from your instances outside), select `Volumes`, and choose the volume that associates with your instances, in this case, it's my 8gb one
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/68cd39c0-0a1f-439e-9cd3-cfc96e4507b4)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/4f83c8e8-5200-4949-81e5-efdd5ff2778d)

2. In this screen, select `Actions` -> `Detach Volume` -> confirm Detach on the next prompt
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/f0ed9542-69ac-402c-a2c9-41445dda6270)

3. Creates a new instance, after initialization for the instance is finished, it's important to go to the `Storage` section under your instance info and take notes on the root device name. When you reattach the volume, the volume's name must be ***exactly*** the same as the root device name. If it's not then it'll create some kind of error that the volume can't initialize with the instance
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/1707ac46-c2a7-45be-bbbe-9461ab26839c)

4. Detach the volume of the new instance you create. Starting from this process, we'll re-attach our new instances with the old volume. On this same screen where you detach them, choose `Attach Volume`
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/9216577b-1841-4afd-a594-a44a5e2a35ee)

5. You will be greeted with this screen. Choose the new instance you just created. On the device name portion, if they let you choose, choose the root device recommended name (something with `/dev/sda1/`) or if they're not, take note of the root device name on the instance and use that name. Remember, only volumes that are created on a specific region can fit with the instance that stays in the same region as the volume (For example, if the instance is at Ohio US East region then it can only fit with the volume that came from the exact Ohio US East region, if it came from Wakanda then yeah the volume must also came from Wakanda too)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/7aadbe33-59cb-4710-93ce-b15dd2503707)

6. Click on the `Attach volume` button down below, and there you go. Now the volume is already attached to the new instance, just log in to the new instance and try it out!

