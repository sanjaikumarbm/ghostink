# 🕶️ GhostInk

> Hide encrypted secrets inside plain text using invisible Unicode characters and password-based encryption.

---

## 📖 About the Project

GhostInk is a lightweight steganography tool that hides encrypted secret messages inside normal-looking text using invisible Unicode characters.

The hidden message cannot be seen visually and can only be revealed using the correct password.

---

## ✨ Features

- 🔐 Hide secret messages inside plain text  
- 🧠 AES-256 password-based encryption  
- 👻 Invisible Unicode (zero-width) steganography  
- 🔄 Encode and decode messages  
- ⚡ Fast and lightweight  

---

## 🛠 Technologies Used

- Node.js  
- TypeScript  
- Crypto API (AES Encryption)  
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
├── images/
│   └── output.png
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

## ▶️ Usage

### Encode Secret

```bash
npm run dev encode "Hello" "Top Secret Message" "mypassword"
```

### Decode Secret

```bash
npm run dev decode "PASTE_ENCODED_TEXT" "mypassword"
```

---

## 📸 Output Demo

<img width="599" height="90" alt="Screenshot 2026-05-29 230703" src="https://github.com/user-attachments/assets/443f20a0-aba2-4b88-92da-a70a6aa18804" />
<img width="650" height="70" alt="Screenshot 2026-05-29 230710" src="https://github.com/user-attachments/assets/c5b87484-2531-4ef0-9d0e-302f065b3ba6" />



---

## 🔒 Security

- AES-256 encryption  
- Password-derived keys  
- Invisible Unicode encoding  

---

## 🎯 Objective

- Text steganography  
- Data hiding techniques  
- Secure encrypted communication  

---

## 📌 Example

**Visible Text:**
```
Hello Friend!
```

**Hidden Secret:**
```
Meeting at 10 PM
```

**Final Output:**
```
Hello Friend!
```

But it secretly contains hidden encrypted data.

---

## 📜 License

MIT License
