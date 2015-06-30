## Remessa CNAB400

Para o modelo CNAB400, estão disponíveis os seguintes bancos:

* Itaú
* Bradesco

## Composição do arquivo

O arquivo CNAB400 é composto por:

* Header do arquivo;
* Registro detalhe;
* Registros opcionais;
* Trailer do arquivo.

Obs: Neste fork estão implementados apenas os registros obrigatórios (header, detalhe e trailer).

## Informações requeridas

* pagamentos da remessa (cada pagamento representa um registro detalhe/lote no arquivo);
* empresa mãe (razão social do cedente);
* agencia (sem digito verificador);
* numero da conta corrente;
* digito verificador da conta corrente;
* carteira do cedente.

## Particulares Bradesco

Para o Bradesco, os seguintes campos são necessários:

* código da empresa (informado pelo Bradesco no cadastramento);
* sequencial remessa (número sequencial que não pode ser repetido nem zerado).

Obs: A opção de débito em conta e o campo de multa não foram implementados.

## Particularidades Itaú

Para o Itaú, o seguinte campo é necessário:

* documento (CPF/CNPJ) do cedente.
