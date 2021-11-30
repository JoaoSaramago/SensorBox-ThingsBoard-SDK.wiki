# Manual de utilização da plataforma ThingsBoard e da biblioteca SensorBox-ThingsBoard-SDK

Este manual é principalmente direcionado a alunos do Instituto Superior Técnico (IST) que pretendam usar a plataforma de IoT ThingsBoard "Community Edition" em conjunto com a biblioteca aqui criada. Neste é possível encontrar casos de uso do sistema e a sua explicação.

As versões das principais dependências deste manual são:
- [Plataforma de IoT ThingsBoard](https://github.com/thingsboard/thingsboard) - 3.3.1
- [Biblioteca Python para a REST API do ThingsBoard](https://github.com/thingsboard/thingsboard-python-rest-client) - 1.3.2
- [Biblioteca para Arduino ThingsBoard Arduino SDK](https://github.com/thingsboard/thingsboard-arduino-sdk) - 0.6.0


## Instalação da plataforma ThingsBoard

O ThingsBoard pode ser instalado em diversos sistemas operativos ou através de Docker. Os tutoriais de instalação podem ser encontrados [aqui](https://thingsboard.io/docs/user-guide/install/installation-options/).

Para desenvolvimento ou servidores com muito poucos recursos pode-se usar a base de dados __PostgresSQL__ e a fila de mensagens __Em Memória__. No entanto, para ambientes de produção esta fila de mensagens não é adequada, para estes é recomendado utilizar a fila de mensagens __Kafka__. Para servidores com menos de 5 mil mensagens por segundo o __PostgresSQL__ é recomendado, no entanto para servidores com maior tráfego e grande número de dispositivos registados, superior a 1 milhão, é recomendado o uso da combinação das bases de dados __PostgresSQL+Cassandra__. A quantidade mínima de RAM recomendada para o servidor é 2GB.

O IST tem disponível uma versão do ThingsBoard "Community Edition" com base de dados PostgresSQL e fila de mensagens Em Memória, instalado num servidor da Rede das Novas Licenciaturas (RNL) com 2 vCPUs e 2GB de RAM. O endereço onde este se encontra disponível é:
- <https://thingsboard.rnl.tecnico.ulisboa.pt>

Para aceder a este servidor são utilizadas as credenciais de acesso que vêm de origem:
- Administrador do sistema
	- Email: sysadmin@thingsboard.org
	- Password: sysadmin
- Administrador do locatário "Tenant"
	- Email: tenant@thingsboard.org
	- Password: tenant

__NOTA: Por questões de segurança, estas credenciais devem ser alteradas uma vez que se defina os responsáveis pelo servidor e plataforma.__
