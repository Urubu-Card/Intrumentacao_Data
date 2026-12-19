<a id="readme-top"></a>

<div align="center">

# Instrumentação Data

**Estatística e incerteza de medição para instrumentação industrial.**

Aplicação web em Streamlit que calcula estatísticas descritivas, incerteza padrão,
incerteza expandida e intervalo de confiança de uma série de medições, gera gráficos
e exporta um relatório completo em PDF.

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://entrar.streamlit.app)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)

</div>

<details>
<summary><b>Índice</b></summary>

1. [Sobre o projeto](#sobre-o-projeto)
2. [Destaques](#destaques)
3. [Cálculos realizados](#cálculos-realizados)
4. [Gráficos e relatório](#gráficos-e-relatório)
5. [Tecnologias](#tecnologias)
6. [Estrutura do projeto](#estrutura-do-projeto)
7. [Começando](#começando)
8. [Uso](#uso)
9. [Roadmap](#roadmap)
10. [Autores](#autores)
11. [Agradecimentos](#agradecimentos)

</details>

---

## Sobre o projeto

![Tela da calculadora](docs/screenshot.png)

Em instrumentação, nenhuma medição é exata: todo resultado precisa vir acompanhado da
sua incerteza. Fazer esses cálculos à mão, para cada série de medições, é demorado e
sujeito a erro.

Este projeto foi desenvolvido no **SENAI Jairo Candido** como desafio da disciplina de
Instrumentação, proposto pelo prof. **Fabiano Luizon Campos**. A ideia foi criar uma
ferramenta web em que o aluno informa as medições e recebe, em segundos, a análise
estatística completa, os gráficos e um relatório pronto para entregar.

## Destaques

- **Análise completa em um clique:** média, variância, desvio padrão, incertezas e intervalo de confiança.
- **População ou amostra:** o usuário escolhe, e as fórmulas se ajustam automaticamente.
- **Quatro gráficos** que acompanham o tema claro ou escuro do Streamlit.
- **Relatório em PDF** com nome do usuário, data, resultados e gráficos.
- **Acesso com login:** senhas criptografadas com bcrypt e usuários armazenados no Firebase.

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Cálculos realizados

O usuário informa de 2 a 50 medições. A partir delas, a aplicação calcula:

| Grandeza | Fórmula | Observação |
|---|---|---|
| Média | x̄ = Σxᵢ / n | |
| Variância populacional | σ² = Σ(xᵢ − x̄)² / n | Modo "População" |
| Variância amostral | s² = Σ(xᵢ − x̄)² / (n − 1) | Modo "Amostra" |
| Desvio padrão | raiz quadrada da variância | Populacional ou amostral |
| Incerteza padrão | u = s / √n | Modo "Amostra" |
| Incerteza expandida | U = k · u, com k = 2 | Modo "Amostra" |
| Intervalo de confiança (95%) | x̄ ± t · u | t de Student com n − 1 graus de liberdade |

Os resultados são exibidos com 4 casas decimais.

## Gráficos e relatório

| Gráfico | O que mostra |
|---|---|
| Histograma | Distribuição das medições, com linha na média |
| Curva normal | Curva gaussiana com a média e o desvio padrão amostral |
| Intervalo de confiança | Histograma com a faixa de 95% destacada |
| Dispersão | Medições em ordem, com reta de tendência por mínimos quadrados |

O relatório em PDF (`relatorio_completo_estatistico.pdf`) reúne o nome do usuário,
a data e hora, todos os resultados e os quatro gráficos.

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| Streamlit | Interface web e hospedagem |
| NumPy | Cálculos numéricos |
| SciPy | Valor crítico t de Student |
| Matplotlib | Geração dos gráficos |
| Pandas | Manipulação de dados |
| fpdf2 | Geração do relatório em PDF |
| Firebase Admin | Armazenamento dos usuários |
| bcrypt | Criptografia das senhas |
| pytz | Fuso horário de São Paulo |

## Estrutura do projeto

```
Intrumentacao_Data/
├── .streamlit/                    # configurações e segredos do Streamlit
├── pages/                         # páginas adicionais do app
├── instumentacao_login.py         # ponto de entrada: tela de login
├── adicionarUsuariosStreamLit.py  # cadastro de usuários
├── bibliotecadbStreamlit.py       # conexão com o Firebase
├── calculadora.py                 # cálculos, gráficos e relatório PDF
├── instru_bliblioteca.py          # funções auxiliares
├── creditos.py                    # página de créditos
└── requirements.txt
```

## Começando

### Pré-requisitos

- Python 3.10 ou superior
- Um projeto no Firebase, com uma chave de conta de serviço

### Instalação

1. Clone o repositório
   ```bash
   git clone https://github.com/Urubu-Card/Intrumentacao_Data.git
   cd Intrumentacao_Data
   ```

2. Crie e ative um ambiente virtual
   ```bash
   python -m venv venv
   source venv/bin/activate        # Linux/macOS
   venv\Scripts\activate           # Windows
   ```

3. Instale as dependências
   ```bash
   pip install -r requirements.txt
   ```

4. Configure as credenciais do Firebase em `.streamlit/secrets.toml`

   <!-- COMPLETE: confira o nome da chave que o bibliotecadbStreamlit.py lê -->
   ```toml
   [firebase]
   type = "service_account"
   project_id = "seu-projeto"
   private_key = "..."
   client_email = "..."
   ```

   > Nunca faça commit deste arquivo. Ele deve estar no `.gitignore`.

## Uso

```bash
streamlit run instumentacao_login.py
```

1. Faça login ou cadastre um novo usuário.
2. Informe seu nome e escolha entre **População** ou **Amostra**.
3. Defina a quantidade de medições e preencha os valores.
4. Clique em **Confirmar e calcular**.
5. Veja os resultados e os gráficos, e baixe o relatório em PDF.

Ou use direto a versão online: **https://entrar.streamlit.app**

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Roadmap

- [x] Estatística descritiva e incertezas
- [x] Intervalo de confiança com t de Student
- [x] Gráficos e relatório em PDF
- [x] Login com senhas criptografadas
- [ ] Importar medições de um arquivo CSV
- [ ] Manter a proporção das imagens no PDF
- [ ] Usar o mesmo fuso horário na tela e no PDF
- [ ] Histórico de cálculos por usuário

## Autores

| [<img src="https://github.com/Urubu-Card.png" width="80"><br>Eduardo da Silva Oliveira](https://github.com/Urubu-Card) | [<img src="https://github.com/USUARIO-DA-BIANCA.png" width="80"><br>Bianca Oliveira](https://github.com/USUARIO-DA-BIANCA) |
|:---:|:---:|

## Agradecimentos

- Prof. **Fabiano Luizon Campos**, pela proposta do desafio
- Prof. **Everton**, pela orientação
- **SENAI Jairo Candido**

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>
