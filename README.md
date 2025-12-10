# Covid19MaskWithHibritTransferLearning
⚛️ Hybrid Quantum Transfer Learning (HQTL) Application: COVID-19 Mask Classification

Introduction and Project Goal



This project is an independent coding endeavor aimed at practically implementing and validating the results of a complex model proposed in the literature. The work is fundamentally inspired by Christian Soto-Paredes and Jose Sulla-Torres's research on Hybrid Quantum Transfer Learning (HQTL).

The primary goal was to successfully recreate the theoretical architecture (ResNet-18 + Variational Quantum Circuits) using the Pennylane and PyTorch platforms, and to test the validity of the fundamental findings from the original research (the impact of optimization algorithms and layer template choices on performance) on a distinct dataset.

Since the original dataset was unavailable, all coding and experimental work was performed on a meticulously prepared 660-image labeled subset obtained from Kaggle.

Methodology and Experimental Validation



The core architecture of the model combines the feature extraction layers of ResNet-18 with a 4-qubit quantum circuit. All experiments focused on two of the three main Variational Layer templates proposed in the reference work (Basic Entangler Layers - BEL and Strongly Entangling Layers - SEL) and two main optimization algorithms (Adam and SGD with Nesterov Momentum).

The results obtained demonstrate that the choice of components within the HQTL architecture is critical:

Comparison of Best Performing Configurations



The two highest test accuracy scores achieved during these trials are summarized below:

ConfigurationVariational LayerOptimizationHighest Accuracy (Test)Critical ObservationBest ResultStrongly Entangling Layers (SEL)SGD (Nesterov Momentum)0.9764Consistent with the original research's finding, the SGD optimization algorithm provided the best peak performance.Second Best ResultBasic Entangler Layers (BEL)Adam0.9717The BEL template, combined with Adam, offered a stable alternative with high accuracy.Qubit EffectBELAdam0.9623 (2-Qubit)Increasing the qubit count to 4 yielded approximately a 1% performance increase over the 2-qubit configuration.

Conclusion and Key Findings



Highest Achievement: A peak test accuracy of %97.64 was achieved in 20 epochs using the Strongly Entangling Layers (SEL) and SGD with Nesterov Momentum configuration.

Role of Optimization: As highlighted in the reference work, the SGD (Nesterov) optimization, while slower to start than Adam, delivered the best final accuracy.

Model Power: This coding endeavor successfully validated the potential of the theoretical HQTL architecture to achieve high accuracy (97) on tasks like COVID-19 mask classification, even on a distinct dataset.

Quantum Circuit Details



The HQTL architecture reduces the 512 features obtained from the classical ResNet-18 via an L512→4 layer to 4 qubits. It then executes the Variational Quantum Circuit on these 4 qubits to produce 3 final outputs for classification. The quantum encoding technique used is Amplitude Encoding.

Number of Qubits: 4

Variational Layer: Strongly Entangling Layers (SEL)

Classical Model: ResNet-18

Optimization: SGD with Nesterov Momentum

Article: https://www.researchgate.net/publication/356018434_Hybrid_Model_of_Quantum_Transfer_Learning_to_Classify_Face_Images_with_a_COVID-19_Mask
