<div align="center">

# 🖼️ IMAGE ENCRYPTION TOOL

```text
$ python Task2.py
[+] input     : image file (JPG / PNG / BMP)
[+] key       : user-defined
[+] operation : pixel-level transform
[+] output    : encrypted_image.png
```

**Hide an image inside mathematics.**
Every pixel transformed with your key — unreadable without it.

</div>

---

## `> what_it_does`

- **Encrypt** an image pixel-by-pixel using a numeric key
- **Decrypt** it back with the same key
- Works on common formats: JPEG, PNG, BMP
- Built on Pillow + NumPy array operations

## `> how_it_works`

```text
image -> NumPy pixel array -> key-based math on every pixel
      -> scrambled image    -> reverse math with key -> original
```

## `> run_it`

```bash
pip install Pillow numpy
python Task2.py
```

Choose `e` to encrypt, `d` to decrypt, `q` to quit.

## `> stack`

```text
language  : Python 3
libraries : Pillow, NumPy
concept   : pixel manipulation, key-based transformation
origin    : Prodigy InfoTech cybersecurity internship task
```

## `> scope`

```text
mode : EDUCATIONAL
```

A learning project in image security. Production systems use
authenticated encryption (AES-GCM) — this shows the principle.

---

<div align="center">

```text
IMAGE ENCRYPTION :: every pixel, locked
```

</div>
