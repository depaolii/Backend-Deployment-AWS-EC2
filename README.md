# Backend Deployment — AWS EC2

> Implantação de aplicação web Python (Flask) em instância EC2 da Amazon Web Services, como parte de atividade prática de infraestrutura em nuvem.

---

## Visão Geral do Projeto

Este repositório documenta o processo de **deploy de uma aplicação backend Python em uma instância EC2 da AWS (Amazon Web Services)**, utilizando o modelo de serviço **IaaS (Infrastructure as a Service)**. A aplicação implantada é o **Totem Digital do Neural Crew Zoo**, um sistema de informações interativo para zoológico, com interface web acessível via IP público da instância.

O trabalho prova, por meio de capturas de tela, que a instância foi criada, configurada e que a aplicação está em pleno funcionamento e acessível na internet.

---

## Objetivo do Trabalho

O professor solicitou a criação e configuração de uma instância EC2 na AWS para hospedar uma aplicação Python funcional, demonstrando domínio sobre:

- Criação e configuração de instância EC2 na AWS (Ubuntu Server)
- Configuração de **Security Groups** com regras de entrada e saída
- Conexão remota à instância via **SSH**
- Configuração do ambiente de execução Python (`venv` + dependências)
- Deploy e execução de uma aplicação web com servidor **Flask**
- Acesso à aplicação via **IP público** da instância na internet
- Registro do processo em capturas de tela como evidência

---

## O que foi Entregue

| Item | Status |
|---|---|
| Instância EC2 criada e configurada na AWS | ✅ |
| Security Group com porta 5000 liberada para acesso público | ✅ |
| Ambiente Python configurado com `venv` | ✅ |
| Aplicação Flask implantada e em execução na instância | ✅ |
| Acesso à aplicação via IP público confirmado no browser | ✅ |
| Capturas de tela da instância e da aplicação | ✅ |

---

## Estrutura do Repositório

```
Backend-Deployment-AWS-EC2/
├── Aplicação_na_AWS.docx   # Documento com as evidências fotográficas do deploy
└── README.md               # Documentação do projeto
```

### Estrutura da Aplicação Implantada na EC2

Dentro da instância EC2, a aplicação possui a seguinte estrutura:

```
Totem_Flexmedia/
├── app.py                  # Aplicação principal Flask (rotas e lógica)
├── voice_api.py            # API de voz (reconhecimento de voz)
├── requirements.txt        # Dependências Python do projeto
├── install_totem.sh        # Script de instalação automatizada
├── .env                    # Variáveis de ambiente (não versionado)
├── .env.example            # Modelo de variáveis de ambiente
├── static/                 # Arquivos estáticos (CSS, imagens, JS)
├── templates/              # Templates HTML renderizados pelo Flask (Jinja2)
├── data/                   # Dados da aplicação
└── venv/                   # Ambiente virtual Python
```

---

## Tecnologias Utilizadas

| Tecnologia | Descrição |
|---|---|
| **Python 3** | Linguagem principal da aplicação backend |
| **Flask** | Framework web leve para o servidor backend |
| **Jinja2** | Motor de templates HTML integrado ao Flask |
| **AWS EC2** | Instância de máquina virtual na nuvem (IaaS) |
| **Ubuntu Server 22.04** | Sistema operacional da instância EC2 |
| **Security Groups (AWS)** | Controle de acesso de rede (firewall virtual) |
| **SSH** | Protocolo de acesso remoto seguro à instância |
| **venv** | Ambiente virtual Python para isolamento de dependências |

---

## Como Executar / Reproduzir o Deploy

### Pré-requisitos

- Conta AWS ativa com acesso ao console EC2
- Par de chaves `.pem` gerado durante a criação da instância
- Terminal com cliente SSH disponível

### Passo a Passo

#### 1. Criar a Instância EC2

