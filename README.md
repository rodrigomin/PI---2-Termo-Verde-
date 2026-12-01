# Escritório de Projetos

Um sistema web desenvolvido para centralizar e organizar o gerenciamento de projetos, demandas e parcerias entre uma instituição de ensino e empresas parceiras.

O projeto foi desenvolvido como parte da disciplina Projeto Integrador II, do curso de Tecnologia em Sistemas Inteligentes da FATEC Shunji Nishimura de Pompeia.

## 1. Problema encontrado

A gestão de parcerias entre instituições de ensino e empresas envolve diferentes etapas, como cadastro de organizações, recebimento de propostas, encaminhamento de demandas, formalização de convênios e acompanhamento de documentos.

Quando essas informações são armazenadas em planilhas, documentos físicos ou arquivos separados, o processo pode apresentar dificuldades como:

- **Fragmentação das informações:** dados distribuídos em diferentes arquivos e locais.
- **Dificuldade de acompanhamento:** falta de uma visão centralizada sobre o andamento das propostas e demandas.
- **Rastreabilidade limitada:** dificuldade para identificar responsáveis, documentos relacionados e histórico das negociações.
- **Retrabalho administrativo:** necessidade de consultar e atualizar informações manualmente em diferentes registros.
- **Comunicação descentralizada:** dificuldade de manter as informações das empresas e de seus representantes organizadas.

<br>

### Solução proposta

O Escritório de Projetos propõe uma plataforma web para centralizar essas operações em um único ambiente. Por meio do sistema, é possível cadastrar empresas parceiras, registrar propostas externas, encaminhar demandas, administrar convênios e armazenar documentos de acompanhamento.

A aplicação também conta com diferentes níveis de acesso, permitindo que administradores gerenciem as informações gerais enquanto representantes externos consultam e acompanham os registros vinculados às suas respectivas empresas. Dessa forma, a solução busca melhorar a organização dos dados, facilitar o acompanhamento dos processos e proporcionar maior controle sobre as parcerias institucionais.

## 2. Arquitetura da solução

A aplicação utiliza uma arquitetura web baseada na separação entre interface, processamento das regras de negócio e persistência dos dados, sendo dividida em três camadas principais:

### 2.1. Camada de apresentação (Frontend)

Responsável pela interface de interação entre os usuários e o sistema.

Suas principais responsabilidades são:

- Apresentar formulários de cadastro e edição.
- Exibir informações de empresas, propostas e convênios.
- Disponibilizar telas de consulta e acompanhamento.
- Permitir a navegação conforme o perfil de acesso do usuário.

### 2.2. Camada de aplicação (Backend)

Responsável pelo processamento das solicitações e pela aplicação das regras de negócio.

Suas principais responsabilidades são:

- Validar os dados enviados pelos usuários.
- Controlar os processos de autenticação e autorização.
- Gerenciar sessões e permissões de acesso.
- Executar operações de inserção, consulta, atualização e exclusão.
- Processar arquivos e documentos relacionados aos registros.
- Estabelecer a comunicação entre a interface e o banco de dados.

### 2.3. Camada de dados (Database)

Responsável pelo armazenamento persistente das informações do sistema.

Entre as principais entidades do projeto estão:

- **Empresas Parceiras:** informações cadastrais das organizações.
- **Usuários:** dados de autenticação e identificação dos usuários.
- **Propostas Externas:** propostas e demandas registradas pelas empresas.
- **Encaminhamentos:** registros de direcionamento das propostas.
- **Convênios e Contratos:** informações sobre acordos formalizados.
- **Documentos de Acompanhamento:** arquivos e registros associados ao desenvolvimento das parcerias.

### 2.4. Fluxo de funcionamento

O fluxo geral da aplicação ocorre da seguinte maneira:

1. O usuário acessa a plataforma por meio do navegador.
2. O sistema realiza a autenticação e identifica seu perfil de acesso.
3. As solicitações são encaminhadas ao backend para validação e processamento.
4. O backend executa as operações necessárias no banco de dados.
5. Os resultados são retornados à interface para apresentação ao usuário.

```text
          USUÁRIO
             |
             v
     INTERFACE WEB
       (Frontend)
             |
             v
    APLICAÇÃO PHP
       (Backend)
             |
      Regras de negócio
      Autenticação
      Validações
             |
             v
      BANCO DE DADOS
          MySQL
             |
             v
     RESULTADOS NA INTERFACE
```

## 3. Tecnologias utilizadas

O projeto utiliza tecnologias voltadas ao desenvolvimento web, gerenciamento de dependências e persistência de dados.

| Tecnologia | Aplicação no projeto |
|---|---|
| PHP | Processamento no servidor e regras de negócio. |
| MariaDB | Armazenamento e gerenciamento dos dados relacionais. |
| HTML | Estruturação das páginas da aplicação. |
| CSS | Estilização e organização visual das interfaces. |
| JavaScript | Comportamentos e interações no frontend. |
| Composer | Gerenciamento de dependências PHP. |
| Phinx | Gerenciamento de migrações e estrutura do banco de dados. |
| PHPMailer | Biblioteca para envio de e-mails. |

### Bibliotecas e dependências

As dependências PHP são gerenciadas pelo Composer e estão declaradas nos arquivos `composer.json` e `composer.lock`.

Entre as bibliotecas utilizadas estão:

- **Phinx:** ferramenta para versionamento e gerenciamento de alterações na estrutura do banco de dados.
- **PHPMailer:** biblioteca utilizada para implementar funcionalidades de envio de e-mails.

