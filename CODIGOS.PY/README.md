# 📊 Pipeline ETL e Dashboard de Faturas Automatizado

[📥 Clique aqui para baixar o arquivo do Dashboard (.pbix)](https://1drv.ms/u/c/eb5e8b343f53d060/IQDp-xButg7nRqfcVcFO60L4ATddneE6hIqcVmQcAfnzE38?e=uLIeqf)

<img width="775" height="441" alt="Captura de tela 2026-02-27 135314" src="https://github.com/user-attachments/assets/bcd91e8d-5bbb-44b2-879b-810bbeadd5d1" />

## 📌 Sobre o Projeto
Este projeto consiste em um pipeline de dados completo (ETL - Extração, Transformação e Carga) totalmente automatizado. O objetivo é simular um cenário real de negócios onde faturas em formato PDF são geradas, lidas por um robô, tabuladas em uma base de dados (Excel) e visualizadas em um Dashboard interativo de Business Intelligence.

## ⚙️ Arquitetura e Fluxo de Dados

O projeto é dividido em três etapas principais:

1. **Geração de Dados (`COD_GERA_FATURAS.py`)**: Um script Python que utiliza a biblioteca `Faker` e `FPDF` para criar faturas fictícias em PDF, simulando o sistema de faturamento de uma empresa. Ele possui inteligência para ler a última fatura gerada e incrementar a numeração automaticamente.
2. **Extração e Transformação (`COD_EXTRAI_FATURAS.py`)**: O "robô" extrator. Ele varre a pasta de faturas, extrai os textos dos PDFs usando `pdfplumber`, limpa os dados usando `RegEx` e os consolida em uma planilha Excel.
3. **Automação (Windows Task Scheduler + `.bat`)**: Um script Batch executa o extrator diariamente de forma autônoma, garantindo que a base de dados esteja sempre atualizada sem intervenção humana.
4. **Visualização (Power BI)**: Um dashboard conectado à planilha Excel que consome os dados atualizados para gerar insights visuais sobre o faturamento.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Bibliotecas Python:** `os`, `re`, `faker`, `fpdf`, `pdfplumber`, `pandas`
* **Automação:** Windows Task Scheduler, Batch Scripts (`.bat`)
* **Armazenamento:** Microsoft Excel
* **Visualização:** Microsoft Power BI

## 🚀 Como Executar Localmente

### Pré-requisitos
* Python 3.13.5 instalado
* Bibliotecas necessárias: `pip install faker fpdf pdfplumber pandas openpyxl`

### Passos
   ```bash
   git clone https://github.com/jos77-collab/Pipeline-Faturas-PowerBI.git
