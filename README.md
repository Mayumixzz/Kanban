# Kanban Board

Quadro Kanban local para organizar tarefas e acompanhar seu progresso por meio de uma interface visual. O projeto utiliza Python para gerar uma página HTML autônoma, com CSS e JavaScript responsáveis pela interface e pela interação.

## Funcionalidades

- Quatro colunas iniciais: A Fazer, Em Progresso, Revisão e Concluído.
- Criação, edição, exclusão e movimentação de cartões por arrastar e soltar.
- Cadastro de título, descrição, tag e prazo para cada tarefa.
- Adição de novas colunas e contagem de cartões por coluna.
- Persistência automática no navegador por meio de `localStorage`.
- Importação e exportação do quadro em JSON.
- Interface responsiva.

## Tecnologias

| Tecnologia | Responsabilidade |
| --- | --- |
| Python 3 | Geração do arquivo HTML |
| HTML5 e CSS3 | Estrutura e apresentação da interface |
| JavaScript | Gerenciamento de estado, eventos e persistência |
| JSON | Intercâmbio dos dados |
| Git e GitHub | Controle de versão |

## Como executar

Pré-requisitos: Python 3, Git e um navegador atualizado. Não há dependências Python externas.

```bash
git clone https://github.com/Mayumixzz/Kanban.git
cd Kanban
python kanban.py
```

Abra o arquivo `kanban.html`, gerado na pasta atual, no navegador.

## Estrutura do projeto

```text
Kanban/
├── kanban.py     # Código-fonte e gerador da aplicação
├── .gitignore   # Exclusões do controle de versão
└── README.md    # Documentação
```

O arquivo `kanban.html` é gerado durante a execução.

## Fluxo da aplicação

1. Execute o script Python para gerar a interface HTML.
2. Abra a interface no navegador.
3. Crie ou movimente cartões entre as colunas.
4. O JavaScript atualiza o estado e salva os dados localmente.
5. Exporte o JSON para manter uma cópia do quadro ou importe uma cópia anterior.

## Escopo e limitações

O projeto é uma aplicação local: não possui servidor, autenticação, banco de dados remoto ou sincronização entre dispositivos. A disponibilidade do armazenamento e da área de transferência depende do navegador. Utilize a exportação JSON como cópia de segurança.

Este projeto demonstra fundamentos de desenvolvimento web, organização de tarefas, manipulação de dados JSON e versionamento de código.

---

## English summary

A local Kanban board built with Python, HTML, CSS, and JavaScript. It provides task creation and editing, drag-and-drop between columns, browser-based persistence, and JSON import/export. Run `python kanban.py` and open the generated `kanban.html` in your browser.

**Author:** [Fernanda Mayumi Sato](https://github.com/Mayumixzz)
