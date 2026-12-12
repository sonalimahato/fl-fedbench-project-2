# Federated Learning Framework for Edge Devices

A federated learning (FL) framework developed as a team project, where 8 devices (including Raspberry Pi) collaboratively train a model
locally without sharing raw data. The framework evaluates global modelperformance and loss across communication rounds.

## 📌 Overview

In traditional machine learning, all data is collected on a central server. Federated Learning instead trains models locally on each device
and only shares model updates, which preserves data privacy and reduces data transfer.

This project implements an FL framework where:
- 8 devices act as clients, each training on its local data
- A central server aggregates the local models (using [FedAvg ])
- The global model's performance and loss are tracked over rounds

## ✨ Features

- Multi-device federated training (8 clients)
- Local training on each client
- Global model aggregation on the server
- Tracking of accuracy and loss for the global model
- Deployment and testing on Raspberry Pi

## 🏗️ Architecture

```
        +------------------+
        |  Central Server  |
        | (Aggregation)    |
        +--------+---------+
                 |
   +------+------+------+------+
   |      |      |      |      |
Client1 Client2 ...  Client7 Client8
(local training on each device)
```

## 🛠️ Tech Stack

- Language: Python
- Framework: [PyTorch / TensorFlow / Flower]
- Hardware: Raspberry Pi, [laptops/PCs]
- Dataset: [MNIST / CIFAR-10]
- Communication: [Flower]
