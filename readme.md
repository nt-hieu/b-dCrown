
# deap learning
6*4 + 4 = 24 + 4
4*3 + 3 = 12 + 3
3*1 + 1 = 3 + 1

4, 3, 1 la cac gia tri bias
-> so luong trong so cua model = so canh + so luong bias


A Reproducibility Study of MTL-LoRA: Efficiency in Multi-Task Adaptation

This report evaluates MTL-LoRA, a novel framework for parameter-efficient fine-tuning that significantly enhances the performance of Large Language Models in multitask adaptation scenarios. The research identifies a critical flaw in traditional low rank adaptation where projecting diverse task features into a single low-dimensional space causes task interference and blurred task boundaries. To mitigate this, MTL-LoRA incorporates task-specific transformation matrices to preserve
unique information and multiple up-projection matrices to explore various knowledge-sharing strategies. A learnable weighting mechanism controlled by a temperature hyperparameter further optimizes the integration of shared and specific knowledge. Comprehensive testing across natural language understanding, commonsense reasoning, and multimodal benchmarks demonstrates that MTL-LoRA consistently outperforms standard low rank adaptation and its modern variants such as MoELoRA and DoRA. The method proves particularly effective on massive industrial datasets by eliminating the seesaw effect and achieving higher accuracy than full fine-tuning while updating as little as 0.03 percent of the total parameters. Analytical assessments using t-SNE visualization and SVM classifiers verify that MTL-LoRA successfully maintains distinct task boundaries in the latent space. While the design prevents the full merging of parameters into the original weights, the authors assess that the resulting inference latency is minimal and decreases as batch sizes increase, making it a highly practical and scalable solution for real-world applications.

share
https://colab.research.google.com/drive/1c3xXCt7NRQ2S63I3kWSthOCJqERw3-iG?usp=sharing