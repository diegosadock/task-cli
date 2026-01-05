# 📝 Task Tracker CLI

Um **aplicativo de linha de comando (CLI)** simples e funcional para gerenciar tarefas diretamente pelo terminal, desenvolvido em **Java** com foco em boas práticas, organização de código e persistência local em **JSON**.

---

## 🚀 Funcionalidades

* ➕ Adicionar tarefas
* ✏️ Atualizar descrição da tarefa
* 🗑️ Remover tarefas
* 🔄 Alterar status (`TODO`, `IN_PROGRESS`, `DONE`)
* 📋 Listar todas as tarefas
* 🔍 Listar tarefas por status
* 💾 Persistência automática em arquivo JSON

---

## 🛠️ Tecnologias utilizadas

* **Java 21**
* **Maven** (build e empacotamento)
* **Jackson (ObjectMapper)** para persistência em JSON
* **Arquitetura baseada em comandos** (Command Pattern)

---

## 📂 Estrutura do projeto

```
br.com.sadock.tasktracker
├── Main.java
├── commands
│   ├── AddCommand.java
│   ├── ListCommand.java
│   ├── UpdateCommand.java
│   ├── Command.java
│   └── CommandRegistry.java
├── model
│   └── Task.java
├── repository
│   ├── TaskRepository.java
│   └── JsonTaskRepository.java
└── status
    └── TaskStatus.java
```

---

## ▶️ Como executar o projeto

### 1️⃣ Pré-requisitos

* Java **21 ou superior** instalado
* Maven instalado e configurado no PATH

Verifique com:

```bash
java -version
mvn -version
```

---

### 2️⃣ Build do projeto

Na raiz do projeto:

```bash
mvn clean package
```

Isso irá gerar o arquivo:

```
target/tasktracker-0.0.1.jar
```

---

### 3️⃣ Executando o CLI

Todos os comandos seguem o padrão:

```bash
java -jar target/tasktracker-0.0.1.jar <comando> [argumentos]
```

---

## 📌 Comandos disponíveis

### ➕ Adicionar tarefa

```bash
java -jar target/tasktracker-0.0.1.jar add "Buy groceries"
```

Saída:

```text
Task added successfully (ID: 1)
```

---

### ✏️ Atualizar tarefa

```bash
java -jar target/tasktracker-0.0.1.jar update 1 "Buy groceries and cook dinner"
```

---

### 🔄 Alterar status

```bash
java -jar target/tasktracker-0.0.1.jar mark-in-progress 1
java -jar target/tasktracker-0.0.1.jar mark-done 1
```

---

### 📋 Listar tarefas

#### Todas as tarefas

```bash
java -jar target/tasktracker-0.0.1.jar list
```

#### Filtrar por status

```bash
java -jar target/tasktracker-0.0.1.jar list todo
java -jar target/tasktracker-0.0.1.jar list in-progress
java -jar target/tasktracker-0.0.1.jar list done
```

Exemplo de saída:

```text
[1] (TODO) Buy groceries {06/01/2026 22:41}
```

---

## 💾 Persistência

* As tarefas são armazenadas automaticamente no arquivo `tasks.json`
* O arquivo é criado na primeira execução
* Nenhum banco de dados é necessário

---

## 🧠 Conceitos aplicados

* Separação de responsabilidades
* Command Pattern
* Repository Pattern
* Domínio desacoplado da apresentação
* Persistência simples e eficiente

---

## 📈 Próximas melhorias (roadmap)

* Cores no terminal (ANSI)
* Autocomplete no terminal
* Comando `list --json`
* Ordenação por data ou status
* Testes unitários
* Instalação global (`task-cli`)

---

## 👨‍💻 Autor

**Diego Sadock**
Estudante de Ciência da Computação | Desenvolvedor Java

---

## 📄 Licença

Projeto livre para estudos e uso pessoal.


https://roadmap.sh/projects/task-tracker
