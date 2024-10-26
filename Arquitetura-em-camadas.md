## Introdução

Na construção de um software, vários métodos de arquitetura e design system foram criados por diferentes autores para que se consiga manter e escalar um software de forma limpa e fácil por parte da equipe de desenvolvimento. Este artigo foca em apresentar e contextualizar a arquitetura em camadas, um tipo de arquitetura feita para permitir que sistemas escaláveis e complexos sejam construídos de forma mais eficiente.

## Resumo e Contextualização

Arquitetura em camadas é um dos padrões arquiteturais mais usados, desde que os primeiros sistemas de software de maior porte foram construídos nas décadas de 60 e 70.

Ela organiza a estrutura de um sistema em diferentes camadas de acordo com os critérios técnicos do próprio sistema, cada uma com responsabilidades específicas. Essa abordagem facilita a separação de responsabilidades, a manutenção e a escalabilidade do software.

## Camadas

Devido ao baixo acoplamento da arquitetura e a sua implementação no projeto, a aplicação fica muito mais organizada na questão de separação de responsabilidades, reusabilidade e testabilidade do código e também na escalabilidade de novas features da aplicação, consistindo então em um ambiente promissor para a evolução do software.

As camadas são dispostas de forma hierárquica, em que uma camada só pode utilizar serviços da sua própria camada _"n"_ ou de uma camada inferior _"n - 1"_.

## Quando Usar

Uma das primeiras propostas de arquitetura em camadas foi elaborada por Edsger W. Dijkstra, em 1968, para um sistema operacional denominado [THE](https://dl.acm.org/doi/10.1145/363095.363143).

Dijkstra destaca em seu artigo que os benefícios de uma estrutura hierárquica são mais importantes ainda em projetos de maior porte. Já em projetos de pequeno porte, a necessidade de uma separação como a da arquitetura em camadas já não se faz tão essencial, pois dificulta ainda mais o processo inicial de criação do software.

## Conclusão

A arquitetura em camadas organiza a estrutura de sistemas de software em diferentes níveis hierárquicos, onde cada camada tem responsabilidades específicas e pode interagir apenas com a própria camada ou inferior.

Ela é amplamente utilizada para facilitar a separação de responsabilidades, tornando o software mais fácil de manter, testar e escalar. Suas principais camadas incluem Camada de Apresentação, Camada de Aplicação, Camada de Dados e Camada de Persistência, lembrando também que existe várias vantagens e desvantagens, e este método de arquitetura é mais utilizado em sistemas de grande porte, pois em projetos de pequeno porte não se faz tão essencial e dificulta o desenvolvimento do software.

## Referências

MENEGUEL, Eduardo. Arquitetura em camadas. 2024. Disponível em: https://storage.satc.edu.br/arquivos/docentes/5135/20242/files/Aula%207%20-%20Arquitetura%20em%20camadas_pptx%20(3).pdf. Acesso em: 21 out. 2024.

DNC, Escola. O que é arquitetura em camadas e como funciona? 2022. Disponível em: https://www.escoladnc.com.br/blog/arquitetura-em-camadas-fundamentos-e-aplicacoes-na-engenharia-de-software/#:~:text=A%20arquitetura%20em%20camadas%20%C3%A9%20uma%20abordagem%20crucial%20para%20o,e%20a%20modularidade%20do%20sistema. Acesso em: 18 out. 2024.

VALENTE, Marco. Engenharia de Software Moderna. 2022. Disponível em: https://engsoftmoderna.info/cap7.html#:~:text=Dentre%20outras%20aplica%C3%A7%C3%B5es%2C%20arquiteturas%20em,rede%3B%20por%20exemplo%2C%20IP. Acesso em: 18 out. 2024.

INFNET, Instituto. O que é e como fazer arquitetura de software em camadas? Disponível em: https://blog.infnet.com.br/arquitetura_software/o-que-e-e-como-fazer-arquitetura-de-software-em-camadas/#:~:text=Essa%20abordagem%20facilita%20a%20manuten%C3%A7%C3%A3o,o%20sistema%20como%20um%20todo. Acesso em: 14 out. 2024.

## Autores

_Névio C. Magagnin e Willian E. Cardoso_