How do I create my own knowledge file?

For version 2.2+:
To begin, create a file with the .txt extension.
The knowledge file consists of two blocks: the first, inputs, and the second, outputs.
They are separated by a space.

<img width="431" height="338" alt="Untitled" src="https://github.com/user-attachments/assets/eb5b5bfc-fdf0-4708-a4b7-46c1dd7c9596" />

Inputs are programmable scenarios for data fed into the neural network, while outputs represent the training data indicating the best response for a given scenario.

<img width="431" height="338" alt="Untitled1" src="https://github.com/user-attachments/assets/90c34394-677d-4b16-a9ef-f0309bab6039" />


Each scenario must have the same number of input and output data cells. The program configures the neural network based on the first row; if subsequent rows differ, it will generate an error.
Data cells are separated by semicolons; they may be floating-point numbers or negative.

<img width="431" height="338" alt="Untitled1" src="https://github.com/user-attachments/assets/925e6740-dc06-4c96-96af-39b128c9a8ec" />
