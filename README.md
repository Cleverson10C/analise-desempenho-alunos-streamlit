# 🎓 Painel de Desempenho Escolar

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-C73535?style=for-the-badge&logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![openpyxl](https://img.shields.io/badge/openpyxl-527866?style=for-the-badge)

## 📋 Sobre o projeto

O **Painel de Desempenho Escolar** transforma uma planilha de notas em uma visão do desempenho da turma e da evolução individual dos alunos.

### Como funciona na prática

1. A aplicação lê as quatro primeiras colunas de notas identificadas na planilha. Por aluno, calcula média, desvio padrão, diferença entre a maior e a menor nota e evolução da primeira para a quarta nota.
2. No painel, ajuste a média de corte para simular diferentes critérios de aprovação e observe como mudam os totais e a taxa de aprovação.

### Como o projeto é construído

O pandas calcula os indicadores, o Altair produz os gráficos e o Streamlit apresenta tabelas e métricas no navegador.

## Por que este projeto?

Este projeto destaca habilidades relevantes para o mercado de tecnologia e dados, incluindo:

- Desenvolvimento em Python
- Manipulação e análise de dados com Pandas
- Visualização de informações em interface interativa com Streamlit
- Organização de projetos com arquivos e estrutura simples
- Documentação clara e profissional para apresentação em portfólio

## ✨ Funcionalidades

- Leitura de dados a partir de arquivo Excel
- Visualização do desempenho dos alunos em uma interface interativa
- Organização de informações para facilitar a leitura e interpretação
- Estrutura preparada para evolução com novas métricas, filtros e relatórios

## 🛠️ Tecnologias

- Python 3.13+
- Streamlit
- Pandas
- OpenPyXL
- PowerShell (Windows)

## 🗂️ Estrutura do projeto

```text
analise-desempenho-alunos-streamlit/
├── analise_alunos.py  # Calcula métricas e apresenta o painel Streamlit
├── alunos_notas.xlsx  # Planilha de entrada com os alunos e suas notas
├── requirements.txt   # Dependências de análise de dados e visualização
└── README.md          # Documentação do projeto
```

## 📦 Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- Python 3.13 ou superior
- PowerShell no Windows

## 🚀 Como executar

No PowerShell, execute os comandos abaixo na raiz do projeto.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run analise_alunos.py
```

Coloque `alunos_notas.xlsx` na raiz do projeto e abra o endereço local exibido pelo Streamlit. Se a ativação do ambiente virtual estiver bloqueada, você pode executar os módulos diretamente com `.\.venv\Scripts\python.exe`.

## Dependências principais

| Dependência | Versão |
| --- | --- |
| Altair | `6.1.0` |
| pandas | `3.0.2` |
| Streamlit | `1.57.0` |
| openpyxl | `3.1.2` |

## 🔮 Próximos passos

- Adicionar filtros por turma, período ou aluno.
- Incluir gráficos comparativos de desempenho.
- Exportar relatórios em PDF ou Excel.
- Integrar com bancos de dados ou APIs.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