1. Acesse o **Console da AWS → EC2 → Launch Instance**
2. Escolha a AMI: **Ubuntu Server 22.04 LTS**
3. Tipo de instância: `t2.micro` (elegível ao Free Tier)
4. Crie ou selecione um **par de chaves** `.pem`
5. Configure o **Security Group**:
   - Porta `22` (SSH) — seu IP
   - Porta `5000` (Flask) — `0.0.0.0/0` (acesso público)
6. Confirme e inicie a instância

#### 2. Conectar à Instância via SSH

```bash
chmod 400 sua-chave.pem
ssh -i "sua-chave.pem" ubuntu@<IP-PUBLICO-DA-INSTANCIA>
```

#### 3. Configurar o Ambiente na Instância

```bash
# Atualizar pacotes do sistema
sudo apt update && sudo apt upgrade -y

# Instalar Python, pip e venv
sudo apt install python3 python3-pip python3-venv -y

# Clonar a aplicação do Totem
git clone <url-do-repositorio-do-totem>
cd Totem_Flexmedia

# Criar e ativar o ambiente virtual
python3 -m venv venv
source venv/bin/activate

# Instalar as dependências do projeto
pip install -r requirements.txt

# Configurar as variáveis de ambiente
cp .env.example .env
nano .env
```

#### 4. Executar a Aplicação

```bash
python app.py
```

A aplicação estará disponível publicamente em:

```
http://<IP-PUBLICO-DA-EC2>:5000/totem
```

> **Nota:** Para manter a aplicação ativa após encerrar a sessão SSH, utilize `nohup python app.py &` ou configure um serviço `systemd`.

---

## Evidências do Deploy

O arquivo [`Aplicação_na_AWS.docx`](./Aplicação_na_AWS.docx) contém as três capturas de tela exigidas pelo professor como comprovação do trabalho:

### Captura 1 — Terminal da Instância EC2 com o Servidor Rodando

Mostra a sessão SSH ativa dentro da instância Ubuntu na AWS. O diretório `Totem_Flexmedia` está listado com todos os seus arquivos (`app.py`, `voice_api.py`, `requirements.txt`, `venv`, `static`, `templates`, etc.). O servidor Flask foi iniciado com `python app.py` e está recebendo requisições HTTP reais, visíveis nos logs do terminal.

### Captura 2 — IP Público Único da Instância EC2

Comprova a criação e identificação da instância na AWS com seu **IP público exclusivo**: `13.222.15.239`. Esse IP é o endereço de acesso à aplicação pela internet.

### Captura 3 — Frontend da Aplicação no Browser

Acesso à interface web do **Neural Crew Zoo Totem** via browser, através do endereço `13.222.15.239:5000/totem`. A tela principal da aplicação é exibida com o menu interativo completo.

---

## Sobre a Aplicação Implantada

O **Neural Crew Zoo Totem** é um sistema de informações interativo para zoológico, desenvolvido com Flask. A interface apresenta um menu com as seguintes seções:

| Seção | Descrição |
|---|---|
| **Animais** | Conheça as espécies do zoológico |
| **Mapa** | Encontre atrações e localizações |
| **Programação** | Horários e eventos do dia |
| **Sobre** | Informações sobre o projeto |
| **Conversar** | Interação por voz com a aplicação |

---

## Conclusão / Resultados Obtidos

O trabalho foi concluído com êxito. Os principais resultados alcançados foram:

- **Provisionamento** de uma instância EC2 na AWS do zero, com configurações de rede e segurança adequadas
- **Configuração** completa do ambiente Python na instância remota via SSH
- **Implantação** de uma aplicação Flask funcional com múltiplas rotas, interface web e integração com API de voz
- **Acesso público** confirmado via browser, utilizando o IP público da instância na porta 5000
- **Compreensão prática** do modelo IaaS, com controle total sobre a infraestrutura, sistema operacional e runtime da aplicação

O deploy demonstra na prática o uso de **IaaS com AWS EC2**, aplicando conhecimentos de redes, segurança em nuvem e deployment de aplicações Python em ambiente de servidor real.

---

*Trabalho desenvolvido para a disciplina de infraestrutura em nuvem / backend. Neural Crew — 2026.*
