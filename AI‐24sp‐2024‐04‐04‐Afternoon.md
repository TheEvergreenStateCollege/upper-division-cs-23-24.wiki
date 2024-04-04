Goals in Class Today:

* Be assigned a prototype from #01 to #15.
  * We'll go around the room and choose numbers 01 through 15 on the whiteboard.
  * When you choose a number, say whether you are looking for one other teammate or not
  * or choose a number of a first teammate looking for one
  * choose a new number yourself
* Open up a GitPod workspace (the same one you use for Software Construction is fine).
* Change to the directory of your assigned prototype for today
```
mkdir -p ai-24sp/prototypes/prototype-xx
cd ai-24sp/prototypes/prototype-xx
```

* Practice downloading and parsing the MNIST training dataset, following our script from Wednesday morning.

You'll need to download the training images and labels,
and test images and labels, from Yann LeCun's website

https://yann.lecun.com/exdb/mnist/

You can use `wget`

```
wget http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz
```

or use `curl`
```
curl http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz -o train-images-idx3-ubyte.gz
curl http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz -o train-labels-idx1-ubyte.gz
curl http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz -o t10k-images-idx3-ubyte.gz
curl http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz -o t10k-labels-idx1-ubyte.gz
```

You can list the data to show that you have expected file sizes:

```
$ ls -lh *.gz
-rw-r--r-- 1 gitpod gitpod 1.6M Jul 21  2000 t10k-images-idx3-ubyte.gz
-rw-r--r-- 1 gitpod gitpod 4.5K Jul 21  2000 t10k-labels-idx1-ubyte.gz
-rw-r--r-- 1 gitpod gitpod 9.5M Jul 21  2000 train-images-idx3-ubyte.gz
-rw-r--r-- 1 gitpod gitpod  29K Jul 21  2000 train-labels-idx1-ubyte.gz
```

You can now unzip this data with `gunzip` and list again to make sure you have larger file sizes
for uncompressed data.

```
$ gunzip *.gz
$ ls -lh *-ubyte
-rw-r--r-- 1 gitpod gitpod 7.5M Jul 21  2000 t10k-images-idx3-ubyte
-rw-r--r-- 1 gitpod gitpod 9.8K Jul 21  2000 t10k-labels-idx1-ubyte
-rw-r--r-- 1 gitpod gitpod  45M Jul 21  2000 train-images-idx3-ubyte
-rw-r--r-- 1 gitpod gitpod  59K Jul 21  2000 train-labels-idx1-ubyte
```

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/68f4faff-b8b9-45a5-8d1c-ee558bc8d437)


<img width="505" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/05b2f2b6-31a1-4118-bd14-7a850bed1cd2">

* Type in and understand the basic neural network from Mike Nielsen's notes
http://neuralnetworksanddeeplearning.com/chap1.html#implementing_our_network_to_classify_digits

* Run your `network.py`

* Document in the README.md of your prototype how far you got, in a Dev Diary entry.
  * include at least one screenshot
  * include at least one code block