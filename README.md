# Cash-Hive
💰 Cash Hive

Cash Hive é um sistema de gestão financeira empresarial que ajuda a organizar, monitorar e analisar gastos e receitas.
O objetivo é oferecer controle simples e eficiente do fluxo de caixa, com relatórios em PDF e filtros dinâmicos.

✨ Funcionalidades

📌 Cadastro de despesas e receitas

📊 Painel de gastos fixos com filtros

🧮 Totalizador automático de despesas

📑 Exportação de relatórios em PDF

🔐 Gerenciamento de usuários (ativação/desativação de contas)

🌐 Interface responsiva em HTML, CSS e JavaScript

🛠️ Tecnologias Utilizadas

Frontend: HTML5, CSS3, JavaScript

Backend: PHP

Banco de Dados: MySQL

Bibliotecas:

jsPDF
 – para gerar relatórios em PDF

🚀 Como Executar o Projeto
Pré-requisitos

Servidor local (XAMPP, WAMP ou similar)

PHP >= 7.4

MySQL

Passos
# Clone o repositório
git clone https://github.com/seuusuario/cash-hive.git

# Mova os arquivos para a pasta do servidor local
ex: C:/xampp/htdocs/cash-hive

# Importe o banco de dados
mysql -u root -p cash_hive < database/cash_hive.sql

# Acesse no navegador
http://localhost/cash-hive

📂 Estrutura do Projeto
cash-hive/
│── assets/        # Arquivos estáticos (CSS, JS, imagens)
│── database/      # Script SQL do banco de dados
│── includes/      # Conexão e funções PHP
│── pages/         # Telas do sistema
│── index.php      # Página inicial
│── README.md      # Documentação

📌 Roadmap

 Implementar exportação em Excel

 Adicionar gráficos no dashboard

 Criar relatórios com filtros avançados

 Melhorar o design responsivo

👥 Contribuição

Faça um fork do projeto

Crie uma branch para sua melhoria (git checkout -b feature/minha-feature)

Commit suas alterações (git commit -m 'Adicionei nova feature')

Push para o repositório (git push origin feature/minha-feature)

Abra um Pull Request

📄 Licença

Este projeto está sob a licença MIT – veja o arquivo LICENSE
 para mais detalhes.