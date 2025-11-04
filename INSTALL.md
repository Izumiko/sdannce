# SDANNCE Installation Guide
To start with, clone the SDANNCE repository to your local machine, if not already:
```
git clone https://github.com/tqxli/sdannce.git
cd sdannce
```

## Environment Setup

### Modern Installation with uv (Recommended)

We recommend using [uv](https://github.com/astral-sh/uv) for fast, reliable Python package management:

```bash
# Install uv if you haven't already
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create and activate virtual environment
uv venv sdannce_env --python 3.13
source sdannce_env/bin/activate  # On Windows: sdannce_env\Scripts\activate

# Option 1: CPU-only installation
uv pip install -e .[cpu]

# Option 2: GPU installation
uv pip install -e .[gpu]
# Or specific CUDA version
# For CUDA 13.0:
uv pip install -e .[cu130]
# For CUDA 12.8:
uv pip install -e .[cu128]
# For CUDA 12.6:
uv pip install -e .[cu126]
```

### Alternative: pip with venv

If you prefer using standard pip:

```bash
# Create virtual environment
python -m venv sdannce_env
source sdannce_env/bin/activate  # On Windows: sdannce_env\Scripts\activate

# Option 1: CPU-only installation
pip install -e .[cpu]

# Option 2: GPU installation
pip install -e .[gpu]
# Or specific CUDA version
# For CUDA 13.0:
pip install -e .[cu130]
# For CUDA 12.8:
pip install -e .[cu128]
# For CUDA 12.6:
pip install -e .[cu126]
```

### Legacy Conda Installation

For backward compatibility, you can still use Conda:

```bash
# Option 1: Use the provided environment.yml file (recommended)
conda env create -f environment.yml
conda activate sdannce

# Option 2: Manual installation
conda create --name sdannce python=3.10
conda activate sdannce

# Install PyTorch 2.x (choose appropriate CUDA version for your system)
conda install pytorch torchvision torchaudio pytorch-cuda=12.8 -c pytorch -c nvidia
# or for CPU-only: conda install pytorch torchvision torchaudio cpuonly -c pytorch

pip install -e .
```

### System Requirements
- **Python**: 3.10 or higher
- **PyTorch**: 2.0 or higher (tested with PyTorch 2.5+)
- **Operating System**: Linux, macOS, Windows
- **GPU**: NVIDIA GPU with CUDA support (optional, but recommended for training)

### CUDA Compatibility
The installation supports PyTorch 2.x with CUDA 11.8+ or 12.x. Choose the appropriate PyTorch installation command based on your CUDA version.

### Troubleshooting
If you encounter issues with PyTorch installation:
1. Check your CUDA version: `nvidia-smi`
2. Visit https://pytorch.org/get-started/locally/ for the latest installation commands
3. For CPU-only installations, use the CPU-only PyTorch packages
4. With uv, try: `uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124` (adjust CUDA version as needed)