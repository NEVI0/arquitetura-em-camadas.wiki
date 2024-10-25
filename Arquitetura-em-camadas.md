**1 INTRODUÇÃO**

Na construção de um software, vários métodos de arquitetura e design system foram criados por diferentes autores para que se consiga manter e escalar um software de forma limpa e fácil por parte da equipe de desenvolvimento. Este artigo foca em apresentar e contextualizar a arquitetura em camadas, um tipo de arquitetura feita para permitir que sistemas escaláveis e complexos sejam construídos de forma mais eficiente.

**2 RESUMO E CONTEXTUALIZAÇÃO**

Arquitetura em camadas é um dos padrões arquiteturais mais usados, desde que os primeiros sistemas de software de maior porte foram construídos nas décadas de 60 e 70.

Ela organiza a estrutura de um sistema em diferentes camadas de acordo com os critérios técnicos do próprio sistema, cada uma com responsabilidades específicas. Essa abordagem facilita a separação de responsabilidades, a manutenção e a escalabilidade do software.

**3 CAMADAS**

Devido ao baixo acoplamento da arquitetura e a sua implementação no projeto, a aplicação fica muito mais organizada na questão de separação de responsabilidades, reusabilidade e testabilidade do código e também na escalabilidade de novas features da aplicação, consistindo então em um ambiente promissor para a evolução do software.

As camadas são dispostas de forma hierárquica, em que uma camada só pode utilizar serviços da sua própria camada (n) ou de uma camada inferior (n - 1).

**4 QUANDO USAR**

Uma das primeiras propostas de arquitetura em camadas foi elaborada por Edsger W. Dijkstra, em 1968, para um sistema operacional denominado [THE](https://dl.acm.org/doi/10.1145/363095.363143).

As camadas propostas por Dijkstra foram as seguintes: multiprogramação (0), alocação de memória (1), comunicação entre processos (2), gerenciamento de entrada/saída (3) e programas dos usuários (4).

Dijkstra destaca em seu artigo que os benefícios de uma estrutura hierárquica são mais importantes ainda em projetos de maior porte. Já em projetos de pequeno porte, a necessidade de uma separação como a da arquitetura em camadas já não se faz tão essencial, pois dificulta ainda mais o processo inicial de criação do software.

**5 CONCLUÇÃO**

A arquitetura em camadas organiza a estrutura de sistemas de software em diferentes níveis hierárquicos, onde cada camada tem responsabilidades específicas e pode interagir apenas com a própria camada ou inferior. Ela é amplamente utilizada para facilitar a separação de responsabilidades, tornando o software mais fácil de manter, testar e escalar. Suas principais camadas incluem Camada de Apresentação, Camada de Aplicação, Camada de Dados e Camada de Persistência, lembrando também que existe várias vantagens e desvantagens, e este método de arquitetura é mais utilizado em sistemas de grande porte, pois em projetos de pequeno porte não se faz tão essencial e dificulta o desenvolvimento do software.

**6 REFEÊNCIAS**

refdafsd