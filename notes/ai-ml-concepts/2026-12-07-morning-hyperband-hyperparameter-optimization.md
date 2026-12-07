# Hyperband Hyperparameter Optimization

**Category:** AI/ML Concepts  
**Date:** 2026-12-07 (morning)

---

# Hyperband Hyperparameter Optimization

Hyperband is an efficient, bandit‑based strategy for hyper‑parameter tuning that automatically allocates resources (e.g., training epochs) to a large pool of candidate configurations. It builds on **Successive Halving**: each round trains all candidates for a short budget, discards the worst performers, and continues training the survivors with a larger budget. Hyperband varies the initial budget and the number of configurations, effectively exploring many shallow runs while still allowing promising models to train longer.

**Why use it?**  
- **Speed:** It often finds good hyper‑parameters orders of magnitude faster than exhaustive grid search or random search.  
- **Scalability:** Works well with deep learning models where each full training run is costly.  
- **No hand‑tuned schedule:** The algorithm determines how many configurations to try at each budget automatically.

**Typical use cases** include tuning learning rates, dropout probabilities, or architecture choices for CNNs, transformers, and gradient‑boosted trees.

```python
from kerastuner import Hyperband
import tensorflow as tf

def build_model(hp):
    model = tf.keras.Sequential([
        tf.keras.layers.Dense(
            units=hp.Int('units', 32, 256, step=32),
            activation='relu'),
        tf.keras.layers.Dense(10, activation='softmax')
    ])
    model.compile(
        optimizer=tf.keras.optimizers.Adam(
            hp.Float('lr', 1e-4, 1e-2, sampling='log')),
        loss='sparse_categorical_crossentropy',
        metrics=['accuracy'])
    return model

tuner = Hyperband(
    build_model,
    objective='val_accuracy',
    max_epochs=30,
    factor=3,
    directory='my_dir',
    project_name='hyperband_demo')

tuner.search(x_train, y_train, validation_data=(x_val, y_val))
```
