Agora no droide-forms 1.2, foi aplicado recursos novos para melhorar o envio e construção de código.

**Release:**
* layout de envio Dinâmico (uso de atributos nas tags com manipulação dom)
* Ampliação da librarie javascript sendDroideForms novos eventos (droideclear,droideclone, droideonoff, droidecep)

## layout de envio Dinâmico

Eu criei uma lib chamada DroideLayout, esta lib controla os dom do layout de envio, com isso é possível fazer uma construção limpa de envio com recursos programados, possibilitando ocultar ou exibir campos antes do envio, clonar elementos para multiplos fileds.

Para Utilizar este recursos foram definidos campos reservados para manipulação do dom, que são:

### data-elemento
Agora este campo é obrigatório na versão 1.2 do droide-forms, ele é responsável para informar ao dom que neste campo existe uma variável que será substituída por um valor, isso se fez necessário por conta de recursos de clonagem e funções dentro do layout.
```html
<p data-elemento="name"><strong>Name:</strong> {name}</p>
<p data-elemento="phone">Phone: {phone}</p>
<p data-elemento="email">Email: {email}</p>
```


### data-turnon

Este atributo permite verificar se o campo foi clicado ou selecionado, e ativa os campos se for verdadeiro.

```html
<div data-turnon="tp_pessoa==Yes">
    <p data-elemento="cpf">CPF: {cpf}</p>
</div>
<div data-turnon="check_name==Ok">
    <p data-elemento="name">Name: {name}</p>
  </div>
```

No código acima ativamos a div quando o campo tp_pessoa for Yes, o campo nome será ativado se o campo check_name for iqual a Ok




