# 🏘️ Organização de Planilhas por Bairro

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![openpyxl](https://img.shields.io/badge/openpyxl-527866?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)

## 📋 Sobre o projeto

Este projeto automatiza a organização de dados em planilhas Excel, separando informações de pessoas por **bairro**.  
A partir de uma aba chamada **"Base de Dados"**, o script percorre todas as linhas e distribui os registros em novas abas correspondentes a cada bairro encontrado.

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

| Arquivo | Finalidade |
| --- | --- |
| `desafio_bairros.py` | Script principal. |
| `Bairros.xlsx` | Planilha de entrada. |
| `Bairros_organizados.xlsx` | Planilha de saída, com uma aba por bairro. |

## 🚀 Como executar

1. Coloque os dados na aba **Base de Dados** de `Bairros.xlsx` usando as colunas **Data de Nascimento**, **Pessoa** e **Bairro**.
2. Instale o openpyxl e execute o script na pasta do projeto.

   ```bash
   python -m pip install openpyxl
   python desafio_bairros.py
   ```

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
