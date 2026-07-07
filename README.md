Ambiente Conteinerizado Mínimo 

Diferença entre Imagem e Contêiner
* Imagem: É um modelo estático, imutável e de apenas leitura que funciona como uma "receita". Ela contém todo o código, bibliotecas, variáveis de ambiente e dependências necessárias para a aplicação rodar.
* Contêiner: É a instância viva, isolada e em execução de uma imagem. Enquanto a imagem é o molde, o contêiner é o objeto real rodando na memória do computador. Podemos criar múltiplos contêineres a partir de uma única imagem.

Significado dos Parâmetros Utilizados
No comando "docker run -d --name leds-web -p 8080:80 nginx:alpine", as opções significam:
* "-d": Executa o contêiner em segundo plano, liberando o terminal do usuário para continuar digitando outros comandos.
* "--name leds-web": Atribui um nome customizado("leds-web") ao contêiner, facilitando sua identificação e gerenciamento em vez de usar hashes aleatórios.
* "-p 8080:80": Redireciona o tráfego da porta 8080 do host para a porta 80 interna do contêiner(porta padrão do servidor Nginx).

Evidências na pasta imagens.