# PyTorch Deep Learning Notebooks

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

PyTorch ile derin öğrenmenin temelinden ileri uygulamalara uzanan pratik Jupyter Notebook örnekleri. Repository; veri hazırlama ve model oluşturma adımlarından eğitim, değerlendirme, transfer öğrenme, derin pekiştirmeli öğrenme ve Transformer tabanlı duygu sınıflandırmasına kadar farklı konuları içerir.

## Notebooklar

| Konu | Örnek | Kullanılan Teknolojiler |
| --- | --- | --- |
| **ANN** | MNIST el yazısı rakam sınıflandırması — [`01-ANN/ANN_Digit_Classification.ipynb`](01-ANN/ANN_Digit_Classification.ipynb) | PyTorch, MNIST, NumPy, Matplotlib |
| **CNN** | CIFAR-10 görüntü sınıflandırması — [`02-CNN/cnn.ipynb`](02-CNN/cnn.ipynb) | Konvolüsyonel sinir ağı, CIFAR-10 |
| **RNN** | Sine dalgası zaman serisi tahmini — [`03-RNN/rnn.ipynb`](03-RNN/rnn.ipynb) | Tekrarlayan sinir ağları, zaman serisi |
| **LSTM** | Örnek ürün yorumlarıyla sonraki kelime tahmini — [`04-LSTM/lstm.ipynb`](04-LSTM/lstm.ipynb) | LSTM, metin tokenizasyonu |
| **Transfer Learning** | Oxford Flowers 102 veri setinde önceden eğitilmiş MobileNetV2 ile çiçek sınıflandırması — [`05-Transfer-Learning/transfer_learning.ipynb`](05-Transfer-Learning/transfer_learning.ipynb) | MobileNetV2, transfer learning |
| **ResNets** | CIFAR-10 üzerinde Residual Network (ResNet) sınıflandırma — [`06-ResNets/resnets.ipynb`](06-ResNets/resnets.ipynb) | ResNet mimarisi, residual bağlantılar |
| **Deep Q-Learning** | Gymnasium'ın CartPole-v1 ortamında DQN ajanı — [`07-DQL/dql.ipynb`](07-DQL/dql.ipynb) | Gymnasium, deney tekrar belleği, hedef ağ |
| **Transformers** | Özel metin veri seti üzerinde duygu sınıflandırması — [`08-Transformers/transformers.ipynb`](08-Transformers/transformers.ipynb) | Çok başlı self-attention, Transformer Encoder, BCELoss |

## Öğrenilecek Konular

- PyTorch ile veri hazırlama, model tanımlama, eğitim ve değerlendirme iş akışını öğrenmek
- Görüntü verileri için ANN ve CNN mimarilerini uygulamak
- RNN ve LSTM ile ardışık veri ve metin problemlerini incelemek
- Önceden eğitilmiş ağırlıkları transfer learning kullanarak yeni görevler için uyarlamak
- Residual bağlantılarla derin CNN mimarilerini sınıflandırma için kullanmak
- Deep Q-Network, epsilon-greedy keşif ve deney tekrar belleğini anlamak
- Transformer tabanlı çok başlı self-attention ile metin duygu sınıflandırması yapmak

## Kurulum

Notebookları Jupyter Notebook, JupyterLab veya Google Colab'da açıp hücreleri sırasıyla çalıştırabilirsiniz.

Python 3 kurulu bir ortamda temel bağımlılıkları yükleyin:

```bash
python -m pip install torch torchvision numpy matplotlib scikit-learn seaborn tqdm jupyter
```

Derin pekiştirmeli öğrenme notebook'u için ayrıca Gymnasium yükleyin:

```bash
python -m pip install gymnasium
```

## Kullanım

Repository'yi klonlayın ve JupyterLab'i başlatın:

```bash
git clone https://github.com/omerbzk/pytorch-deep-learning-notebooks.git
cd pytorch-deep-learning-notebooks
jupyter lab
```

Notebooklar Colab ortamında da çalıştırılabilir. Veri setleri ve önceden eğitilmiş ağırlıklar gerektiğinde otomatik olarak indirilebilir.

CUDA destekli GPU isteğe bağlıdır; notebooklar mevcut olduğunda GPU'yu, aksi halde CPU'yu kullanır. GPU kurulumuna yönelik bilgi için [PyTorch'un resmi kurulum rehberine](https://pytorch.org/get-started/locally/) bakabilirsiniz.

## Önerilen Öğrenme Sırası

ANN → CNN → RNN → LSTM → Transfer Learning → ResNets → Deep Q-Learning → Transformers

Her notebook bir önceki konu üzerine geçerek temel sinir ağlarından görüntü sınıflandırma, metin işleme, pekiştirmeli öğrenme ve Transformer mimarisine kadar ilerler.

## Önemli Notlar

- Notebooklar eğitim amaçlıdır; eğitimin süresi ve sonuçları donanım, paket sürümleri ve random seed değerlerine göre değişebilir.
- Internet erişimi gereken örnekler, veri setlerini veya önceden eğitilmiş modelleri çalışma sırasında indirir.
- DQL notebook'u 250 bölüm üzerinden eğitim yapar ve CartPole-v1 performansını grafikle gösterir.
- Transformer notebook'u yaklaşık 390 örnekten oluşan özel pozitif/negatif metin veri setini kullanır ve 100 epoch eğitim sonrası test/train doğruluklarını raporlar.
