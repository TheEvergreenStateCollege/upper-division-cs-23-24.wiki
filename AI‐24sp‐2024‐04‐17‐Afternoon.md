## Goals

Today we will progress towards
* Training an MNIST classifier through 30 epochs
* Tuning it through hyperparameters to increase the success rate from its initial value
* Saving the model (its parameters) into a file
* Loading the model (its parameters) from a file to validate our model
* Understanding stochastic gradient descent (SGD), in preparation for understanding backpropagation next week

### 0. Change to your prototype directory

In your local development environment or GitPod workspace, start from a clean working directory
by committing, pushing, merging any changes that you are currently working on.

Start on `main` branch and pull the latest changes.

```
cd <repo_dir>
git checkout main
git pull
```

If you are assigned `prototype-xx`, where `xx` is a number from `01` to `15`, change to that directory

```
cd ai-24sp/prototypes/prototype-xx
```

Read the README.md file in that directory to understand its current status from the previous team and
what needs to be done.

### 1. Complete your `network.py` and `load_mnist.py`

[Make sure you have data downloaded and unzipped from previous labs]()
and that you have a [`requirements.txt`](https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/ai-24sp/prototypes/prototype-00/requirements.txt) file with any Python packages you need. Currently it should contain

```
pillow
numpy
```

You can install the packages in this file by running this command:

```
pip3 install -r requirements.txt
```

You can list the data files you have and check the sizes. (Your username and group name will look different.)

```
$ ls -lh *ubyte
-rw-r--r--  1 username  staff   7.5M Jul 21  2000 t10k-images-idx3-ubyte
-rw-r--r--  1 username  staff   9.8K Jul 21  2000 t10k-labels-idx1-ubyte
-rw-r--r--  1 username  staff    45M Apr  2 18:04 train-images-idx3-ubyte
-rw-r--r--  1 username  staff    59K Apr  2 18:04 train-labels-idx1-ubyte
```

Also make sure that you are gitignoring them
so they are not accidentally committed into the monorepo.

```
$ cat ../.gitignore
*.png
*ubyte
*.gz
```

Create a diff to show the difference between the current Python files and the one in `prototype-00`.

```
diff ./network.py ../prototype-00/network.py
diff ./load_mnist.py ../prototype-00/load_mnist.py
```

This will reveal any typographical errors.

Try running the script `load_mnist.py` and correlate any errors you are seeing with the
diffs revealed above.

You can fix the typo's or copy over files to resolve the differences.

#### Alternative 
You may also use files from this repo

https://github.com/MichalDanielDobrzanski/DeepLearningPython.git

If you clone it locally, it will include pickled MNIST data, and you can compare models trained from it
with the prototypes we have been working on that train from the Yann Lecun data from scratch.

You may find it useful to create a new file for instantiating and running a neural network called `run.py`
with contents like this

```
import network
import mnist_loader
training_data, validation_data, test_data = mnist_loader.load_data_wrapper()
training_data = list(training_data)

net = network.Network([784, 30, 10])
net.SGD(training_data, 50, 10, 0.1, test_data=test_data)
```

You can then run this to start training to compare

```
python3 run.py
```

### 2. Log your training runs

After you've resolved any differences, when you run `load_mnist.py` you will start
training an MNIST classifier with some default hyperparameters:

* learning rate (`eta`) of 5.0
* 30 epochs, complete runs through all mini batches
* a mini-batch size of 10, the number of datapoints from the training data to consider together in order to take one step in SGD

Create a [dev diary entry](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries) for AI Homework 03, dated today, and log your training runs to show
the progress you've made, including the success rate (number of images successfully classified out of the 
test set of 10,000), and the hyperparameter settings you used to achieve it.

### 3. Persist your models

Currently, after your training run is over, your model is lost.
No matter how high of a success rate you achieved, you can't reuse that classifier
or distribute it.

Not to worry, now we will add some lines to your `network.py` to persist your MNIST
classifier to a file, using the package [`pbjson`](), or Packed Binary Javascript Object Notation.

Those of you who have taken web programming courses before will recognize the JSON format.
This is merely a binary-optimized version of it that saves space through compression.

Add these lines to `network.py` (without the plus signs or the other diff format characters)

<img width="474" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e1a04776-8fdd-4d20-ba13-578b534dfa17">

At the end of `load_mnist.py` add the following line

```
nn.saveToPBJSON("model.pbjson")
```

where you can change the filename `model.pbjson` here,
or rename it after its been created and your know its success rate.