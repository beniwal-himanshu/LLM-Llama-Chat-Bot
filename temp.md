INFO:__main__:Processed response from llama11b API : The encoders in this picture are the components on the left side of the image, which are:

*   **Nx** (repeated N times)
    *   **MULTI-HEAD ATTENTION**
    *   **ADD & NORM**
    *   **Feed Forward**
    *   **ADD & NORM** 

These components are part of the encoder architecture, which is typically used in transformer-based models for natural language processing tasks. The encoder takes in input embeddings and outputs a sequence of vectors that can be used by the decoder to generate output. 

In more detail, the encoder consists of a stack of identical layers, each composed of two sub-layers: 

1.  **Multi-Head Attention**: This sub-layer applies self-attention to the input sequence, allowing the model to attend to different parts of the input sequence simultaneously and weigh their importance.
2.  **Feed Forward**: This sub-layer applies a fully connected feed-forward network to the output of the multi-head attention sub-layer.
3.  **ADD & NORM**: This sub-layer applies residual connection and layer normalization to the output of the feed-forward sub-layer.

The output of the encoder is a sequence of vectors that represent the input sequence in a higher-dimensional space, which can be used by the decoder to generate output.
INFO:__main__:Processed response from llama_90b_response API : The encoders in the picture are:

*   **MULTI-HEAD ATTENTION**
*   **ADD & NORM** 
*   **FEED FORWARD**
*   **ADD & NORM**

These encoders are repeated **Nx**, where **Nx** represents that these encoders are stacked on top of each other **x** times.
{'llama11b': 'The encoders in this picture are the components on the left side of the image, which are:\n\n*   **Nx** (repeated N times)\n    *   **MULTI-HEAD ATTENTION**\n    *   **ADD & NORM**\n    *   **Feed Forward**\n    *   **ADD & NORM** \n\nThese components are part of the encoder architecture, which is typically used in transformer-based models for natural language processing tasks. The encoder takes in input embeddings and outputs a sequence of vectors that can be used by the decoder to generate output. \n\nIn more detail, the encoder consists of a stack of identical layers, each composed of two sub-layers: \n\n1.  **Multi-Head Attention**: This sub-layer applies self-attention to the input sequence, allowing the model to attend to different parts of the input sequence simultaneously and weigh their importance.\n2.  **Feed Forward**: This sub-layer applies a fully connected feed-forward network to the output of the multi-head attention sub-layer.\n3.  **ADD & NORM**: This sub-layer applies residual connection and layer normalization to the output of the feed-forward sub-layer.\n\nThe output of the encoder is a sequence of vectors that represent the input sequence in a higher-dimensional space, which can be used by the decoder to generate output.', 'llama_90b_response': 'The encoders in the picture are:\n\n*   **MULTI-HEAD ATTENTION**\n*   **ADD & NORM** \n*   **FEED FORWARD**\n*   **ADD & NORM**\n\nThese encoders are repeated **Nx**, where **Nx** represents that these encoders are stacked on top of each other **x** times.'}