# If you ever get logged out of your AWS instance by accidentally changing the firewall setting like me or just so happen to lose your PEM files, these are the 2 only ways to save what you already have, based on the experience of someone losing their instances 2 times in a row, yeah that's totally not me...

## Mounting volumes (The only way to save if you lost a PEM file)
1. Go to your EC2 dashboard (from your instances outside), select `Volumes`, and choose the volume that associates with your instances, in this case, it's my 8gb one

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/68cd39c0-0a1f-439e-9cd3-cfc96e4507b4)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/4f83c8e8-5200-4949-81e5-efdd5ff2778d)

2. In this screen, select `Actions` -> `Detach Volume` -> confirm Detach on the next prompt

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/f0ed9542-69ac-402c-a2c9-41445dda6270)

3. Creates a new instance, after initialization for the example is finished, it's important to go to the `Storage` section under your instance info and take notes on the root device name. When you reattach the volume, the volume's name must be ***exactly*** the same as the root device name. If it's not then it'll create some kind of error that the volume can't initialize with the instance

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/1707ac46-c2a7-45be-bbbe-9461ab26839c)

4. Detach the volume of the new instance you create. Starting from this process, we'll re-attach our new instances with the old volume. On this same screen where you detach them, choose `Attach Volume`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/9216577b-1841-4afd-a594-a44a5e2a35ee)

5. You will be greeted with this screen. You can choose the new instance you just created. On the device name portion, if they let you choose, choose the root device recommended name (something with `/dev/sda1/`) or if they're not, take note of the root device name on the instance and use that name. Remember, only volumes that are created on a specific region can fit with the instance that stays in the same region as the volume (For example, if the instance is at Ohio US East region then it can only fit with the volume that came from the exact Ohio US East region if it came from Wakanda then yeah the volume must also came from Wakanda too)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/7aadbe33-59cb-4710-93ce-b15dd2503707)

6. Click on the `Attach volume` button down below, and there you go. Now the volume is already attached to the new instance, just log in to the new instance and try it out!

## Assign a session manager (The only way to save if you misconfigured your firewall)
***[Another video I found that talks about how to do this step, albeit not very extensive, just to help you get the general idea of what you expect to do](https://www.youtube.com/watch?v=SwSEmvWMuMU)***

Before I start this, I just want to point out that the firewall can become a dangerous trap if you don't use it correctly. In my experience, I heard some people say that in this case, re-attaching the volume might work, even ChatGPT also somewhat said the same. But it was a false positive. You can't recover this just by switching volumes. It looks like the firewall command (`sudo ufw`) has been hardwired to the volume, which makes the volume essentially locked or "bricked" in my definition, the same way as if you have a corrupt drive, that's all. If you follow the instructions for creating an NGINX server around weeks 6-7, they don't explicitly say that you need to open an SSH port when you first use it, which is crucial for logging in. This fix will show you how to remove the firewall temporarily to gain access, however, if you still want to use it, remember to add the port for the SSH by using either `sudo ufw allow 22` or `sudo ufw allow ssh`

1. Go to your instance, then go to `Actions` -> `Security` -> `Modify IAM roles`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/d395d828-0622-4f76-b0a1-79e090da853f)

2. Press `Create new IAM role`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/944f5753-f9f4-4c91-ba1c-3f862456a226)

3. Press `Create role`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/237f8d37-7c3a-4f05-8b9b-36aff521576f)

4. Leave everything default but select `EC2` in the use case, then choose `EC2 Role for AWS Systems Manager` right next after you choose EC2

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/6ac608ea-6a62-427c-9701-a094961597b6)

5. For the next step, just click `Continue`, leave everything default until you see this screen, give it a name, scroll down, and choose `Create Role` when you see it

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/c94be75f-eaae-44d2-a7f4-a7cae272a346)

6. There, now you have a role that shows up in this portion

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/853fe216-3587-41da-870b-13190bea37ac)

7. Went back to the previous `Modify IAM roles` screen, select the role that you just created, and click `Update IAM roles`. It should now show up on your instance at this line

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/8880364b-1143-43d1-9da7-df046a34d66e)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/577853f6-f541-4f9e-8afc-0da5cc5aa65f)

Now you need to assign yourself as a Host, it's something like setting yourself as an admin so that you can manage your server as a higher-up. To do so, follow these steps

1. Go to the [System Manager](https://us-west-2.console.aws.amazon.com/systems-manager/quick-setup?region=us-west-2#) on your AWS. You need to be able to assign yourself as a host to authorize yourself with the instance. Then choose `Create`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/6592164e-5894-4c76-ad18-cff04bed7f8b)

2. Choose 'Create' at `Host Management`, leave everything by default then scroll down and press 'Create'

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/26a25c96-ffe6-4616-aaa7-5fa39b6a620c)

3. The process will take a long time, mostly at the `Collect Inventory` part because it tries to sync with what you have inside your instances. Presumably, it will take around 30 min to an hour and it could be longer but it could also be shorter. The only way to know is that when you refresh the page and the association status shows a full 5/5 green success

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/63c7cb48-6d1e-46f0-8ed1-fa42e6459168)

4. After it shows up, go back to your instances info screen, select 'connect', and check in the `Session Manager` portion, you should have a screen like this. The last thing is to connect by pressing `Connect`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/acab4afb-83cb-4075-862d-c3f413a47b48)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/38a944a7-ac20-4d7f-a97a-670a45fec571)

5. When you get in, you'll be greeted with some kind of bash shell like this. Using `pwd`, you will find the location of the terminal at `/var/snap/amazon-ssm-agent/7628` or probably any number. Because this is some kind of a "proxy" that connects you to the server in a different way through this agent, you can't access what's inside your volume in general, in my case, that's how I understand it. But you still can execute `sudo` commands related to changing server infrastructure, including your firewall if you turn it on.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/798ef465-bc85-4029-9220-05fbb1e731ea)

6. From here, you can change your firewall, either by including the SSH port as I said before or just disable it by `sudo ufw disable` like in this case. To verify that it works, you can use `sudo ufw status`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/28923853-fb43-46a6-be85-912ce276c41e)

7. You're finished. You can't continue to find anything here, even your files, since it's just an agent. The only thing left is to terminate the session and log in again using ssh or whatever other method you have. And there you go, just...remember to take note to open an SSH port every time you enable the firewall, or else your life will become very miserable like the person writing this wiki trying to find a way to do so at 2 am on a random Tuesday