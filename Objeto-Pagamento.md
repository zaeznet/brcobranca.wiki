## Brcobranca::Remessa::Pagamento

Este objeto é responsável por lidar com as informações de cada título (boleto) do arquivo remessa.
Para cada remessa, pode ter vários pagamentos, cada um representando um título a ser cadastrado no banco.

## Informações requeridas 

* nosso numero (número que identifica o título no banco);
* data do vencimento do boleto;
* valor do boleto;
* documento (CPF/CNPJ) do sacado (cliente);
* nome do sacado;
* endereço do sacado;
* CEP do sacado;
* cidade do sacado;
* UF do sacado (cliente).

## Informações adicionais

* data de emissão do título (padrão é o dia corrente);
* bairro do sacado;
* nome do avalista;
* documento (CPF/CNPJ) do avalista;
* código da primeira instrução (verificar quais estão disponíveis para o banco utilizado);
* código da segunda instrução;
* valor da mora ao dia;
* data limite para a concessão do desconto;
* valor a ser concedido de desconto;
* código do desconto (para CNAB240);
* valor do IOF;
* valor do abatimento.