## 4. Diretório de pastas

A estrutura do projeto está organizada em diretórios que separam os componentes da aplicação, scripts, arquivos de interface, estilos e funcionalidades do sistema.

```text
PI---2-Termo-Verde/
│
├── db/
│   └── Arquivos relacionados às migrations e seeds via Phinx
│
├── escritorio-projetos/
│   │
│   ├── app/
│   ├── components/
│   ├── database/
│   ├── js/
│   ├── scripts/
│   ├── src/
│   ├── styles/
│
├── .gitignore
├── composer.json
├── composer.lock
├── phinx.php
└── README.md
```

### Descrição dos diretórios e arquivos

| Diretório / Arquivo | Descrição |
|---|---|
| `db/` | Reúne arquivos relacionados às migrations e seeds implementadas via Phinx. |
| `escritorio-projetos/` | Diretório principal da aplicação web, contendo seus componentes, funcionalidades e interfaces. |
| `app/` | Diretório destinado aos componentes da aplicação e à organização de sua lógica interna. |
| `components/` | Reúne componentes reutilizáveis utilizados na construção das interfaces do sistema. |
| `database/` | Diretório relacionado à criação e organização do banco de dados. |
| `js/` | Armazena os arquivos JavaScript responsáveis pelas interações e funcionalidades do frontend. |
| `scripts/` | Reúne scripts auxiliares utilizados na execução e no suporte às funcionalidades do sistema. |
| `src/` | Diretório destinado aos arquivos-fonte e componentes do projeto. |
| `styles/` | Contém os arquivos CSS responsáveis pela estilização e apresentação visual da aplicação. |
| `.gitignore` | Define os arquivos e diretórios que não devem ser versionados pelo Git. |
| `composer.json` | Declara as dependências e configurações do projeto PHP. |
| `composer.lock` | Registra as versões específicas das dependências instaladas. |
| `phinx.php` | Arquivo de configuração da ferramenta Phinx para gerenciamento de migrações do banco de dados. |
| `README.md` | Documentação principal do projeto |

## 5. Como inicializar localmente

Para executar o projeto em ambiente local, é necessário preparar o ambiente PHP, configurar o banco de dados e instalar as dependências da aplicação.

### 5.1. Pré-requisitos

Antes de iniciar, certifique-se de possuir:

- PHP instalado e configurado.
- MariaDB.
- Composer.
- Servidor web Apache ou equivalente.
- Git.

### 5.2. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/rodrigomin/PI---2-Termo-Verde-.git
```

Entre no diretório do projeto:

```bash
cd PI---2-Termo-Verde-
```

### 5.3. Instalar as dependências

Com o Composer instalado, execute na raiz do projeto:

```bash
composer install
```

Esse comando instala as bibliotecas declaradas no `composer.lock`, incluindo as dependências necessárias para o funcionamento da aplicação.

### 5.4. Configurar o banco de dados

1. Inicie o serviço MariaDB.
2. Acesse o gerenciador de banco de dados, como o phpMyAdmin.
3. Crie o banco de dados utilizado pela aplicação.
4. Importe os arquivos SQL disponibilizados no diretório `db/`, quando aplicável.
5. Configure as credenciais de conexão no arquivo de configuração utilizado pelo backend.

As informações de conexão devem corresponder ao ambiente local:

```text
Host: localhost
Porta: 3306
Banco de dados: nome_do_banco
Usuário: seu_usuario
Senha: sua_senha
```

**Importante:** os nomes do banco, usuário e senha devem ser ajustados conforme a configuração local e os parâmetros esperados pela aplicação.

### 5.5. Configurar as migrações

O projeto possui configuração do Phinx por meio do arquivo `phinx.php`.

Caso a estrutura do banco seja gerenciada por migrações, configure a conexão no arquivo correspondente e execute, na raiz do projeto:

```bash
vendor/bin/phinx migrate
```

O comando aplica as migrações pendentes de acordo com a configuração do projeto.

### 5.6. Executar a aplicação

Com as dependências instaladas e o banco de dados configurado, disponibilize a pasta da aplicação no servidor Apache.

No XAMPP, por exemplo, coloque o projeto dentro de `htdocs` e inicie os serviços Apache e MySQL.

Depois, acesse pelo navegador o endereço correspondente à pasta da aplicação:

```text
http://localhost/PI---2-Termo-Verde-/escritorio-projetos/
```

Caso utilize outro servidor ou configure um Virtual Host, ajuste o endereço conforme o ambiente.

## 6. Considerações finais

O Escritório de Projetos foi desenvolvido com o objetivo de aplicar conceitos de engenharia de software, desenvolvimento web e modelagem de bancos de dados relacionais em um cenário institucional.

A solução integra diferentes etapas do gerenciamento de parcerias em uma plataforma centralizada, contribuindo para a organização das informações, o acompanhamento das demandas e a melhoria dos processos administrativos.

O projeto também proporcionou a aplicação prática de conhecimentos relacionados ao desenvolvimento Full Stack, integração com banco de dados, controle de acesso e organização de sistemas.

## 7. Equipe de desenvolvimento

| Área | Integrantes |
|---|---|
| Front-end | Rodrigo Minoti, Flávio Ricardo e Emmanuel Henrique |
| Back-end | Eduardo Teiken, Rodrigo Minoti e Eduardo Furlanetto |
| Banco de Dados | Eduardo Furlanetto e João Victor Fernandes |
