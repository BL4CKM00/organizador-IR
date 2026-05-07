# 📋 Organizador de Declaração de Imposto de Renda — Excel

> Desafio de projeto prático desenvolvido como parte da formação **Microsoft Excel com Inteligência Artificial** na plataforma [DIO — Digital Innovation One](https://www.dio.me).

---

## 📌 Sobre o Projeto

Este projeto tem como objetivo criar uma ferramenta no **Microsoft Excel** que ajude a organizar e reunir as informações essenciais para a **Declaração de Imposto de Renda Pessoa Física (IRPF)**.

A solução foi construída inteiramente no Excel, com recursos que tornam a ferramenta robusta, organizada e com interface amigável, incluindo:

- ✅ Menu de navegação com hiperlinks entre abas  
- ✅ Validações automáticas por dropdown  
- ✅ Cálculos e fórmulas dinâmicas  
- ✅ Formatação condicional e identidade visual  
- ✅ Links rápidos para portais oficiais  

---

## 🗂️ Estrutura do Arquivo

O arquivo `Organizador_IR_2025.xlsx` contém as seguintes abas:

| Aba | Descrição |
|-----|-----------|
| **MENU** | Tela inicial com cards de navegação e hiperlinks para cada seção |
| **TITULAR** | Dados pessoais do contribuinte com validações SIM/NÃO |
| **INFORMES** | Informes de rendimentos bancários com dropdown de banco e total automático |
| **NOTAS** | Registro de entradas mensais (holerites, aluguéis, freelances etc.) |
| **RESUMO** | Painel consolidado com fórmulas que puxam dados das demais abas e links rápidos para o e-CAC e Receita Federal |
| **TABELAS** | Lista de bancos para as validações por dropdown |

---

## ⚙️ Funcionalidades Implementadas

### 👤 Aba TITULAR
- Formulário com campos de dados pessoais
- Validação de lista (SIM/NÃO) para campos como "Houve Alterações", "Dependente Cônjuge" e "Residente no Exterior"
- Checklist de documentos necessários para a declaração

### 🏦 Aba INFORMES
- Suporte a até **5 instituições bancárias**
- Dropdown com lista completa de bancos brasileiros
- Fórmula `SUM` consolidando o total de rendimentos automaticamente
- Campo para nome do arquivo de anexo (PDF do informe)

### 📝 Aba NOTAS
- Tabela com **30 linhas** para lançamento de entradas mensais
- Dropdown de categoria: HOLERITE, ALUGUEL RECEBIDO, FREELANCE, PENSÃO RECEBIDA, RENDIMENTO BANCÁRIO, VENDA DE BENS, OUTROS
- Dropdown de banco vinculado à aba TABELAS
- Total automático com `SUM`

### 📊 Aba RESUMO
- Puxa automaticamente nome, CPF, nascimento e status do titular
- Exibe total bancário (INFORMES) e total de entradas (NOTAS)
- Calcula o **total geral consolidado**
- Links rápidos:
  - [e-CAC — Receita Federal](https://cav.receita.fazenda.gov.br)
  - [Download do Programa IRPF](https://www.gov.br/receitafederal/pt-br/centrais-de-conteudo/download/pgd/dirpf)
  - [Perguntas Frequentes IR](https://www.gov.br/receitafederal/pt-br/assuntos/meu-imposto-de-renda/perguntas-e-respostas)

---

## 🚀 Como Usar

1. Faça o download do arquivo `Organizador_IR_2025.xlsx`
2. Abra no **Microsoft Excel** (versão 2016 ou superior recomendada)
3. Comece pela aba **MENU** e navegue clicando nos cards
4. Preencha as informações na ordem:
   - `TITULAR` → `INFORMES` → `NOTAS`
5. Acesse `RESUMO` para ver o panorama consolidado dos seus dados

> ⚠️ **Atenção:** Esta ferramenta é auxiliar. Para a entrega oficial do IR, utilize o programa oficial da Receita Federal e, se necessário, consulte um contador.

---

## 🛠️ Tecnologias Utilizadas

- **Microsoft Excel** — criação da planilha, fórmulas e formatação
- **Recursos Excel**: `DataValidation`, `Hyperlinks`, `IFERROR`, `SUM`, `Named Ranges`

---

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, foram aplicados os seguintes conceitos:

- Criação e organização de múltiplas abas com navegação por hiperlinks
- Uso de validação de dados (listas dropdown) para evitar erros de preenchimento
- Aplicação de fórmulas dinâmicas com referência entre abas (`=IFERROR(TITULAR!C5,"...")`)
- Formatação profissional com paleta de cores padronizada
- Boas práticas de documentação e versionamento com Git/GitHub

---

## 🔗 Recursos Úteis

- [GitHub Quick Start — DIO](https://github.com/digitalinnovationone/github-quickstart)
- [Documentação do GitHub](https://docs.github.com/)
- [GitHub Markdown Guide](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Receita Federal — e-CAC](https://cav.receita.fazenda.gov.br)

---

## 👤 Autor

Desenvolvido como entrega do desafio **"Criando Um Organizador de Declaração de Imposto de Renda"**  
Plataforma: [DIO — Digital Innovation One](https://www.dio.me)  
Formação: Microsoft Excel com Inteligência Artificial

---

*"A organização financeira começa com um bom controle de dados."* 📊
