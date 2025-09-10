# Guia Completo de Instalação e Uso do Kali Nethunter no Termux
**Créditos:** @vix.zap

---

## 📁 1. Permissão de armazenamento
No Termux, execute:
```bash
termux-setup-storage
```
🔹 Isso permitirá que o Termux acesse a memória do seu dispositivo.

---

## ⚙️ 2. Preparar o Termux e instalar ferramentas básicas
Atualize os repositórios:
```bash
pkg update -y
```

Atualize os pacotes:
```bash
pkg upgrade -y
```

Instale o `wget` para baixar arquivos:
```bash
pkg install wget -y
```

---

## 📥 3. Baixar e instalar o Kali Nethunter
Baixe o script de instalação:
```bash
wget -O install-nethunter-termux https://offs.ec/2MceZWr
```

Dê permissão de execução:
```bash
chmod +x install-nethunter-termux
```

Inicie a instalação:
```bash
./install-nethunter-termux
```

Durante a instalação:
- ✅ Escolha a **opção 1**
- ❌ Quando perguntar se deseja excluir arquivos, digite **`n`**

---

## 🖥 4. Iniciar a interface gráfica do Kali
No Termux, execute:
```bash
nh kex
```
🔹 Isso iniciará o servidor gráfico Kali, acessível via VNC Viewer em `localhost:1`.

---

## 🆕 5. Abrir outra sessão do Termux
Abra uma **nova aba ou sessão** no Termux para executar o Kali no terminal (sem interface gráfica).

Inicie o Kali com root emulado:
```bash
nh -r
```
🔹 Agora você pode executar comandos como root sem precisar da interface gráfica.

---

## 🔑 6. Configurar usuário e senha do Kali
No terminal do Kali, altere a senha do usuário `kali`:
```bash
passwd kali
```

Se estiver usando VNC para acessar a interface gráfica:
1. Abra o terminal do Kali no VNC.
2. Entre como root:
```bash
sudo -i
```
3. Digite a senha do root.
4. Atualize os repositórios do Kali:
```bash
apt update -y
```

---

## 💻 7. Instalar o VS Code no Kali
Para instalar o VS Code:
```bash
apt install code-oss
```

Volte para o usuário `kali` (se estiver como root):
```bash
exit
```

Abra o VS Code:
```bash
code
```

> Dica: Para criar um atalho rápido para abrir o VS Code, procure por **atalhos para Kali Termux** no YouTube.

---

## 🛠 8. Comandos úteis para gerenciar o Kali
| Comando            | Função                                      |
|-------------------|--------------------------------------------|
| `nh`              | Abrir Kali no terminal sem root            |
| `nh -r`           | Abrir Kali no terminal com root emulado    |
| `nh kex`          | Abrir interface gráfica Kali (localhost:1)|
| `nh kex kill`     | Fechar todas as interfaces Kali            |

> Após fechar com `nh kex kill`, você também pode usar **exit** nas notificações do Termux para encerrar a sessão.

---

## ✅ Pronto!
Seu Kali Nethunter está instalado, atualizado e pronto para uso no Termux.
