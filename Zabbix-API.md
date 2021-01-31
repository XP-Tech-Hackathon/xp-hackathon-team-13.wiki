
# Chamadas via Postman
Para realizar testes com a API do Zabbix em homologação basta importar o arquivo test/Zabbix.postman_collection.json no Postman

Nessa collection existem 2 endpoints configurados com os nomes: _maintenence _e _login_. No primeiro é possível realizar um get para consulta de janelas de manutenção que já se encontram cadastradas no Zabbix enquanto o segundo é utilizado para realizar o login.

Para poder realizar as consultas ou utilizar qualquer api do Zabbix é necessário antes fazer o login com seu usuário Uxxxxxx (a letra U deve ser maiúscula). Quando a chamada for feita, retornará um id que será usado nas requisições subsequentes.

Para mais informações sobre como utilizar a API do Zabbix [acesse aqui](https://www.zabbix.com/documentation/current/pt/manual/api)

# Chamadas via SDK
A maneira que este projeto faz a comunicação com o Zabbix é via o SDK [py-zabbix](https://github.com/adubkov/py-zabbix)

Sua utilização é muito simples e parecida até mesmo com as chamadas REST feitas no Postman