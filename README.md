# KOD ASİSTAN

## 7. ÖRNEK: HATALI GİRİŞ KONTROL ALGORİTMASI

### Sözde Kod

1. BAŞLA.
2. Sistem şifresini belirle. (şifre = "1234")
3. Kullanıcıdan şifre al (tahmin).
4. EĞER tahmin == şifre İSE:
   Ekrana "Giriş Başarılı, Hoş Geldiniz!" yazdır.
   7. adıma git.
5. DEĞİLSE:
   Ekrana "Hatalı şifre girdiniz, tekrar deneyiniz." yazdır.
6. 3. adıma git.
7. DUR.

### Akış Şeması

Akış şeması görseli aşağıda yer alacaktır.
## Akış Şeması

```mermaid
flowchart TD
    A([BAŞLA]) --> B[Şifre = 1234]
    B --> C[Kullanıcıdan Şifre Al]
    C --> D{Tahmin = Şifre?}

    D -->|Evet| E[Giriş Başarılı, Hoş Geldiniz!]
    E --> F([DUR])

    D -->|Hayır| G[Hatalı şifre girdiniz]
    G --> C
```
<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/dff1705f-c823-40c0-b3d8-84221d753ad9" />
