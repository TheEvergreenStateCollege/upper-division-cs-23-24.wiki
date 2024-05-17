## AI Lab Week 7: Mannings Text -- Chapter 3

Lab instructions detailed [here](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%9024sp%E2%80%902024%E2%80%9005%E2%80%9016%E2%80%90Afternoon)
<details>
<summary>

### 2.6 Sampling
</summary>

<code>
Encoded text length: 101048
x: [3285, 546, 340, 11]
y:       [546, 340, 11, 262]
[tensor([[1212, 1492,  373,  717]]), tensor([[1492,  373,  717, 3199]])]
[tensor([[1492,  373,  717, 3199]]), tensor([[ 373,  717, 3199,  287]])]
Inputs:
 tensor([[ 1212,  1492,   373,   717],
        [ 3199,   287, 27937,   416],
        [ 7703,    11,  4373,   290],
        [ 5834,    13,   628,   200],
        [10970,   327, 11417,  1137],
        [ 3268,  3336,   371, 48743],
        [  198,   198,  3886,   198],
        [  198,    41,    13,    35]])

Targets:
 tensor([[ 1492,   373,   717,  3199],
        [  287, 27937,   416,  7703],
        [   11,  4373,   290,  5834],
        [   13,   628,   200, 10970],
        [  327, 11417,  1137,  3268],
        [ 3336,   371, 48743,   198],
        [  198,  3886,   198,   198],
        [   41,    13,    35,    13]])
