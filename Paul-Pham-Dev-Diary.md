# Paul Pham Dev Diary

## 6 April 2024 - Saturday

I picked up a 850 W power supply from Best Buy for about $96 because reviews online I read
stated that the nVidia RTX 3080 might require up to 750 W at peak consumption during machine learning training tasks.

I powered off the machine to install the GPU into the PCIe slot.
I couldn't find a separate space to mount the Corsair supply, since the existing no-name brand power supply is
already taking up the usual space. So it's just hanging out on the carpet next to the open ATX case, which is
dodgy long-term but okay for now as long as I move carefully around it and don't let cats or balloons into the office.

<img width="400" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/b7a1965a-a5bd-44a6-a3b4-cdc8cb2f68ef" />

An anti-static mat, or cannibalizing an empty Dell ATX case from the Physical Computing Lab would work better for a later
step when we productionize this.



[I followed this article on installing latest NVIDIA drivers on ubuntu.](https://ubuntu.com/server/docs/nvidia-drivers-installation)

Here is the command-history of how I detected what NVIDIA device was available,
and which drivers and utils I installed.

```
20014  nvidia-detector
20015  sudo nvidia-detector
20016  dmesg | grep NVIDIA
20017  sudo dmesg | grep NVIDIA
20018  sudo dmesg | grep nvidia
20019  cat /proc/driver/nvidia/version
20020  sudo ubuntu-drivers list --gpgpu
20021  sudo ubuntu-drivers install --gpgpu
20022  man ascii
20023  sudo ubuntu-drivers install --gpgpu
20024  sudo nvidia-detector
20025  sudo dmesg
20026  sudo dmesg | grep -i nvidia
20027  sudo reboot
20028  sudo nvidia-detector
20029  sudo ubuntu-drivers list --gpgpu
20030  sudo ubuntu-drivers install --gpgpu nvidia:550
20031  sudo ubuntu-drivers install --gpgpu nvidia:550-server
20032  sudo ubuntu-drivers install nvidia-utils-550-server
20033  sudo apt install nvidia-utils-550-server
20034  history | less
```

The detector utility told me which version of hardware driver I needed (I think)

```
$ sudo nvidia-detector
nvidia-driver-550
```

After installing the drivers, I got kernel messages making it seem like the hardware was detected.

```
s$ sudo dmesg | grep -i "nvidia"
[    1.330136] nouveau 0000:01:00.0: NVIDIA GA102 (b72000a1)
[    4.533535] input: HDA NVidia HDMI/DP,pcm=3 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input11
[    4.533560] input: HDA NVidia HDMI/DP,pcm=7 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input12
[    4.533583] input: HDA NVidia HDMI/DP,pcm=8 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input13
[    4.533601] input: HDA NVidia HDMI/DP,pcm=9 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input14
[    4.533664] input: HDA NVidia HDMI/DP,pcm=10 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input15
[    4.533687] input: HDA NVidia HDMI/DP,pcm=11 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input16
[    4.533704] input: HDA NVidia HDMI/DP,pcm=12 as /devices/pci0000:00/0000:00:01.0/0000:01:00.1/sound/card1/input17
[    4.735486] audit: type=1400 audit(1712441626.747:7): apparmor="STATUS" operation="profile_load" profile="unconfined" name="nvidia_modprobe" pid=1081 comm="apparmor_parser"
[    4.735506] audit: type=1400 audit(1712441626.747:8): apparmor="STATUS" operation="profile_load" profile="unconfined" name="nvidia_modprobe//kmod" pid=1081 comm="apparmor_parser"
[   15.163709] audit: type=1400 audit(1712441637.175:137): apparmor="STATUS" operation="profile_replace" info="same as current profile, skipping" profile="unconfined" name="nvidia_modprobe" pid=1932 comm="apparmor_parser"
```

However, `nvidia-smi` which is a utility I've used in the past to see which GPUs are detectable for, e.g. Pytorch and general-purpose compute,
shows nothing.
```
$ sudo nvidia-smi -a
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver. Make sure that the latest NVIDIA driver is installed and running.
```

Time to reboot.

## 26 March 2024 - Tuesday

I started reading Chapters 1 and 2 of Sebastian Rashka's "Build a Large Language Model (LLM) from Scratch)
published by Manning.

There is no code in Chapter 1, just a brief introduction to how artificial intelligence is related to
other terms that have become popular in computation:

* machine learning
* deep learning
* generative AI

I agree with most of the definitions, and the Venn diagrams are helpful.

How are Large Language Models related to Generative Pre-trained Transformers?
Are both AI *systems*, in the sense that they are a data structure which
represents trained weights and parameters (the model), as well as algorithms which builds
that model from an input training dataset and then uses the model to perform inference tasks?

Is inference the same as running the model in reverse with randomness to do the generative part?

Where does the randomness come from?

According to Rashka, there are LLMs which are not GPTs, and vice versa,
so that neither one is a proper subset of the other. I remain skeptical and will keep
looking for examples.

Other useful demos to get students in the right frame of mind:

* MNIST demo of handwritten digit recognition, to generate and visualize a neural network
* Eleven Labs, or whichever zero-shot TTS voice offshoot I tried this summer, that grew out of a paper I tried to read

Some questions I want to explore tomorrow are related to the parameters of LLMs

* How is the size of the encoding related to the number of parameters?
  * For example, calling GPT-3 a 175 billion parameter model
  * I downloaded and tried to use LLaMa's 13 billion parameter version, but it needed about 40 GB to load

I'm working on translating this Python code into Rust

https://github.com/rasbt/LLMs-from-scratch/blob/main/ch02/01_main-chapter-code/ch02.ipynb

## 12 March 2024 - Tuesday

### Morning - Web Front-end Class
I created a static `profile.html` with a hard-coded JSON to practice rendering a logged-in user's data.
This will come from a `fetch` to a public API when it's ready.

This is data from two random U.S. cities from my database

```json
[
        {
            "id": 12357,
            "name": "Barstow",
            "createdAt": "2024-03-05T17:56:43.302Z",
            "latitude": 34.8661,
            "longitude": -117.0471,
            "population": 25235,
            "authorId": 1
        },
        {
          "id": 12358,
        "name": "Avon Lake",
        "createdAt": "2024-03-05T17:56:43.322Z",
        "latitude": 41.4944,
        "longitude": -82.0159,
        "population": 25220,
        "authorId": 1
        }
    ]
```

I added this script to render the above data, one "card" per city.

```javascript
    const bodyTag = document.getElementsByTagName("body")[0];

    for (let i in jsonData) {
        const cityCard = document.createElement("div");
        cityCard.classList = ["city-card"];

        const cityName = document.createElement("header");
        cityName.innerHTML = `<b>${jsonData[i].name}</b>`;
        
        cityCard.appendChild(cityName);

        const cityLat = document.createElement("p");
        cityLat.innerHTML = jsonData[i].latitude;

        const cityLong = document.createElement("p");
        cityLong.innerHTML = jsonData[i].longitude;

        cityCard.appendChild(cityLat);
        cityCard.appendChild(cityLong);
        
        bodyTag.appendChild(cityCard);
    }
```

The page rendering two cities currently looks like this

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/f4b81a93-e073-4a95-a70c-e3fd02300770)

