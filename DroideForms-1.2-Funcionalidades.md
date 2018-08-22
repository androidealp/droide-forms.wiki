Agora no droide-forms 1.2, foi aplicado recursos novos para melhorar o envio e construção de código.

**Release:**
* layout de envio Dinâmico (uso de atributos nas tags com manipulação dom)
* Ampliação da librarie javascript sendDroideForms novos eventos (droideclear,droideclone, droideonoff, droidecep)

## Envio para múltiplos e-mails

Existe o recurso de adicionar uma cópia para o remetente customizada, ativando a opção "Remetente recebe Cópia", e customizando a mensagem de retorno em "Cópia para o remetente" você pode usar a variável {mensagem_retorno} para pegar a mensagem de retorno de sucesso, ideal se estiver utilizando um plugin que manipule o trigger onDroideformsbeforeInitRemententeMensagem ou onDroideformsBeforeLayout.

Para receber uma cópia real para multiplos e-mails estáticos, coloque os e-mails no campo "email para" separando os e-mails com ";"

## layout de envio Dinâmico

Criado uma lib chamada DroideLayout, esta lib controla os dom do layout de envio, com isso é possível fazer uma construção limpa de envio com recursos programados, possibilitando ocultar ou exibir campos antes do envio, clonar elementos para múltiplos fileds.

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

### data-boxforeach and data-foreach

Estes atributos são importantes para recursos de clone no código html de envio, eles interpretam uma matriz de dados para 
popular as variáveis definidas em data-foreach.

O data-boxforeach serve para identificar o grupo de elementos que serão clonados, o data-foreach informa que para cada grupo existe determinados campos para replicação.


```html
<div data-boxforeach="div_phones"  style='background:#eee; padding:5px; margin-top:5px; margin:bottom:5px;'>
        <p data-foreach="name">Name: {name}</p>
        <p data-foreach="phone">Phone: {phone}</p>
</div>
```

### data-elemento="mensagem_retorno"
Este recurso é ideal para a mensagem do destinatário, onde pega o retorno de sucesso e coloca no layout de envio

Segue exemplo para o destinatário:

```
<p data-elemento="nome">Prezado cliente {nome},</p>
<p><strong data-elemento="mensagem_retorno">{mensagem_retorno}</strong></p>

```

Segue exemplo do html de envio:

```html
<button>ADD New</button>
<div class="clone">
   <input type="text" name="div_phones[name][]"  placeholder="Name" />
   <input type="text" name="div_phones[phone][]"  placeholder="Phone" />
</div>

```

**Observer que é muito importante definir o nome que está no boxforeach dentro do field name, e o campo como matrix para funcionar corretamente, estes dados serão tratados pela lib DroideLayout e precisão estar neste formato.**


## librarie javascript sendDroideForms

Para corresponder ao layout foi desenvolvido eventos prontos para dinamismo no formulário, caso deseja utilizar é necessário a ativação do evento 

```html
<script>
var j = jQuery.noConflict();
j(document).ready(function(){
sendDroideForms.allEvents();

});
</script>
```


### data-droideenable

Este campo é importante para ativar ou desativar elementos clicados, ele trabalha bem com radio e checkbox.

```php
  <?php
          $pfisicacheck = [
            'show'=>'#divcpf',
            'hide'=>'#divcnpj,#divie,#divinsento'
          ];
         
            $pjuridicacheck = [
            'show'=>'#divcnpj,#divie,#divinsento',
            'hide'=>'#divcpf'
          ];

         ?>

<p><label class="uk-margin-small-top"><input type="radio" name="tp_pessoa" data-droideenable='<?=json_encode($pfisicacheck)?>' value="Pessoa Física"> Pessoa Física</label>

<label class="uk-margin-small-top"><input type="radio" name="tp_pessoa" data-droideenable='<?=json_encode($pjuridicacheck)?>' checked value="Pessoa Jurídica"> Pessoa Jurídica</label></p>

<input id="divcpf" style="display:none" />
<input id="divcnpj" style="display:none" />
<input id="divie" style="display:none" />
<input id="divinsento" style="display:none" />

```

** os dados são passados para data-droideenable no formato json, neste dados você informa os campos que deseja ativar ou desativar nas keys show e hide**

### droideonoff

droideonoff é ideal para campos selects, tem praticamente a mesma funcionalidade que o droideenable porém você consegue distinguir se o valor será igual o diferente no option.

```html
<?php 
  $select = [
                'equal'=>[
                  'opt'=>'optionvalue',
                  'on'=>"input[value='Hot Fuzz']"
                ],
                'diferent'=>[
                  'opt'=>'optionvalue',
                  'off'=>'input[value='Hot Fuzz']'
                ]
              
              ];
?>

 <select class="uk-width-1-1" name="optionname" data-turnonoff='<?=json_encode($select)?>'>
                <option value="">teste</option>
                <option value="optionvalue">Valor1</option>
                <option value="optionvalue1">Valor2</option>
                <option value="optionvalue2">Valor3</option>
             </select>

```

### droideclone

Este campo foi projetado para clonar fields ou box atravez de uma matrix informada.

