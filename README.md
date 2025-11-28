# signatureverification
signature verification
Problem Statement
In today’s digital era, signatures play a crucial role in validating documents, transactions, and identity. However, manual signature verification is time-consuming and prone to human error. Existing systems lack intelligent mechanisms to distinguish between genuine and forged signatures, especially across varied writing styles.

This project aims to design an AI-based digital signature verification system that leverages Siamese Neural Networks to automatically verify and authenticate digital signatures with high accuracy and reliability.
Abstract
The Digital Signature Verification System is an AI-driven authentication platform that ensures secure, intelligent, and reliable verification of handwritten signatures. The system uses a Siamese Neural Network (SNN) to compare two signature images and determine their similarity score. A threshold-based decision mechanism classifies the signature as Genuine or Forgery.
The application is built with a user-friendly web interface allowing:
Registration of users with signature samples
Real-time signature verification
Secure database storage
Detailed audit trail
This system provides a robust solution for digital verification in banking, legal, and identity management domains.

Objectives 
1.To develop an intelligent AI-based system for signature verification.
2.To train a Siamese Neural Network for comparing two signature images.
3.To minimize manual errors in the verification process.
4.To enhance authentication security using deep learning techniques.
5.To implement a real-time, web-based user interface for signature verification.
Dataset Sources
The dataset used includes offline handwritten signature images collected from publicly available datasets like:
GPDS Signature Dataset
CEDAR Signature Dataset
Custom user-generated signatures from the web app (PNG/JPG images).

Each record contains:
User details (Name, Email, Contact)
Registered signature image
Test signature sample for verification

Proposed System (Architecture + Workflow) 
System Architecture
The architecture consists of three major components:
1.Frontend (User Interface): Built with HTML, CSS, and JavaScript for registration, verification, and viewing results.
2.Backend (Flask API): Handles image uploads, processing, model inference, and database interactions.
3.AI Model (Siamese Neural Network): Compares two signature images and computes similarity score.

Workflow
1.User Registration: User uploads their signature image.
2.Signature Storage: The signature is encrypted and stored securely in a local database.
3.Verification Process: The user provides a new signature for validation.
4.Model Comparison: The Siamese Neural Network calculates similarity between the new and registered signature.
5.Decision Output: If similarity ≥ threshold (50%), it is genuine; otherwise, forgery.

Methodology
1. Data Collection
Collected signature images from open datasets and user uploads.
Each image was labeled as genuine or forged for training.
2. Data Preprocessing
Resized and normalized images.
Applied grayscale conversion and noise reduction.
Augmented images (rotation, scaling) to increase dataset diversity.
3. Model Development
Used Siamese Neural Network with twin CNNs to extract feature vectors.
Implemented contrastive loss function to minimize distance between genuine pairs and maximize for forged pairs.
4. Training & Validation
Split dataset into 80% training and 20% validation.
Trained using Adam optimizer, learning rate scheduling, and early stopping.
Evaluated using accuracy, precision, recall, and similarity score metrics.

Conclusion
The AI-based Digital Signature Verification System successfully authenticates handwritten signatures using a deep learning approach. The Siamese Neural Network provides robust feature comparison, making it efficient against forgery. The implemented web interface ensures usability and real-time interaction.
Future improvements may include:
Expanding dataset diversity.
Integrating cloud storage and live signature input devices.
Deploying mobile-friendly versions for wider access.
