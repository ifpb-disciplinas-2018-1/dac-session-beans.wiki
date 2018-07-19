# Aula prática

Desenvolva uma aplicação que realize os seguintes requisitos para a entidade `Contato`. 
As funcionalidades precisam estar disponíveis com UI (interface para o usuário) com um template usável tanto em um ambiente _Web_ quanto _standalone_. 

```java
class Contato{
    private String nome; 
    private String email;
    private String telefone;
    private LocalDate dataNascimento;
}
```

**Requisitos:**
* **RF01**: Pesquisar um contato pelo seu nome.
* **RF02**: Listar os contatos por ordem alfabética.
* **RF03**: Agrupar os contatos pela primeira letra de seu nome.
* **RF04**: Cadastrar um novo contato.
* **RF05**: Editar um contato existente.
* **RF06**: Excluir um contato existente.

**Observações:**
* **RF02** e **RF03** devem estar disponíveis, também, no módulo jse (_standalone_).
* tecnologias (lógica de negócio): EJB;
* infraestrutura: Docker;
* equipe: dois alunos;