```php
 <?php
  $clone = [
    'clonar'=>'#object_clone',
    'in'=>'#areas',
    'classbox'=>'.subnivel'
  ];

 ?>

<button type="button" name="button" class="uk-button uk-button-primary" data-droideclone='<?=json_encode($clone)?>'>Add new</button>

```
**No campo "clonar" deve informar o objeto a ser clonado, o "in" onde irá enviar o clone, o classbox  a classe que será aplicada para cada novo clone **

### droideclear

Recurso para limpar todos os campos do clone, este recurso remove todas as fields inseridas através do clone, informe o elemento do clone que deseja remover.

```html
<button type="button" name="button" class="uk-button uk-button-default" data-droideclear='#areas'>Clear Clone</button>
```

### droidecep

Este recurso usa a api do Viacep para trazer os dados de endereço e inseri-los nas fields especificadas por matriz de dados.

```php
<?php
         $buscacep2 = [
           'elcep'=>'.buscaemp-cep',
           'fieldssearch'=>[
             'logradouro'=>'.emp-logradouro',
             'bairro'=>'.emp-bairro',
             'localidade'=>'.emp-localidade',
             'uf'=>'.emp-uf'
           ]
         ];

         ?>

<div class="uk-width-1-2">
            <input class="uk-width-3-4 buscaemp-cep" name="entrega-cep" data-mask="00000-000" type="text" placeholder="CEP"> <span data-droidecep='<?php echo json_encode($buscacep2) ?>' class="uk-button btn-validar uk-button-primary">check CEP</span>
         </div>

<div class="uk-width-1-2">
            <input class="uk-width-1-1 emp-bairro" name="entrega-bairro" type="text" placeholder="Bairro">
         </div>

<input class="uk-width-1-1 emp-logradouro" name="entrega-endereco" type="text" placeholder="Endereço">
  <input class="uk-width-1-1 emp-localidade" name="entrega-cidade" type="text" placeholder="Cidade">
......
```

** É necessário informar os campos que serão preenchidos depois da verificação do cep, pode ser uma classe ou id unico dentro da matriz que será enviada como json. o botão precisa ser especificado na matriz no campo elcep **

## (novos recursos somente para v1.2.3)

Adicionado um novo trigger chamado: onDroideformsBeforeReturn, ele é útil para lidar com os resultados pós atribuição no $return de erros.

* Como usá-lo:* 
Crie um plugin que esteja no grupo droideforms, e construa desta forma:
```php

public function onDroideformsBeforeReturn(&$module,  &$return, &$returnTrigger, &$log)
{
   $newreturn = json_decode($return);
    $newreturn.error = 1;
    $newreturn.msn[] = "new error";
    $return = json_encode($newreturn);

}

```

*obs: o &$returnTrigger é um array vazio por padrão, porém pode ser manipulado pelo trigger onDroideformsBeforePublisheLayout que é antes de implementar um layout, e tratado pelo onDroideformsBeforeReturn

*Segue exemplo:* 
```php
public function onDroideformsBeforePublisheLayout(&$module, &$layout, &$post, &$log, &$returnTrigger)
 {

        include_once(JPATH_ROOT.'/plugins'.'/droideforms'.'/droideapi'.'/minhaapilogica.php');
        $mApi = new MinhaApi();

        if(!$mApi->conn())
        {
            $returnTrigger['error_api'] =  "minha api retornou erro de connection";
        }
 }

public function onDroideformsBeforeReturn(&$module,  &$return, &$returnTrigger, &$log)
{

  if(isset($returnTrigger['error_api']))
  {
      $newreturn = json_decode($return);
      $newreturn.error = 1;
      $newreturn.msn[] = $returnTrigger['error_api'];
       $return = json_encode($newreturn);
  }
   

}

```

Existem novos métodos de validação no javascript: sendDroideForms.validador_cpf(cpf); sendDroideForms.validar_cnpj(cnpj); sendDroideForms.validador_data_nornal(data); sendDroideForms.validador_data();

Eles são responsáveis para validar cpf, cnpj e data, a data tem dois métodos pois o validador_data verifica além dos campos válidos se a idade está entre 18 e 105 anos, muito usado para formulários que precisam detectar se o utilizador tem entre 18 e 105 anos.

## Instancia sendDroideForms

O javascript foi construído como modulo javascript para ser simplesmente modificado. 
Veja um exemplo atribuido no layout de formulário

```html
<script type="text/javascript">
var j = jQuery.noConflict();

 // aqui eu modifico a class dos erros
 sendDroideForms.alert_class = 'uk-alert uk-alert-';
 // a forma como exibe o load na pagina
 sendDroideForms.divLoad = function(){
 	return "<p class='uk-text-center'><i class='uk-icon-spinner uk-icon-spin'></i></p>";
 };
// uma validação personalizada para data de nascimento usando o metodo acima
j(document).on('blur','.dt_nasc',function(e){
	var valor = j(this).val();
	validador = sendDroideForms.validador_data(valor);
	if(!validador && j(this).val() != '')
	{
                // metodo de alert de erro personalizado
		sendDroideForms.alert(j(this), "A data de nascimento é invalida ou inferior a 18 anos");
	}

 });
// validacao de cpf
j(document).on('blur','.cpf',function(e){
	if(!sendDroideForms.validador_cpf(j(this).val()) && j(this).val() != '')
	{
                // metodo de alert de erro personalizado
		sendDroideForms.alert(j(this), " O CPF é inválido");
	}
});

</script>

``` 
 

