# Ambiente de Trabalho

Este documento descreve, de forma **simples e objetiva**, como configurar um ambiente de desenvolvimento no **Windows** utilizando **WSL 2** com **Ubuntu 24.04 LTS**, além da instalação do **Node.js via NVM** e do **Docker Engine**.

---

## 1. Pré-requisitos no Windows

Instale no Windows (host):

- Git
- Visual Studio Code (VS Code)
- Windows Terminal (opcional – Microsoft Store)
- Docker Desktop (opcional – apenas se não for usar Docker Engine direto no WSL)

---

## 2. Instalação do WSL 2

> **Requisitos**
> - Windows 10 versão 2004 ou superior (Build 19041+)
> - Windows 11
>
> Caso esteja em versões anteriores, consulte:
> https://learn.microsoft.com/pt-br/windows/wsl/install-manual

### 2.1 Instalar o WSL

Abra o **PowerShell como Administrador** e execute:

```powershell
wsl --install
```

### 2.2 Instalar o Ubuntu 24.04 LTS

Se desejar instalar diretamente a distribuição:

```powershell
wsl --install -d Ubuntu-24.04
```

Alternativamente, você pode:
- Abrir a **Microsoft Store**
- Buscar por **Ubuntu 24.04 LTS**
- Instalar a distribuição

Após a instalação:
- Reinicie o computador, se solicitado
- Crie usuário e senha do Ubuntu

---

## 3. Atualização do Ubuntu (WSL)

Dentro do Ubuntu:

```bash
sudo apt update
sudo apt install -y wget ca-certificates build-essential curl
```

---

## 4. Instalação do NVM (Node Version Manager)

Execute o comando abaixo no Ubuntu:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

Adicione o NVM ao shell (`~/.bashrc`, `~/.profile` ou `~/.zshrc`):

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Recarregue o shell:

```bash
source ~/.bashrc
```

### 4.1 Instalar Node.js

Listar versões disponíveis:

```bash
nvm ls-remote
```

Instalar uma versão do Node.js:

```bash
nvm install v24.12.0
```

Definir como versão padrão:

```bash
nvm alias default v24.12.0
```

> **Observação:** a versão do Node.js pode ser ajustada conforme a necessidade do projeto.

Repositório oficial:
https://github.com/nvm-sh/nvm

---

## 5. Instalação do Docker Engine no WSL (Opcional)

O **Docker Engine** roda nativamente no Linux e é totalmente compatível com o WSL 2.

Documentação oficial:
https://docs.docker.com/engine/install/ubuntu/

### 5.1 Configurar o repositório do Docker

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

### 5.2 Instalar o Docker

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Verificar instalação:

```bash
docker ps
```

### 5.3 Permitir uso do Docker sem sudo

```bash
sudo usermod -aG docker $USER
```

Reinicie o WSL pelo Windows:

```powershell
wsl --shutdown
```

---

## 6. Observações Finais

- O Docker no WSL normalmente inicia automaticamente
- Para melhor integração com o VS Code, utilize a extensão **Remote - WSL**
- Mantenha o Ubuntu e os pacotes sempre atualizados

