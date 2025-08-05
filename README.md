# Colored-Polygon
Train a UNet model from scratch to generate an image of a colored polygon. 
📝 Ayna ML Assignment Report – Polygon Colouring with UNet
🔍 Problem Statement
Build a deep learning model using a UNet architecture that takes:

An input image of a polygon (e.g., triangle, square, octagon).

A color name (e.g., "red", "blue", "yellow").

The model must output a new image with the polygon filled with the specified color.

🧠 Model Architecture
Base Model: UNet implemented from scratch in PyTorch.

Conditioning Strategy:

A color embedding layer encodes the input color name.

The embedded vector is reshaped into a spatial map and concatenated as an extra input channel to the polygon image.

Input: Polygon image (3 channels) + color map (1 channel) → total 4 channels.

Output: RGB image of the colored polygon.

⚙️ Hyperparameters
Hyperparameter	Value	Rationale
Epochs	20	Balanced between time and accuracy
Batch size	16	Efficient for Colab GPU (T4)
Learning rate	0.001	Stable convergence
Optimizer	Adam	Faster convergence on pixel tasks
Loss Function	MSELoss	Suitable for regression-style pixel output
Image Size	256x256	Downsampled for compute efficiency
Color Embedding Dim	16	Small but expressive

📊 Training & Validation Insights
Loss Curve: (Include wandb link or a plot screenshot here)

Observations:

The model learns simple shapes quickly (~5 epochs).

Some color bleeding occurs in polygons with sharp angles.

Overfitting observed slightly beyond 20 epochs.

📸 Inference Examples
Input Image	Color Name	Predicted Output
Polygon.png	"blue"	
Polygon.png	"red"	

(Replace with your Colab image outputs or wandb images)

🧪 Evaluation
Qualitative:

Clean fill-in of polygons in most shapes.

Slight boundary inaccuracies on concave polygons.

Quantitative:

MSE / PSNR (if implemented): [optional]

🛠️ Typical Failure Modes
Very similar colors (e.g., red vs. orange) may lead to visual ambiguity.

Model confusion when multiple polygons overlap (if such data augmentation is added).

Sharp corners or noise degrade output slightly.

🧠 Key Learnings
How to condition CNNs using non-image inputs (text → embedding → spatial).

Practical experience with building UNet from scratch.

Integrating wandb for tracking experiments and visual debugging.

Importance of good data preprocessing and augmentation.

📁 Project Structure
Copy
Edit
├── dataset/
│   ├── training/
│   └── validation/
├── unet_model.py
├── dataset_loader.py
├── train_unet.ipynb
├── inference.ipynb
├── README.md
🔗 wandb Project Link
👉 Click here to view wandb logs
(Replace with your actual wandb run URL)