My next step is to add text labels to the fields: latitude, longitude, population,
and put them on separate lines. Maybe add an image or link to a Google Maps page for that city.

### Office Hours - Afternoon

I worked with Duc to run his API server locally on his windows laptop.
I recommended moving his local repository to WSL because of a Typescript / npm package signature error.

After moving all these files in `upper-division-cs` into his WSL volume,
all the files have Dos line endings (!!) and we shouldn't commit these into git.

I found [this Stackoverflow post](https://stackoverflow.com/a/22521008/23554841) which recommended the `find` command with some flags that I wasn't familiar with.

```
find . -type f -print0 | xargs -0 dos2unix
```

[This link explains what the `-type f`](https://alvinalexander.com/unix/edu/examples/find.shtml) does:

```
The -type f option here tells the find command to return only files. If you don’t use it, the find command will returns files, directories, and other things like named pipes and device files that match the name pattern you specify. If you don't care about that, just leave the -type f option off your command.
```

[This other link  explains the `print0` flag]() which outputs all the files separated by the ASCII null character. This allows filenames to have spaces in them, which could realistically happen in a Windows filesystem, and the Stackoverflow post was just being safe.

The `xargs -0` interprets this null separator correctly, and then converts that standard input into arguments for the `dos2unix` command.

An equivalent way is to run `dos2unix` first on the output of the file command

```
dos2unix $(find . -type f)
```