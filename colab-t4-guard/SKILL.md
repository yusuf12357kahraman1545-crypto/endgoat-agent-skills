---
name: colab-t4-guard
description: Agir Python, goruntu/video isleme ve PyTorch (CUDA) islerini yerel donanim yerine Google Colab T4 GPU uzerinde calistirir; is bitince zorunlu oturum kapatma kurallarini uygular.
---

# colab-t4-guard

## Ne zaman kullan
- OpenCV/PyTorch testleri, toplu gorsel isleme veya uzun video/3B render islerinde.
- Yerel ekran karti bellegi yetmediginde veya bilgisayarin bosta kalmasi gerektiginde.

## Adimlar
1. Baslamadan once kullaniciya Colab birim bakiyesini kontrol ettir.
2. Ozel gereksinim yoksa T4 GPU sec; betik basinda `torch.cuda.is_available()` kontrolu yap.
3. Yalnizca gerekli betigi ve girdileri gonder; uzun islerde ara kayit (checkpoint) al.
4. Ciktilari ONCE indir veya Drive'a kaydet, SONRA oturumu kapat. Notebook'un en son hucresine sunu koy:

```python
from google.colab import runtime
runtime.unassign()
```

## Guvenlik
- Acik oturum birim tuketmeye devam eder; hicbir oturumu bosta birakma.
- API anahtari, `.env` veya OAuth token'ini bulut ortamina yukleme.