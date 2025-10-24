# Scikit-Learn

*built on NumPy, Scipy, and Matplotlib*

## Features

- **Supervised learning:** `Scikit-learn`
    - Linear Regression
    - Logistic Regression
    - Support Vector Machines (SVMs)
    - Decision Trees
    - Naive Bayes
    - Ensemble Methods
- **Unsupervised Learning**
    - Clustering
    - Dimensionality Reduction
- **Model Selection and Evaluation:** `Scikit-learn` Optimize models effectively
- **Data Preprocessing**
    - Feature scaling and normalization
    - Handling missing values
    - Encoding categorical variables

## Data Pre Processing

*Transform raw data into suitable format to improve efficiency of models*

**Scaling Techniques:**

- `StandardScaler` → Standarizes features by removing the mean and scaling to unit variance
- `MinMaxScaler` → Scales features to a given range, typically between 0 and 1
- `RobustScaler` → Scales features using satistics that are robust to outliers

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

**Data Needs to be converted into numerical representations for machine learning algorithms to process them**

- `OneHotEncoder` → Creates binary (0 or 1) columns for each category
- `LabelEncoder` → Assigns a unique integer to each category

```python
from sklearn.preprocessing import OneHotEncoder

encoder = OneHotEncoder()
X_encoded = encoder.fit_transform(X)
```

**Handling missing values in a dataset**

- `SimpleImputer` → Replaces missing values with a specified strategy (mean, median, etc)
- `KNNImputer` → Imputes missing values using the K-nearest neighbors algorithm

```python
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='mean')
X_imputed = imputer.fit_transform(X)
```

### Model Selection and Evaluation

**Splitting data into training and testing sets is crucial**

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
```

**Cross Validation on data set to create multiple folds, training/test on different combinations**

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(model, X, y, cv=5)
```

**Scikit-learn metrics to evaluate model performance**

- `accuracy_score` : For classification tasks.
- `mean_squared_error` : For regression tasks.
- `precision_score`, `recall_score`, `f1_score` : For classification tasks with imbalanced classes.

```python
from sklearn.metrics import accuracy_score

accuracy = accuracy_score(y_test, y_pred)
```

**Creating an instance of the desired model with hyperparameters**

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(C=1.0)
```

**Training the model using fit()**

```python
model.fit(X_train, y_train)
```

**Make perdicitions on the new data**

```python
y_pred = model.predict(X_test)
```

# PyTorch

## Features

- `Deep Learning:` `PyTorch` excels in deep learning, enabling the development of complex neural networks with multiple layers and architectures.
- `Dynamic Computational Graphs:` Unlike static computational graphs used in libraries like TensorFlow, `PyTorch` uses dynamic computational graphs, which allow for more flexible and intuitive model building and debugging.
- `GPU Support:` `PyTorch` supports GPU acceleration, significantly speeding up the training process for computationally intensive models.
- `TorchVision Integration:` `TorchVision` is a library integrated with `PyTorch` that provides a user-friendly interface for image datasets, pre-trained models, and common image transformations.
- `Automatic Differentiation:` `PyTorch` uses `autograd` to automatically compute gradients, simplifying the process of backpropagation.
- `Community and Ecosystem:` `PyTorch` has a large and active community, leading to a rich ecosystem of tools, libraries, and resources.

## Graphs and Tensors

**Tensors** → Multi-dimensional arrays that hold the data being processed. (constants, variables, or placeholders) 

```python
import torch

# Creating a tensor
x = torch.tensor([1.0, 2.0, 3.0])

# Tensors can be moved to GPU if available
if torch.cuda.is_available():
    x = x.to('cuda')
```

## Building Models with PyTorch

`torch.nn` module contains various layers and modules for constructing neural networks 

```python
import torch.nn as nn

class CustomModel(nn.Module):
    def __init__(self):
        super(CustomModel, self).__init__()
        self.layer1 = nn.Linear(784, 128)
        self.relu = nn.ReLU()
        self.layer2 = nn.Linear(128, 10)
        self.softmax = nn.Softmax(dim=1)

    def forward(self, x):
        x = self.layer1(x)
        x = self.relu(x)
        x = self.layer2(x)
        x = self.softmax(x)
        return x

model = CustomModel()
```

### Training and Evaluation

`Optimizers` are algorithms that adjust the model’s parameters during training to minimize the loss function:

- `Adam`
- `SGD`
- `RMSprop`

```python
import torch.optim as optim

optimizer = optim.Adam(model.parameters(), lr=0.001)
```

**Loss functions** measure the difference between the model’s perdictions and the actual target values:

- `CrossEntropyLoss` : For multi-class classification.
- `BCEWithLogitsLoss` : For binary classification.
- `MSELoss` : For regression.

```python
import torch.nn as nn

loss_fn = nn.CrossEntropyLoss()
```

**Metric**s - Accuracy, Precision, Recall 

```python
def accuracy(output, target):
    _, predicted = torch.max(output, 1)
    correct = (predicted == target).sum().item()
    return correct / len(target)
```

**Training loop updating model parameters based on training data**

```python
import torch

epochs = 10
num_batches = 100

for epoch in range(epochs):
    for batch in range(num_batches):
        # Get batch of data
        x_batch, y_batch = get_batch(batch)
        
        # Forward pass
        y_pred = model(x_batch)
        
        # Calculate loss
        loss = loss_fn(y_pred, y_batch)
        
        # Backward pass and optimization
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        
        # Optional: print loss or other metrics
        if batch % 10 == 0:
            print(f'Epoch [{epoch+1}/{epochs}], Batch [{batch+1}/{num_batches}], Loss: {loss.item():.4f}')
```

### Data Loading and Preprocessing

`torch.utils.data.Dataset` and `DataLoader` 

```python
from torch.utils.data import Dataset, DataLoader

class CustomDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

# Example usage
dataset = CustomDataset(data, labels)
dataloader = DataLoader(dataset, batch_size=32, shuffle=True)
```

### Model Saving and Loading

```python
# Save model
torch.save(model.state_dict(), 'model.pth')

# Load model
model = CustomModel()
model.load_state_dict(torch.load('model.pth'))
model.eval()  # Set the model to evaluation mode
```
