# Computer Vision Learning Journey                                            
                                                                                
This repository documents my learning journey into computer vision and machine learning.                                                                    
                                                                              
I am building this portfolio while transitioning into the field. Each entry captures what I built, what I understood, and what I am still working on.                                                                                                                                               
## Project 1 — Handwritten Digit Classifier                                   
**Repository:** 
[digit-classifier](https://github.com/sayaliranade29/digit-classifier)        
                
### What I built                                                              
A 3-layer neural network trained on the MNIST dataset to classify handwritten digits 0-9. Achieved ~97.6% accuracy on unseen test data.                           
### What I understood                                                         
- Images are grids of numbers — a 28x28 image is 784 pixel values
- A neural network compresses those numbers through layers to produce a prediction                                                                    
- Training is the process of adjusting weights based on how wrong the model was                                                                        
- Shuffling training data prevents the model from learning order instead of patterns                                                                   
- More epochs does not always mean better accuracy — I tested 5, 10 and 20 epochs with minimal difference                                                    
### What I am still working on                                                
- Deeper understanding of backpropagation and gradient descent
- Decision trees and when to use simpler models over neural networks
