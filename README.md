# 💰 MyToken (MYT) / MYToken Coin

![Solidity](https://img.shields.io/badge/Solidity-0.8.7-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-green)

## 🇧🇷 Descrição

Este é um **projeto simples de token ERC-20** desenvolvido em Solidity, como parte de um desafio de implementação.  
O contrato implementa a interface padrão **ERC20** com funcionalidades básicas de transferência, aprovação e consulta de saldo.

📌 **Principais características:**

- **Símbolo:** `MYT`
- **Nome:** `MYToken Coin`
- **Decimais:** `2`
- **Supply inicial:** `1.000.000 MYT` (atribuído ao criador do contrato)
- Baseado no padrão **ERC20** para compatibilidade com carteiras e DApps.

---

## ⚙️ Funcionalidades

- `totalSupply()` → Retorna o supply total.
- `balanceOf(address)` → Consulta o saldo de um endereço.
- `transfer(address, uint)` → Envia tokens para outro endereço.
- `approve(address, uint)` → Autoriza outro endereço a gastar tokens.
- `allowance(address, address)` → Verifica a permissão concedida.
- `transferFrom(address, address, uint)` → Transfere tokens usando uma autorização prévia.

---

## 📦 Exemplos de Transações

**🔹 Consultar Supply Total**

```solid
totalSupply()
// Resultado: 1000000
```

**🔹 Consultar Saldo**

```solid
balanceOf("0x1234...")
// Resultado: 1000000
```

**🔹 Transferir Tokens**

```solid
transfer("0xABCD...", 500)
// Transfere 500 MYT do remetente para "0xABCD..."
```

**🔹 Aprovar Gasto**

```solid
approve("0xABCD...", 1000)
// Permite que "0xABCD..." gaste até 1000 MYT
```

**🔹 Checar Permissão**

```solid
allowance("0x1234...", "0xABCD...")
// Resultado: 1000
```

**🔹 Transferir Tokens Usando Autorização**

```solid
transferFrom("0x1234...", "0xABCD...", 300)
// Transfere 300 MYT de "0x1234..." para "0xABCD..." usando a permissão
```

---

## 🚀 Como usar

1. **Clone** este repositório:

   ```bash
   git clone https://github.com/seu-usuario/mytoken.git
   ```

2. Abra no Remix IDE.

3. Cole o código no editor.

4. Compile usando a versão 0.8.7 do Solidity.

5. Faça o deploy na rede desejada (testnet ou local).

## 🇺🇸 Description

This is a simple ERC-20 token project developed in Solidity, created as part of a learning challenge.
The contract implements the standard ERC20 interface with basic transfer, approval, and balance query functions.

📌 **Key details**:

- **Symbol**: `MYT`
- **Name**: `MYToken Coin`
- **Decimals**: `2`
- **Initial Supply**: `1,000,000 MYT` (assigned to the contract creator)
- Based on the **ERC20** standard for wallet and DApp compatibility.

## ⚙️ Features

- `totalSupply()` → Returns the total supply.
- `balanceOf(address)` → Checks an address balance.
- `transfer(address, uint)` → Sends tokens to another address.
- `approve(address, uint)` → Authorizes another address to spend tokens.
- `allowance(address, address)` → Checks the granted allowance.
- `transferFrom(address, address, uint)` → Transfers tokens using prior approval.

## 🚀 How to Use

1. **Clone** this repository

```bash
  git clone https://github.com/seu-usuario/mytoken.git
```

2. Open in Remix IDE.

3. Paste the code into the editor.

4. Compile using Solidity 0.8.7.

5. Deploy on your desired network (testnet or local).

## 📦 Transaction Examples

**🔹 Check Total Supply**

```solid
totalSupply()
// Output: 1000000
```

**🔹 Check Balance**

```solid
balanceOf("0x1234...")
// Output: 1000000
```

**🔹 Transfer Tokens**

```solid
transfer("0xABCD...", 500)
// Transfers 500 MYT from sender to "0xABCD..."
```

**🔹 Approve Spending**

```solid
approve("0xABCD...", 1000)
// Allows "0xABCD..." to spend up to 1000 MYT
```

**🔹 Check Allowance**

```solid
allowance("0x1234...", "0xABCD...")
// Output: 1000
```

**🔹 Transfer Using Approval**

```solid
transferFrom("0x1234...", "0xABCD...", 300)
// Transfers 300 MYT from "0x1234..." to "0xABCD..." using allowance
```


