# Sphinx Needs + Useblocks Ecosystem PoC

Esta é uma Prova de Conceito (PoC) que demonstra a integração do **Sphinx Needs** com o ecossistema **Useblocks** (UBCode e UBTrace).

## 🚀 Visão Geral

O projeto utiliza o Sphinx Needs para gerenciar requisitos e casos de teste como código, permitindo rastreabilidade total entre a documentação e a implementação.

### Componentes do Ecossistema

1.  **Sphinx Needs**: Motor principal para definição de requisitos (`.. req::`) e testes (`.. test::`).
2.  **UBCode**: Extensão para VS Code que fornece inteligência de IDE para os itens do Sphinx Needs (navegação, autocompletar, validação).
3.  **UBTrace**: Ferramenta para geração de relatórios de rastreabilidade avançados e conformidade (ex: ISO 26262).

## 📁 Estrutura do Projeto

- `docs/`: Contém a documentação Sphinx e as definições de requisitos.
- `src/`: Contém o código-fonte Python vinculado aos requisitos.
- `.github/workflows/`: Pipeline de CI para validação automática da documentação.

## 🛠️ Como Executar Localmente

1.  Instale as dependências:
    ```bash
    pip install sphinx sphinx-needs
    ```
2.  Gere a documentação:
    ```bash
    cd docs
    make html
    ```
3.  Visualize o resultado em `docs/_build/html/index.html`.

## 🔌 Integração com UBCode

Para utilizar o UBCode neste projeto:
1. Instale a extensão **UBCode** no VS Code.
2. Abra a pasta raiz do projeto.
3. O UBCode detectará automaticamente os requisitos definidos em `docs/index.rst`.

---
Desenvolvido como uma PoC para demonstração de Engenharia de Requisitos moderna.
