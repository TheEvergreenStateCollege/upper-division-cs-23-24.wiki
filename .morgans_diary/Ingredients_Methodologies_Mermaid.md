

```mermaid

graph TB
    attn_scores[attn_scores]--> saweights[self_attention_weight] 
    queries[queries]--> attn_scores[attn_scores]
    keys[keys]--> attn_scores[attn_scores]

    softmaxq(What is softmax?)-->softmaxa(Softmax is...)

    maskq("<b>Masking</b> attn_scores.mask_fill()")--Masking is the process<br/>of hiding future input tokens<br/>in the matrix -->maska(ok)
    casat(Casual Attention or <b>Masked</b> Attention)-->maskq
 
    subgraph Casual_Attention
        direction LR
        top2[top] --> bottom2[bottom]
        
        subgraph Attention Scores
        direction LR
        top3[Attnetion Scores = queries @ keys.T] --> bottom3[bottom]
        subgraph Keys
        direction TB
        top4["nn.Linear(d_in, d_out, bias=qkv_bias)"] --> bottom4[bottom]
        end
        subgraph Queries
        direction TB
        top5["nn.Linear(d_in, d_out, bias=qkv_bias)"] --> bottom5[bottom]
        end
        Queries -- @ --> Keys
        end
    end

    

    classDef green fill:#9f6,stroke:#333,stroke-width:2px;
    classDef orange fill:#f96,stroke:#333,stroke-width:4px;
    classDef att_score fill:salmon,stroke:#333,stroke-width:3px,color:white;
    classDef keys_theme fill:rosybrown,stroke:#333,stroke-width:3px,color:white;
    classDef blue_b fill:powderblue;
    class attn_scores,saweights green
    class keys orange
    class Keys,top5,bottom5 keys_theme
    class Queries,top4,bottom4 att_score
    class Casual_Attention blue_b


```


