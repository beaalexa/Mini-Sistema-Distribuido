Mini Sistema Distribuído com Descoberta de Serviço e Comunicação Segura
=======================================================================

Este projeto demonstra um sistema distribuído básico que integra três componentes principais: um cliente, um servidor e o Consul como ferramenta de descoberta de serviços. A comunicação é realizada através de HTTPS, com autenticação básica e certificados SSL self-signed, tudo realizado através de Docker Compose.

Arquitetura Geral
-----------------

[ Cliente ] ⇄ [ Consul ] ⇄ [ Servidor ]
       ⇅            ⇅
     HTTPS         HTTPS

- O cliente descobre dinamicamente o endereço do servidor através do Consul.
- O servidor regista-se automaticamente no Consul quando arranca.
- O Consul atua como serviço de descoberta (service registry).
- Toda a comunicação é cifrada via SSL/TLS (HTTPS).
- O servidor exige autenticação através de username e password básicos (HTTP Basic Auth).

Funcionalidades Implementadas
-----------------------------

- Cliente em Python com `requests`, que:
  - Contacta o Consul e obtém o endereço do servidor.
  - Envia uma requisição HTTPS autenticada.
- Servidor em Python com `Flask`, que:
  - Regista-se automaticamente no Consul via API.
  - Responde apenas a pedidos autenticados com HTTPS.
- Certificados self-signed para encriptação SSL.
- Registo de interações em ficheiros `.log` tanto no cliente como no servidor.
- Orquestração com Docker Compose.
- Utilização de `Dockerfile` individual em cada serviço (cliente e servidor), garantindo isolamento e reprodutibilidade.

Pré-requisitos
--------------

Antes de executar o projeto, certifica-te de que tens o seguinte instalado:

1. Docker  
   - Instalação: https://www.docker.com/products/docker-desktop

2. Docker Compose  
   - Já vem incluído com o Docker Desktop.

3. Git Bash (apenas para Windows)  
   - Necessário para gerar os certificados SSL com OpenSSL.  
   - Instalação: https://gitforwindows.org/

4. Consul (HashiCorp)  
   - Utilizado como serviço de descoberta.
   - Instalação:
     - Acede a: https://developer.hashicorp.com/consul/downloads
     - Faz download da versão para o teu sistema operativo (ex: Windows).
     - Extrai o `.zip` e copia a pasta para um local como `C:\consul`.
     - Adiciona esse caminho às variáveis de ambiente do sistema (`Path`).
     - Verifica a instalação no terminal:
       consul --version

     Nota: Não é necessário manter a pasta `consul/` no projeto, pois a instalação é feita a nível do sistema.

     Caso pretendas executar o Consul localmente sem Docker, podes usar o seguinte comando no terminal:

         consul agent -dev -client=0.0.0.0

Geração de Certificados SSL
---------------------------

Para ativar a comunicação HTTPS, é necessário gerar um certificado autoassinado:

    openssl req -x509 -newkey rsa:4096 -nodes -keyout key.pem -out cert.pem -days 365

Coloca os ficheiros `cert.pem` e `key.pem` na pasta `server/`.

Como executar o sistema (passo a passo)
---------------------------------------

1. Clona o repositório ou copia os ficheiros para uma pasta local.
2. Gera os certificados SSL, como descrito acima.
3. Abre um terminal na raiz do projeto (onde está o `docker-compose.yml`).
4. Corre o sistema com Docker Compose:

       docker-compose up --build

5. O sistema arrancará com 3 containers:
   - `consul` (porta 8500)
   - `servidor_flask` (porta 5000 interna, via HTTPS)
   - `cliente_http` (faz a chamada automática ao servidor)

6. Acede à interface do Consul em:

       http://localhost:8500

   Verifica se o serviço `servidor-flask` está registado corretamente.

Exemplo de execução (output esperado)
-------------------------------------

    Ligando para https://server:5000/...
    Resposta: {'mensagem': 'Conexão segura e autenticada com sucesso!'}

No servidor:

    Acesso autorizado de admin em 172.19.0.4

Estrutura de Diretórios
------------------------

    mini_sistema_distribuido/
    ├── client/
    │   ├── client.py
    │   ├── requirements.txt
    │   ├── Dockerfile
    │   └── client.log
    ├── server/
    │   ├── app.py
    │   ├── requirements.txt
    │   ├── cert.pem
    │   ├── key.pem
    │   ├── Dockerfile
    │   └── server.log
    ├── docker-compose.yml
    └── README.md

Ficheiros de Log
----------------

- `client/client.log`: regista chamadas ao servidor e respostas.
- `server/server.log`: regista acessos autorizados e tentativas falhadas.

Observações Finais
------------------

- O uso de certificados autoassinados foi apenas utilizado neste projeto, como meio de consolidação da matéria. Em produção, deve-se usar certificados válidos.
- A autenticação básica também é demonstrativa. É recomendada uma solução mais segura (ex: tokens JWT).
- Este projeto serviu como base para compreender a descoberta de serviços, segurança em APIs, e uso de containers.
