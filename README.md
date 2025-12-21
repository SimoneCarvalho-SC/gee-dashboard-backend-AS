# GEE Dashboard - Backend (API)

Este projeto consiste em um MVP (Minimum Viable Product) desenvolvido para fins acadêmicos, com o objetivo de visualizar e gerenciar dados de emissões de Gases de Efeito Estufa (GEE) por instalação.

O sistema é composto por:
- Um **backend** desenvolvido em Python com Flask (API REST)
- Um **frontend** desenvolvido em HTML, CSS e JavaScript puro, servido via Nginx

Este diretório contém o **backend** do projeto MVP GEE, implementado em **Python (Flask)**, com persistência em **SQLite** e documentação via **Swagger (Flasgger)**.

Toda a aplicação é executada em ambiente containerizado utilizando **Docker** e **Docker Compose**.

---

## 🔧 Instalação e Configuração

### Siga os passos abaixo para executar o projeto localmente:

#### Crie e ative um ambiente virtual:

python -m venv venv

venv\Scripts\activate

#### Instale as dependências:

pip install -r requirements.txt

#### Execute a aplicação:

python app.py

## A API estará disponível em:

http://127.0.0.1:5000/

## Acesse a documentação Swagger em:

http://127.0.0.1:5000/apidocs/

## Estrutura:

### app.py: ponto de entrada da aplicação

![alt text](image.png)

### routes/: rotas da API

![alt text](image-1.png)

### instalacao_schema.py: schema de validação

![alt text](image-2.png)

### model/: funções de acesso ao banco de dados

![alt text](image-4.png)

![alt text](image-5.png)

### swagger: documentação interativa com Flasgger

![alt text](image-6.png)

## Requisitos:

Python 3.10 ou superior

Flask

SQLite3

### 1. Clone o repositório
```bash
git clone <URL-do-repositório>
cd meu_app_api

---

### Siga os passos abaixo para executar através do Docker:

#### ✅ Pré-requisitos

- Docker Desktop instalado (no Windows, com WSL2 habilitado)

---

#### ▶️ Executar SOMENTE o backend via Docker

##### 1) Abrir um terminal
No VS Code:
- Menu **Terminal → New Terminal**

##### 2) Ir para a pasta do backend
```bash
cd meu_app_api

##### 3) Build da imagem
docker build -t gee_backend .

##### 4) Subir o container (expondo a porta 5000)
docker run --name gee_backend -p 5000:5000 gee_backend

## 🌐 Acessos

API (backend):

http://localhost:5000

Documentação Swagger:

http://localhost:5000/apidocs

## 🧪 Observações

### O Flask é iniciado escutando em 0.0.0.0 para permitir acesso externo ao container.

### O banco de dados utilizado é SQLite (arquivo local do projeto).

