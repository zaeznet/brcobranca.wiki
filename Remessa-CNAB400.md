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

Para o envio do arquivo remessa ao Bradesco, o nome do arquivo deve seguir o seguinte padrão `CBDDMM??.REM`, onde:

* CB - cobrança bradesco (valor fixo);
* DD - dia da geração do arquivo;
* MM - mês da geração do arquivo;
* ?? - variáveis alfanuméricas (exe. 01, H7, etc);
* .REM - extensão do arquivo.

Nota 1: Para arquivos testes, a extensão deve ser .TST.
Nota 2: No mesmo dia, não poderão ser transmitidos arquivos remessa diferentes com nomes iguais. A variável no nome do arquivo serve para diferenciar um do outro.

Obs: A opção de débito em conta e o campo de multa não foram implementados.

## Particularidades Itaú

Para o Itaú, o seguinte campo é necessário:

* documento (CPF/CNPJ) do cedente.