Parameter containing:
tensor([[ 0.5224, -1.7729,  0.1980],
        [-0.3565,  0.6338, -1.6640],
        [ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [-0.3004, -1.2820, -0.0088],
        [ 0.9215, -0.6833,  1.0089]], requires_grad=True)
tensor([[ 2.4581,  0.7263, -0.7000]], grad_fn=<EmbeddingBackward0>)
tensor([[ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [ 0.9215, -0.6833,  1.0089],
        [-0.3565,  0.6338, -1.6640]], grad_fn=<EmbeddingBackward0>)
token IDs:
 tensor([[   13,  4849,  3889,   198],
        [  198, 16224, 27937,   198],
        [  198, 41481,   352,   198],
        [  198,  1532,   345,  1107],
        [  765,   284,  3285,   546],
        [  340,    11,   262,   717],
        [ 1517,   345,  1183,  2192],
        [  765,   284,   760,   318]])

Inputs shape:
 torch.Size([8, 4])
torch.Size([8, 4, 256])

pos_embeddings.shape :torch.Size([4, 256])


token_embeddings.shape :torch.Size([8, 4, 256])

torch.Size([8, 4, 256])
101048
x: [3285, 546, 340, 11]
y:      [546, 340, 11, 262]
[3285] ----> 546
[3285, 546] ----> 340
[3285, 546, 340] ----> 11
[3285, 546, 340, 11] ----> 262
 hear ---->  about
 hear about ---->  it
 hear about it ----> ,
 hear about it, ---->  the
First Batch : 

[tensor([[1212, 1492,  373,  717]]), tensor([[1492,  373,  717, 3199]])]
Second Batch : 

[tensor([[1492,  373,  717, 3199]]), tensor([[ 373,  717, 3199,  287]])]

</code>
</details>
<details>
<summary>

### 2.7 Embeddings
</summary>
<code>

----- EMBEDDING LAYER WEIGHT MATRIX -----

Parameter containing:
tensor([[ 0.3374, -0.1778, -0.1690],
        [ 0.9178,  1.5810,  1.3010],
        [ 1.2753, -0.2010, -0.1606],
        [-0.4015,  0.9666, -1.1481],
        [-1.1589,  0.3255, -0.6315],
        [-2.8400, -0.7849, -1.4096]], requires_grad=True)


----- SINGLE TOKEN ID, TENSOR([3]) --> EMBEDDED VECTOR -----

tensor([[-0.4015,  0.9666, -1.1481]], grad_fn=<EmbeddingBackward0>)


----- FOUR INPUT ID VALUES: [2, 3, 5, 1] --> MATRIX EMBEDDING -----

tensor([[ 1.2753, -0.2010, -0.1606],
        [-0.4015,  0.9666, -1.1481],
        [-2.8400, -0.7849, -1.4096],
        [ 0.9178,  1.5810,  1.3010]], grad_fn=<EmbeddingBackward0>)
</code>
</details>

<details>
<summary>

### 2.8 Positional
</summary>
<code>

Encoded text length: 101048
x: [3285, 546, 340, 11]
y:       [546, 340, 11, 262]
[tensor([[1212, 1492,  373,  717]]), tensor([[1492,  373,  717, 3199]])]
[tensor([[1492,  373,  717, 3199]]), tensor([[ 373,  717, 3199,  287]])]
Inputs:
 tensor([[ 1212,  1492,   373,   717],
        [ 3199,   287, 27937,   416],
        [ 7703,    11,  4373,   290],
        [ 5834,    13,   628,   200],
        [10970,   327, 11417,  1137],
        [ 3268,  3336,   371, 48743],
        [  198,   198,  3886,   198],
        [  198,    41,    13,    35]])

Targets:
 tensor([[ 1492,   373,   717,  3199],
        [  287, 27937,   416,  7703],
        [   11,  4373,   290,  5834],
        [   13,   628,   200, 10970],
        [  327, 11417,  1137,  3268],
        [ 3336,   371, 48743,   198],
        [  198,  3886,   198,   198],
        [   41,    13,    35,    13]])
Parameter containing:
tensor([[ 0.5224, -1.7729,  0.1980],
        [-0.3565,  0.6338, -1.6640],
        [ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [-0.3004, -1.2820, -0.0088],
        [ 0.9215, -0.6833,  1.0089]], requires_grad=True)
tensor([[ 2.4581,  0.7263, -0.7000]], grad_fn=<EmbeddingBackward0>)
tensor([[ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [ 0.9215, -0.6833,  1.0089],
        [-0.3565,  0.6338, -1.6640]], grad_fn=<EmbeddingBackward0>)
token IDs:
 tensor([[   13,  4849,  3889,   198],
        [  198, 16224, 27937,   198],
        [  198, 41481,   352,   198],
        [  198,  1532,   345,  1107],
        [  765,   284,  3285,   546],
        [  340,    11,   262,   717],
        [ 1517,   345,  1183,  2192],
        [  765,   284,   760,   318]])

Inputs shape:
 torch.Size([8, 4])
torch.Size([8, 4, 256])

pos_embeddings.shape :torch.Size([4, 256])


token_embeddings.shape :torch.Size([8, 4, 256])

torch.Size([8, 4, 256])


Token IDs:
 tensor([[ 1212,  1492,   373,   717],
        [ 3199,   287, 27937,   416],
        [ 7703,    11,  4373,   290],
        [ 5834,    13,   628,   200],
        [10970,   327, 11417,  1137],
        [ 3268,  3336,   371, 48743],
        [  198,   198,  3886,   198],
        [  198,    41,    13,    35]])


Inputs shape:
 torch.Size([8, 4])


Token Embeddings Shape:
 torch.Size([8, 4, 256])


Positional Embeddings:
 torch.Size([4, 256])


Input Embeddings:
 torch.Size([8, 4, 256])

</code>
</details>

<details>
<summary>

### 3.3.1 Untrainable
</summary>
<code>

Encoded text length: 101048
x: [3285, 546, 340, 11]
y:       [546, 340, 11, 262]
[tensor([[1212, 1492,  373,  717]]), tensor([[1492,  373,  717, 3199]])]
[tensor([[1492,  373,  717, 3199]]), tensor([[ 373,  717, 3199,  287]])]
Inputs:
 tensor([[ 1212,  1492,   373,   717],
        [ 3199,   287, 27937,   416],
        [ 7703,    11,  4373,   290],
        [ 5834,    13,   628,   200],
        [10970,   327, 11417,  1137],
        [ 3268,  3336,   371, 48743],
        [  198,   198,  3886,   198],
        [  198,    41,    13,    35]])

Targets:
 tensor([[ 1492,   373,   717,  3199],
        [  287, 27937,   416,  7703],
        [   11,  4373,   290,  5834],
        [   13,   628,   200, 10970],
        [  327, 11417,  1137,  3268],
        [ 3336,   371, 48743,   198],
        [  198,  3886,   198,   198],
        [   41,    13,    35,    13]])
Parameter containing:
tensor([[ 0.5224, -1.7729,  0.1980],
        [-0.3565,  0.6338, -1.6640],
        [ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [-0.3004, -1.2820, -0.0088],
        [ 0.9215, -0.6833,  1.0089]], requires_grad=True)
tensor([[ 2.4581,  0.7263, -0.7000]], grad_fn=<EmbeddingBackward0>)
tensor([[ 0.8090, -0.0369,  0.7485],
        [ 2.4581,  0.7263, -0.7000],
        [ 0.9215, -0.6833,  1.0089],
        [-0.3565,  0.6338, -1.6640]], grad_fn=<EmbeddingBackward0>)
token IDs:
 tensor([[   13,  4849,  3889,   198],
        [  198, 16224, 27937,   198],
        [  198, 41481,   352,   198],
        [  198,  1532,   345,  1107],
        [  765,   284,  3285,   546],
        [  340,    11,   262,   717],
        [ 1517,   345,  1183,  2192],
        [  765,   284,   760,   318]])

Inputs shape:
 torch.Size([8, 4])
torch.Size([8, 4, 256])

pos_embeddings.shape :torch.Size([4, 256])


token_embeddings.shape :torch.Size([8, 4, 256])

torch.Size([8, 4, 256])
tensor([ 3199,   287, 27937,   416])


Attention Score For inputs[1]: 
 tensor([1.5024e+07, 7.9096e+08, 1.4693e+08, 3.6294e+07, 3.5462e+08, 4.2053e+07,
        1.0934e+08, 1.0229e+06])
tensor(15024165)


Dot Product Computed Using torch.dot(): 
 tensor([1.5024e+07, 7.9096e+08, 1.4693e+08, 3.6294e+07, 3.5462e+08, 4.2053e+07,
        1.0934e+08, 1.0229e+06])


Attention Weights: 
 tensor([0.0100, 0.5286, 0.0982, 0.0243, 0.2370, 0.0281, 0.0731, 0.0007])


Sum: 
 tensor([1.5024e+07, 7.9096e+08, 1.4693e+08, 3.6294e+07, 3.5462e+08, 4.2053e+07,
        1.0934e+08, 1.0229e+06])



Softmax functions are used to ensure that attention weights are always positive. This way, the output is interpretable as probabilities.


Using softmax_naive(): [NOT ADVISABLE]



Attention weights:
 tensor([nan, nan, nan, nan, nan, nan, nan, nan])


Sum:
 tensor(nan)


Using torch.softmax(): [ADVISABLE]

Attention weights: tensor([0., 1., 0., 0., 0., 0., 0., 0.])
Sum: tensor(1.)


The "context vector" is calculated by multiply ea input vector by corresponding attention weight.

Context Vector: 
 tensor([ 3199.,   287., 27937.,   416.])
</code>
</details>

<details>
<summary>

### 3.3.2 Trainable
</summary>

Experienced the following error:
<code>
<class 'torch.Tensor'>
Traceback (most recent call last):
  File "/home/cl/SOS/upper-division-cs/ai-24sp/assignments/emoleary/week7/3_3_2_trainable.py", line 19, in <module>
    attn_weights = torch.softmax(attn_scores, dim=1)
RuntimeError: "softmax_lastdim_kernel_impl" not implemented for 'Long'
</code>
</details>



