# Azure server
# 1. mnt 폴더 owner 변경

```shell
sudo chown -R `whoami` /mnt 
```

# 2. anaconda 설치 
```
cd /mnt
wget https://repo.anaconda.com/archive/Anaconda3-2022.10-Linux-x86_64.sh
bash Anaconda3-2022.10-Linux-x86_64.sh

```

- 설치 진행 시 `enter` → `space` →`/mnt/anaconda3` 차례대로 입력


# 3 conda 실행 
```
source ~/.bashrc
conda create -n deduction python=3.8 -y
screen -S train
conda activate deduction

```

# 4. git clone 
```
cd /mnt
git clone https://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@github.com/pai-seocho/tax-refund-system

```

# 5. install python package 
> `conda activate deduction` 을 수행 후 아래 코드 실행
```
cd /mnt/deduction
pip install -r requirements-gpu.txt

```

# 6. install django
```python
python manage.py runserver 0.0.0.0:8000
```
