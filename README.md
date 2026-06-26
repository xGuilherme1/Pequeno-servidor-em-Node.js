# Pequeno-servidor-em-Node.js

As duas respostas retornaram: {"message":"API REST com Node.js funcionando!"}
Ou seja, em ambas as requisições o resultado foi o mesmo e independente do estado anterior da conexão.

O comportamento está alinhado com o que foi estudado porque:

1. Por que isso é compatível com statelessness
Uma API stateless não precisa “lembrar” de uma requisição anterior para responder à próxima. Cada chamada ao /hello é tratada de forma isolada, recebendo a mesma resposta sem depender de contexto anterior.

2. Benefício do uso de cache
Como a resposta é sempre a mesma, o cache pode guardar esse resultado e entregar mais rápido em requisições futuras, reduzindo carga no servidor e melhorando a performance.

3. Diferença entre o event loop do Node.js e múltiplas threads
O Node.js usa um único thread principal para controlar o event loop, lidando com várias requisições de forma assíncrona. Isso é diferente de uma abordagem tradicional com várias threads, onde cada requisição pode precisar de um fluxo separado de execução.