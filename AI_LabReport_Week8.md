Add an entry to your dev diary containing your answers to the following questions and outputs of running your code above.
Causal Attention Class Parameter Values

In Section 3.5.3, there is a code listing for a compact self-attention class.

    On line 2 are the parameters to the constructor.
        When we call this class later in the section, what exact numbers do we give for each parameter value?
            d_in = 3
            d_out = 2
            context_length = 6
            dropout = 0.0


Give the values of the variables on line 16:

    b = 2           // batch dimension
    num_tokens = 6  // tokens per batch
    d_in = 3        // dim in token embedding vec

Give the shape of the variables on lines 18-20:

    keys = (b, num_tokens, d_out) / (2, 6, 2)
    values = (b, num_tokens, d_out) / (2, 6, 2)
    queries = (b, num_tokens, d_out) / (2, 6, 2)

Give the shape of the variable on line 22

    attn_scores

and line 25

    attn_weights

Use Python3's print function in your 3_5_3_causal_class.py to verify your answers, and copy and paste the output into your dev diary.
Exercise 3.2 Returning 2-dimensional embedding vectors

In Section 3.5.4, when you are working on multi-headed attention:

Change the input arguments for the MultiHeadAttentionWrapper(..., num_heads=2) call such that the output context vectors are 2-dimensional instead of 4-dimensional while keeping the setting num_heads=2. Hint: You don't have to modify the class implementation; you just have to change one of the other input arguments.

Run and test your work in 3_4_3_multi_head.py.
Human Writing

