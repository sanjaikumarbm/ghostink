# GhostInk

> Hide encrypted secrets inside plain text using invisible Unicode characters and password-based encryption.

---

## 📖 About

GhostInk is a simple steganography project that hides encrypted secret messages inside normal-looking text using invisible Unicode characters.

The hidden message cannot be seen normally and can only be extracted using the correct password.

---

## ✨ Features

- Hide secret messages invisibly
- Password-based AES encryption
- Unicode zero-width steganography
- Encode & decode support
- Lightweight and fast

---

## 🛠 Technologies Used

- Node.js
- TypeScript
- Crypto API
- Unicode Zero Width Characters

---

## 📁 Project Structure

```txt
ghostink/
│
├── src/
│   ├── index.ts
│   ├── encode.ts
│   ├── decode.ts
│   ├── crypto.ts
│   └── unicode.ts
│
├── package.json
├── README.md
└── tsconfig.json
```

---

## 🚀 Installation

```bash
git clone https://github.com/YOUR_USERNAME/ghostink.git
cd ghostink
npm install
```

---

## ▶ Run Project

### Encode Secret

```bash
npm run dev encode "Hello" "Top Secret Message" "mypassword"
```

### Decode Secret

```bash
npm run dev decode "PASTE_ENCODED_TEXT" "mypassword"
```

---

## 🔒 Security

GhostInk uses:
- AES-256 encryption
- Password-derived keys
- Invisible Unicode encoding

---

## 📌 Example

Visible Text:

```txt
Hello Friend!
```

Hidden Secret:

```txt
Meeting at 10 PM
```

Output still looks like:

```txt
Hello Friend!
```

But secretly contains hidden encrypted data.

---

## 🎯 Objective

This project demonstrates:
- Text steganography
- Unicode encoding
- Secure hidden communication
- Password-based encryption

---

## 📜 License

MIT License
