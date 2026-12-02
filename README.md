# 📦 Sistema de Estoque Convenção

Sistema desktop de controle de estoque de peças de almoxarifado, desenvolvido como projeto acadêmico (PIM IV) na graduação em Análise e Desenvolvimento de Sistemas da UNIP. A aplicação foi feita em **Python** com **CustomTkinter** e permite cadastrar peças, registrar entradas e saídas, acompanhar movimentações, receber alertas de estoque baixo e gerenciar requisições de compra com fluxo de aprovação.

Projeto desenvolvido por **Reynold João**.

## ✨ Funcionalidades

- Login com perfis de acesso (usuário, compras e outros)
- Controle de estoque com busca por nome ou código
- Cadastro, edição e exclusão de peças (código gerado automaticamente)
- Registro de entrada e saída de peças
- Histórico de movimentações com usuário, data, hora e ordem de serviço
- Alertas de estoque mínimo
- Requisições de compra, manuais e automáticas, com status: pendente, aprovada, recusada e comprado
- Aprovação e recusa de requisições conforme o perfil
- Importação e exportação de dados em Excel

## 📸 Telas do sistema

### Login
<img width="1863" height="906" alt="Captura de tela 2026-12-01 223922" src="https://github.com/user-attachments/assets/010541fc-c115-46a3-8f92-db1dbf0e428b" />


### Menu principal
<img width="1842" height="980" alt="Captura de tela 2026-12-01 223718" src="https://github.com/user-attachments/assets/117f218d-c167-4ff5-962a-13be413c9179" />


### Controle de estoque
<img width="1125" height="674" alt="Captura de tela 2026-12-01 223747" src="https://github.com/user-attachments/assets/bdd03ebf-dfe7-43df-89ff-d26cf0d99122" />


### Cadastro de peças
<img width="1125" height="676" alt="Captura de tela 2026-12-01 223813" src="https://github.com/user-attachments/assets/6021488d-4673-42b4-8ec7-208c631f8062" />


### Entrada e saída
<img width="1628" height="773" alt="Captura de tela 2026-12-01 223828" src="https://github.com/user-attachments/assets/2ea890b9-7e6d-43d7-8da8-7fa468a64dd5" />


### Alertas de estoque
<img width="1627" height="736" alt="Captura de tela 2026-12-01 224024" src="https://github.com/user-attachments/assets/3baf625d-a4b4-4cf0-8fa3-cc0df966fa8c" />


### Requisições de compra
<img width="1050" height="646" alt="Captura de tela 2026-12-01 224054" src="https://github.com/user-attachments/assets/fc59352f-53e6-49f7-9291-0000628285cb" />


## 🧰 Tecnologias

- Python
- CustomTkinter (interface gráfica desktop)
- SQL Server (banco de dados)
- Excel (importação e exportação)
- Visual Studio Code (ambiente de desenvolvimento)


## ▶️ Como executar

1. Instale o Python 3 e o SQL Server
2. Crie o banco de dados executando o script `.sql` do projeto
3. Configure a conexão com o banco (servidor, banco, usuário e senha)
4. Instale as dependências: `pip install -r requirements.txt`
5. Execute: `python main.py`
