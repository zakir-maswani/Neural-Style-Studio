<div align="center">

# 🎨 Neural-Style-Studio

**Turn any photo into artwork with AdaIN neural style transfer, right in your browser.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.2.2-EE4C2C?logo=pytorch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.2-000000?logo=flask&logoColor=white)

</div>

## 🖼️ Examples

| Content | Style | Result |
|:---:|:---:|:---:|
| <img src="examples/Elon_Musk.jpg" width="220" alt="Content image"> | <img src="examples/style_image_01.jpg" width="220" alt="First style image"> | <img src="examples/result_image_01.jpg" width="220" alt="First stylized result"> |
| <img src="examples/Elon_Musk.jpg" width="220" alt="Content image"> | <img src="examples/style_image_02.jpg" width="220" alt="Second style image"> | <img src="examples/result_image_02.jpg" width="220" alt="Second stylized result"> |

## ✨ Features

- **Arbitrary style transfer:** use any style image, with no retraining per style.
- **Adjustable style strength:** an alpha slider from `0` (original content) to `1` (full style).
- **Simple web UI:** upload a content and a style image (`png`, `jpg`, `jpeg`) and view the result.
- **CPU inference:** the web app runs without a GPU.
- **Training script:** train your own decoder on your own datasets.

## 🧠 How It Works

```
Content image ─┐
               ├─► VGG encoder (relu4_1) ─► AdaIN ─► alpha blend ─► Decoder ─► Result
Style image ───┘
```

Adaptive Instance Normalization shifts the content features to match the mean and standard deviation of the style features:

```
AdaIN(c, s) = σ(s) · (c − μ(c)) / σ(c) + μ(s)
t           = α · AdaIN(c, s) + (1 − α) · c
```

The encoder is a fixed, pre-trained VGG network. Only the decoder is trained.

## 🚀 Getting Started

**Requirements:** Python 3.11, Git and [Git LFS](https://git-lfs.com) (the model weights are stored with LFS).

```bash
git lfs install
git clone https://github.com/zakir-maswani/Neural-Style-Studio.git
cd Neural-Style-Studio

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python app.py
```

Open http://localhost:5000.

> `app.py` starts with the Flask debugger enabled and is meant for local use. Use Gunicorn in production.

## 🏋️ Training

```bash
python train.py \
  --content_dir content_data \
  --style_dir style_data \
  --vgg vgg_normalised.pth \
  --epochs 20 \
  --save_interval 5
```

On Windows PowerShell, write the command on one line.

Always pass the three paths, because the defaults point to a local machine. Keep `--save_interval` less than or equal to `--epochs`, or no checkpoint is saved. The included images are only a small sample, so use much larger datasets for good results.

| Argument | Default | Description |
|---|---|---|
| `--batch_size` | `4` | Images per batch |
| `--lr` | `1e-4` | Learning rate |
| `--epochs` | `2` | Training epochs |
| `--content_weight` | `1.0` | Content loss weight |
| `--style_weight` | `5.0` | Style loss weight |
| `--save_interval` | `10` | Save every N epochs |

Checkpoints and sample outputs are written to `experiment/<name>/` (set the name with `--experiment`). To continue training, use `--resume` with `--decoder_path` and `--optimizer_path`.

## ☁️ Deployment

Start command for platforms such as Railway or Render:

```bash
gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --timeout 120
```

Make sure the platform downloads the Git LFS files. PyTorch and VGG need a good amount of memory, so very small instances may run out.

## 📁 Project Structure

```
Neural-Style-Studio/
├── app.py                 # Flask web app and inference
├── train.py               # Decoder training script
├── utils/
│   ├── models.py          # VGG encoder and decoder
│   └── utils.py           # AdaIN, dataset and transforms
├── templates/index.html   # Web interface
├── examples/              # Demo images
├── content_data/          # Sample content images
├── style_data/            # Sample style images
├── decoder_final.pth      # Trained decoder weights
├── vgg_normalised.pth     # Pre-trained VGG weights
└── requirements.txt
```

## 🤝 Contributing

Issues and pull requests are welcome. Fork the repo, create a branch, commit your changes and open a pull request.

## 🙏 Acknowledgements

- Method: Huang and Belongie, [*Arbitrary Style Transfer in Real-time with Adaptive Instance Normalization*](https://arxiv.org/abs/1703.06868), ICCV 2017.
- Based on [NST-Neural-Style-Transfer](https://github.com/codedbydevansh/NST-Neural-Style-Transfer-) by codedbydevansh.

## 👤 Author

**Zakir Maswani** · [@zakir-maswani](https://github.com/zakir-maswani)
