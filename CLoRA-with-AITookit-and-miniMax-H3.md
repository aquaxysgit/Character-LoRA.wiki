## CLoRA with AITookit and miniMax H3

### 1 AI Toolkit

#### 1.1 설치
```
git clone https://github.com/ostris/ai-toolkit.gitcd ai-toolkit
python -m venv venv
venv\Scripts\activate
pip install --no-cache-dir torch==2.9.1 torchvision==0.24.1 torchaudio==2.9.1 --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt
```
#### 1.2 실행
```
cd ui
npm run build_and_start
```