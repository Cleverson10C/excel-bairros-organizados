# 🏘️ Organização de Planilhas por Bairro

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![openpyxl](https://img.shields.io/badge/openpyxl-527866?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)

## 📋 Sobre o projeto

O projeto **Organização de Planilhas por Bairro** automatiza a tarefa de dividir uma lista de pessoas em abas do Excel conforme o bairro.

### Como funciona na prática

1. Use a aba **Base de Dados** de `Bairros.xlsx` com data de nascimento, nome e bairro. O script lê cada linha e cria uma aba quando encontra um bairro ainda sem destino.
2. Os dados e a formatação das células são copiados para as abas correspondentes. O resultado é salvo em `Bairros_organizados.xlsx`.

### Como o projeto é construído

O Python usa openpyxl para ler o arquivo, criar abas e preservar a formatação. O relatório fica em um novo arquivo para manter a planilha de entrada.

## ✨ Funcionalidades

- Criação automática de abas para cada bairro.
- Copia os dados de **Data de Nascimento**, **Pessoa** e **Bairro** para a aba correspondente.
- Mantém o estilo do cabeçalho original.
- Gera um novo arquivo Excel com os dados organizados.

## 🛠️ Tecnologias

- [Python 3](https://www.python.org/)
- [openpyxl](https://openpyxl.readthedocs.io/en/stable/) → manipulação de arquivos Excel.
- Biblioteca `copy` para replicar estilos de células.

## 🗂️ Estrutura do projeto

```text
excel-bairros-organizados/
├── app.py                    # Distribui os registros por bairro e copia a formatação das células
├── Bairros.xlsx              # Planilha de entrada com a aba Base de Dados
├── Bairros_organizados.xlsx  # Planilha de saída com uma aba por bairro
└── README.md                 # Documentação do projeto
```

## 🚀 Como executar

1. Coloque os dados na aba **Base de Dados** de `Bairros.xlsx` usando as colunas **Data de Nascimento**, **Pessoa** e **Bairro**.
2. Instale o openpyxl e execute o script na pasta do projeto.

   ```bash
   python -m pip install openpyxl
   python app.py
   ```

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
