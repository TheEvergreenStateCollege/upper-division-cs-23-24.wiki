## If you ever get logged out of your AWS instance by accidentally changing the firewall setting like me or just so happen to lose your PEM files, these are the 2 only ways to save what you already have, based on my experience of losing my instances 2 times in a row

## Mounting volumes (Only ways to save if you lost a PEM file)
1. Go to your EC2 dashboard (from your instances outside), select `Volumes`, and choose the volume that associates to to your instances, in this case it's my 8gb one
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/68cd39c0-0a1f-439e-9cd3-cfc96e4507b4)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/4f83c8e8-5200-4949-81e5-efdd5ff2778d)

2. In this screen, select `Actions` -> `Detach Volume` -> confirm Detach on the next prompt
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114690470/f0ed9542-69ac-402c-a2c9-41445dda6270)

