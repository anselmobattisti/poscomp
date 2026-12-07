# Questões de Engenharia de Software / UML — POSCOMP

> [← Voltar ao índice](README.md)

Este arquivo reúne as questões das provas do POSCOMP que têm relação com
**engenharia de software, UML, modelagem e análise de sistemas**, extraídas
dos cadernos desta pasta.

As provas completas, de todos os anos, podem ser obtidas no link https://github.com/amimaro/Provas-POSCOMP.

O corpo do documento traz apenas os **enunciados e as alternativas**, para que o
aluno possa resolvê-los antes de ver a solução. As **respostas comentadas** ficam
reunidas na seção [Gabarito comentado](#gabarito-comentado), ao final.

As respostas foram **conferidas contra o gabarito oficial** de cada ano. Casos
duvidosos, questões anuladas, questões dependentes de figuras e demais ressalvas
estão registrados na seção [Conflitos e observações de verificação](#conflitos-e-observações-de-verificação) ao final.

**Escopo considerado:** engenharia de software (processos e ciclo de vida,
metodologias ágeis, requisitos, testes, qualidade, métricas, manutenção,
gerência de projetos e de configuração, reuso, V&V), UML e modelagem (todos os
diagramas, análise/projeto OO, padrões de projeto, análise estruturada/DFD,
modelagem conceitual). Ficaram de fora: programação/algoritmos, banco de dados,
redes, SO, arquitetura de computadores, teoria da computação, compiladores, IA,
computação gráfica e matemática.

---

## 2002

> Caderno *Prova de Tecnologia da Computação* (`2002/caderno_tecnologia_2002.pdf`). Gabarito: `2002/gabarito_2002.pdf`.

### Questão 47 — UML

Sobre a UML, quais das seguintes afirmações são verdadeiras?

- **I)** A UML é o método de desenvolvimento de software mais utilizado na atualidade.
- **II)** A UML é uma evolução das linguagens para especificação dos conceitos dos métodos de Booch, OMT e OOSE e também de outros métodos de especificação de requisitos de software orientados a objetos ou não.
- **III)** A UML é composta dos seguintes diagramas: Diagrama de Caso de Uso, Diagrama de Classes, Diagrama de Colaboração, Diagrama de Estados, entre outros.
- **IV)** Em UML pode-se representar tão somente relacionamentos de Agregação, Associação e Composição.

- a) Todas as alternativas.
- b) Apenas as alternativas I, II e III.
- c) Apenas as alternativas III e IV.
- d) Apenas as alternativas II e III.
- e) Nenhuma delas.

➡️ **[Ver resposta](#2002--q47-uml)**

---

### Questão 48 — Diagrama de Fluxo de Dados (DFD) / Análise Estruturada

Marque a alternativa onde todos os conceitos estão corretos.

- a) Em um diagrama de fluxo de dados, uma entidade externa representa um produtor ou um consumidor de informação e está fora dos limites do sistema modelado; cada processo pode ser refinado, para explicitar um maior detalhamento; um DFD contém dois níveis de detalhamento; um processo é um transformador de informação e também está fora do sistema; o nível 0 de um DFD representa o sistema como um todo e indica os principais usuários e as funções do sistema.
- b) Em um diagrama de fluxo de dados uma entidade externa representa uma fonte ou destino das informações processadas pelo sistema e está fora dos limites do sistema modelado; cada processo pode ser refinado, para explicitar um maior detalhamento; um DFD pode conter vários níveis de detalhamento; um processo é um transformador de informação; o nível 0 de um DFD representa o sistema como um todo e indica as principais fontes e destinos das informações, usualmente referenciado por Diagrama de Contexto.
- c) Em um diagrama de fluxo de dados uma entidade externa representa um produtor ou um consumidor de informação e está fora dos limites do sistema modelado; cada processo deve ser refinado, para explicitar um maior detalhamento; um DFD pode conter vários níveis de detalhamento; um processo é um transformador de informação e também está fora do sistema; o nível 0 de um DFD representa o sistema como um todo e indica os principais usuários e as funções do sistema.
- d) Em um diagrama de fluxo de dados uma entidade externa representa uma fonte ou destino das informações processadas pelo sistema e está fora dos limites do sistema modelado; cada processo pode ser refinado, para explicitar um maior detalhamento; um DFD pode conter vários níveis de detalhamento; um processo é um transformador de informação e também está fora do sistema; o nível 0 de um DFD representa o sistema como um todo e indica as principais fontes e destinos das informações.
- e) Nenhuma das alternativas anteriores.

➡️ **[Ver resposta](#2002--q48-diagrama-de-fluxo-de-dados-dfd--análise-estruturada)**

---

### Questão 50 — Métricas de Software

Quais das seguintes afirmações são verdadeiras? As Métricas de software servem para:

- **I)** indicar a qualidade do produto e avaliar a produtividade.
- **II)** auxiliar na melhoria do processo.
- **III)** formar uma base para as estimativas e justificar a aquisição de ferramentas.
- **IV)** determinar se a utilização de um método traz benefícios ou não.

- a) Todas as alternativas.
- b) Apenas as alternativas I, II e IV.
- c) Apenas as alternativas I, IV.
- d) Apenas as alternativas II e III.
- e) Nenhuma delas.

➡️ **[Ver resposta](#2002--q50-métricas-de-software)**

---

## 2003

> Caderno *Tecnologia da Computação* (`2003/caderno_tecnologia_2003.pdf`).

### Questão 52 — Modelo de desenvolvimento em Espiral (Boehm)

As seguintes afirmações dizem respeito ao modelo de desenvolvimento em Espiral - proposto por Barry Boehm na década de 70:

- **I** - suas atividades do desenvolvimento são conduzidas por riscos;
- **II** - cada ciclo da espiral inclui 4 passos: passo 1 - identificação dos objetivos; passo 2 - avaliação das alternativas tendo em vista os objetivos e os riscos (incertezas, restrições) do desenvolvimento; passo 3 - desenvolvimento de estratégias (simulação, prototipagem) p/ resolver riscos; e passo 4 - planejamento do próximo passo e continuidade do processo determinada pelos riscos restantes;
- **III** - é um modelo evolutivo em que cada passo pode ser representado por um quadrante num diagrama cartesiano: assim na dimensão radial da espiral tem-se o custo acumulado dos vários passos do desenvolvimento enquanto na dimensão angular tem-se o progresso do projeto.

- a) apenas a I e a II estão corretas;
- b) apenas a II e a III estão corretas;
- c) apenas a I e a III estão corretas;
- d) as afirmações I, II e III estão corretas;
- e) apenas a III está correta.

➡️ **[Ver resposta](#2003--q52-modelo-de-desenvolvimento-em-espiral-boehm)**

---

### Questão 53 — Engenharia reversa, manutenibilidade e CMM

Analise as seguintes definições.

- **I** - O processo de inferir ou reconstruir um modelo de mais alto nível (projeto ou especificação) a partir de um documento de mais baixo nível (tipicamente um código fonte);
- **II** - Capacidade de modificação de um software após sua entrega ao cliente visando corrigir falhas, expandir a funcionalidade, modificar a performance ou outros atributos em resposta a novos requisitos do usuário ou mesmo ser adaptado a alguma mudança do ambiente de execução;
- **III** - Modelo estabelecido pelo Software Engineering Institute (SEI) que propõe níveis de competência organizacional relacionados à qualidade do processo de desenvolvimento de software;

Estas definições correspondem respectivamente aos seguintes termos:

- a) reengenharia, manutenibilidade, Capability Maturity Model (CMM)
- b) engenharia reversa, reparabilidade, Team Software Process (TSP)
- c) reengenharia, evolutibilidade, Personal Software Process (PSP)
- d) refactoring, reparabilidade, Team Software Process (TSP)
- e) engenharia reversa, manutenibilidade, Capability Maturity Model (CMM)

➡️ **[Ver resposta](#2003--q53-engenharia-reversa-manutenibilidade-e-cmm)**

---

### Questão 54 — Acoplamento

A medida da interconexão entre os módulos de uma estrutura de software, que também é usada em projetos orientados a objetos, é denominada:

- a) coesão
- b) unidade funcional
- c) ocultamento da informação
- d) abstração procedimental
- e) acoplamento

➡️ **[Ver resposta](#2003--q54-acoplamento)**

---

### Questão 55 — Teste de software (afirmação incorreta)

Em relação ao teste de software, qual das afirmações a seguir é INCORRETA:

- a) Os dados compilados quando a atividade de teste é levada a efeito proporcionam uma boa indicação da confiabilidade do software e alguma indicação da qualidade do software como um todo.
- b) Um bom caso de teste é aquele que tem uma elevada probabilidade de revelar um erro ainda não descoberto.
- c) Um teste bem sucedido é aquele que revela um erro ainda não descoberto.
- d) A atividade de teste é o processo de executar um programa com a intenção de demonstrar a ausência de erros.
- e) O processo de depuração é a parte mais imprevisível do processo de teste pois um erro pode demorar uma hora, um dia ou um mês para ser diagnosticado e corrigido.

➡️ **[Ver resposta](#2003--q55-teste-de-software-afirmação-incorreta)**

---

### Questão 56 — Ciclo de vida em cascata (waterfall)

O ciclo de vida tradicional (também denominado waterfall) ainda é hoje em dia um dos mais difundidos e tem por característica principal:

- a) o uso de formalização rigorosa em todas as etapas de desenvolvimento;
- b) a abordagem sistemática para realização das atividades do desenvolvimento de software de modo que elas seguem um fluxo sequencial;
- c) a codificação de uma versão executável do sistema desde as fases iniciais do desenvolvimento, de modo que o sistema final é incrementalmente construído, daí a alusão à idéia de "cascata" (waterfall);
- d) a priorização da análise dos riscos do desenvolvimento;
- e) a avaliação constante dos resultados intermediários feita pelo cliente;

➡️ **[Ver resposta](#2003--q56-ciclo-de-vida-em-cascata-waterfall)**

---

## 2004

> Caderno `2004/caderno_2004.pdf`.

### Questão 46 — Processos de software (waterfall e incremental)

Analise as seguintes afirmações sobre processos de software:

- **I** - Um modelo de processo de software é uma representação abstrata de um processo; Exemplos de modelo de processos de software genéricos são o modelo waterfall (cascata) e o spiral (espiral);
- **II** - O modelo de processo waterfall ainda é hoje em dia um dos mais difundidos e tem por característica principal a codificação de uma versão executável do sistema desde as fases iniciais do desenvolvimento, de modo que o sistema final é incrementalmente construído, daí a alusão à idéia de "cascata" (waterfall);
- **III** - Em um processo de software incremental, o desenvolvimento do sistema é iterativo e partes de suas funcionalidades (denominadas "incrementos") são entregues na medida em que são desenvolvidas;

- a) apenas a I e a II estão corretas;
- b) apenas a II e a III estão corretas;
- c) apenas a I e a III estão corretas;
- d) as afirmações I, II e III estão corretas;
- e) apenas a III está correta.

➡️ **[Ver resposta](#2004--q46-processos-de-software-waterfall-e-incremental)**

---

### Questão 47 — Diagramas que NÃO pertencem à UML

Qual das alternativas abaixo não é um dos diagramas existentes na linguagem de modelagem UML (Unified Modeling Language):

- a) Diagramas de Casos de Uso (use case diagrams)
- b) Diagramas de Classes (class diagrams);
- c) Diagramas de Seqüência (sequence diagrams)
- d) Diagramas Entidade-Relacionamento (entity-relationship diagrams);
- e) Diagramas de Estado (statechart diagram)

➡️ **[Ver resposta](#2004--q47-diagramas-que-não-pertencem-à-uml)**

---

### Questão 48 — Diagramas UML (casos de uso, estado, atividade, sequência)

Analise as seguintes afirmações referentes a UML:

- **I** - Diagramas de Casos de Uso permitem uma descrição do escopo e do comportamento pretendido do sistema através da representação das interações entre atores e o próprio sistema;
- **II** - Diagramas de Estado são similares a Diagramas de Atividade, mas os primeiros representam comportamento que causa mudanças de estado de um simples elemento (tipicamente um objeto), geralmente usados durante o projeto, enquanto os segundos representam comportamento entre diferentes elementos e geralmente modelam os fluxos das atividades de negócios durante a análise;
- **III** - Diagramas de Seqüência representam as interações entre objetos para a realização de algum comportamento do sistema, dando ênfase à ordenação temporal das trocas de mensagens entre os objetos;

- a) apenas a I e a II estão corretas;
- b) apenas a II e a III estão corretas;
- c) apenas a I e a III estão corretas;
- d) as afirmações I, II e III estão corretas;
- e) apenas a III está correta.

➡️ **[Ver resposta](#2004--q48-diagramas-uml-casos-de-uso-estado-atividade-sequência)**

---

### Questão 49 — Pontos por Função, CMM e Engenharia Reversa

Analise as seguintes definições.

- **I** - A técnica de Pontos por Função é uma técnica de estimativa que, embora não seja relacionada diretamente a linhas de código, é utilizada também para a obtenção de métricas de produtividade e qualidade do desenvolvimento de software;
- **II** - CMM (Capability Maturity Model) é um modelo estabelecido pelo Software Engineering Institute (SEI) que propõe níveis de competência organizacional relacionados à qualidade do processo de desenvolvimento de software;
- **III** - Engenharia Reversa é o processo de inferir ou reconstruir um modelo de mais alto nível (projeto ou especificação) a partir de um documento de mais baixo nível (tipicamente um código fonte);

- a) apenas a I está correta;
- b) apenas a II está correta.
- c) apenas a II e a III estão corretas;
- d) apenas a I e a III estão corretas;
- e) as afirmações I, II e III estão corretas;

➡️ **[Ver resposta](#2004--q49-pontos-por-função-cmm-e-engenharia-reversa)**

---

### Questão 50 — Padrões de Projeto (GoF)

- **I** - Padrões de Projeto são descrições de grupos de classes (e objetos) que colaboram para resolver um problema geral e recorrente num contexto determinado;
- **II** - Os padrões GoF são em número de 45 (quarenta e cinco) e dividem-se tipicamente em padrões estruturais, comportamentais, de criação, de delegação e de combinação.
- **III** - Padrões de criação permitem maior flexibilidade na criação de objetos ou de coleções de objetos. O padrão Singleton, por exemplo, assegura que uma classe tem exatamente uma única instância;

- a) apenas a I e a II estão corretas;
- b) apenas a II e a III estão corretas;
- c) apenas a I e a III estão corretas;
- d) todas as afirmações estão corretas;
- e) nenhuma das afirmações está correta;

➡️ **[Ver resposta](#2004--q50-padrões-de-projeto-gof)**

---

### Questão 51 — Desenvolvimento Ágil e XP

- **I** - Suas idéias principais estão divulgadas em um Manifesto para o Desenvolvimento Ágil de Software escrito pela Aliança Ágil (Agile Alliance), que reúne autores como Martin Fowler, Alistair Cockburn, Scott Ambler, Ward Cunningham e Kent Beck;
- **II** - Desenvolvimento Ágil concentra-se em melhorias na comunicação, na entrega incremental de várias versões funcionais do software continuamente até o fim do projeto e na maleabilidade do desenvolvimento, facilitando as respostas às mudanças;
- **III** - A técnica mais conhecida é a Programação eXtrema (XP) que entre suas práticas possui programação em pares, entregas pequenas e frequentes, a propriedade coletiva do código, abolindo as práticas de teste e os padrões de codificação;

- a) apenas a I e a II estão corretas;
- b) apenas a II e a III estão corretas;
- c) apenas a I e a III estão corretas;
- d) todas as afirmações estão corretas;
- e) nenhuma das afirmações está correta;

➡️ **[Ver resposta](#2004--q51-desenvolvimento-ágil-e-xp)**

---

## 2005

> Caderno `2005/caderno_2005.pdf`.

### Questão 47 — Engenharia de requisitos e casos de uso (FURPS+, UML)

- **I** - No Processo Unificado, requisitos são categorizados de acordo com o modelo FURPS+, onde o U do acrônimo representa requisitos de usabilidade.
- **II** - Casos de uso são documentos em forma de texto, não diagramas, e modelagem de casos de uso é basicamente um ato de escrever estórias de uso de um sistema.
- **III** - UML provê notação para se construir o diagrama de casos de uso, que ilustra os nomes dos casos de uso, atores e seus relacionamentos.

- a) Somente as afirmações (I) e (II) estão corretas.
- b) Somente as afirmações (II) e (III) estão corretas.
- c) Somente as afirmações (I) e (III) estão corretas.
- d) As afirmações (I), (II) e (III) estão corretas.
- e) Somente a afirmação (III) está correta.

➡️ **[Ver resposta](#2005--q47-engenharia-de-requisitos-e-casos-de-uso-furps-uml)**

---

### Questão 48 — Artefatos da disciplina de Requisitos (Processo Unificado)

Qual das alternativas a seguir não representa um artefato da disciplina de Requisitos do Processo Unificado:

- a) Modelo de Casos de Uso.
- b) Diagrama de Seqüência de Sistema.
- c) Modelo do Domínio.
- d) Documento de Visão.
- e) Glossário.

➡️ **[Ver resposta](#2005--q48-artefatos-da-disciplina-de-requisitos-processo-unificado)**

---

### Questão 49 — Validação de software

Considere as seguintes afirmações sobre o objetivo da atividade de validação de software:

- **I** - Verificar se o produto está sendo corretamente construído.
- **II** - Verificar se o produto está sendo corretamente avaliado.
- **III** - Verificar se o produto correto está sendo construído.

- a) Somente a afirmação (II).
- b) Somente a afirmação (III).
- c) Somente as afirmações (I) e (II).
- d) Somente as afirmações (II) e (III).
- e) Afirmações (I), (II) e (III).

➡️ **[Ver resposta](#2005--q49-validação-de-software)**

---

### Questão 50 — Diagrama de classes e modelos UML

- **I** - O diagrama de classes pode representar as classes sob diferentes perspectivas, tais como a conceitual, a de especificação e a de implementação.
- **II** - O diagrama de classes, diferentemente do diagrama de estados, é estático.
- **III** - O diagrama de classes, diferentemente do diagrama de atividades, não contém mensagens.

- a) Somente a afirmação (I).
- b) Somente a afirmação (II).
- c) Somente as afirmações (I) e (III).
- d) Somente as afirmações (II) e (III).
- e) Afirmações (I), (II) e (III).

➡️ **[Ver resposta](#2005--q50-diagrama-de-classes-e-modelos-uml)**

---

### Questão 51 — Início da atividade de teste

A Atividade de Teste deve iniciar-se na fase:

- a) de projeto.
- b) de codificação.
- c) inicial de desenvolvimento.
- d) de análise de resultados.
- e) de validação.

➡️ **[Ver resposta](#2005--q51-início-da-atividade-de-teste)**

---

## 2006

> Caderno `2006/caderno_2006.pdf`.

### Questão 39 — Associações em POO (multiplicidade, ordenação, papéis)

- **I** - A multiplicidade de uma associação é uma restrição imposta a essa associação que define o número de instâncias das classes envolvidas nesse relacionamento.
- **II** - A ordenação não é considerada uma restrição a associações, já que ordena as instâncias envolvidas no relacionamento.
- **III** - O uso de papéis só é permitido em associações reflexivas binárias, pois em outros tipos de associações os papéis causam problemas na modelagem das classes.

- a) As três afirmações são falsas.
- b) As três afirmações são verdadeiras.
- c) Apenas a afirmação I é verdadeira.
- d) As afirmações I e II são verdadeiras.
- e) Apenas a afirmação III é verdadeira.

➡️ **[Ver resposta](#2006--q39-associações-em-poo-multiplicidade-ordenação-papéis)**

---

### Questão 40 — Associação um-para-muitos (UML)

Diga qual é o caso que se trata de uma associação um-para-muitos, seguindo a notação "associação (classe1, classe2)".

- a) Votar (Presidente, Eleitor)
- b) Casar (Marido, Esposa)
- c) Torcer (Time, Torcedor)
- d) Escrever (Livro, Autor)
- e) Assinar (Revista, Assinante)

➡️ **[Ver resposta](#2006--q40-associação-um-para-muitos-uml)**

---

### Questão 52 — Diagrama de atividades (UML)

A notação da UML que descreve a seqüência de atividades com suporte para comportamento condicional usando branches e merges e comportamento paralelo usando forks é:

- a) Casos de uso.
- b) Diagrama de seqüência.
- c) Diagrama de classes.
- d) Diagrama de atividades.
- e) Diagrama de estados.

➡️ **[Ver resposta](#2006--q52-diagrama-de-atividades-uml)**

---

### Questão 53 — Testes de software (afirmação falsa)

Assinale a afirmação falsa.

- a) O objetivo dos testes é detectar erros.
- b) Os testes aplicados a um software também devem ter controle de versões.
- c) As atividades de teste começam após o término da fase de codificação.
- d) Testes devem verificar não somente se o software faz o que é desejado, mas também se ele não faz algo indesejado.
- e) As atividades de teste compreendem, entre outras, o projeto, a especificação e a implementação de casos de teste.

➡️ **[Ver resposta](#2006--q53-testes-de-software-afirmação-falsa)**

---

### Questão 54 — Pontos de função

Os pontos de função em um software são calculados estimando-se as seguintes características do software:

- a) Entradas e saídas externas, interações com usuários, interfaces externas, e arquivos utilizados pelo sistema.
- b) Tamanho do código, entradas e saídas externas, interfaces externas, e produtividade do sistema.
- c) Complexidade do produto, experiência pessoal, prazo, número de pessoas envolvidas, e confiabilidade.
- d) Tamanho do código, produtividade do sistema, experiência pessoal, prazo, e arquivos utilizados pelo sistema.
- e) Volatilidade da plataforma de desenvolvimento, entradas e saídas externas, número de pessoas envolvidas, interações com usuários, e confiabilidade.

➡️ **[Ver resposta](#2006--q54-pontos-de-função)**

---

### Questão 55 — Setores do desenvolvimento em espiral

Identifique a opção que contém os quatro setores que compõem cada loop do desenvolvimento em espiral:

- a) Definição dos requisitos, análise, projeto e testes.
- b) Descrição dos objetivos, planejamento, identificação dos riscos e testes.
- c) Requisitos, desenvolvimento, validação e evolução.
- d) Identificação dos riscos, projeto, implementação e testes.
- e) Definição de objetivos, avaliação e redução dos riscos, desenvolvimento e validação, e planejamento.

➡️ **[Ver resposta](#2006--q55-setores-do-desenvolvimento-em-espiral)**

---

### Questão 56 — Teste de valores-limite

Dados 3 valores inteiros A, B e C (em ordem decrescente, cada um entre 1 e 100) representando lados de um triângulo, o programa deve fornecer o tipo do triângulo ou "entradas inválidas". Qual dos conjuntos de teste abaixo poderiam ser usados nos testes de valores-limite?

- a) (5, 3, 4), (0, 0, 0), (10, 5, 5)
- b) (101, 20, 5), (1, 0, 0), (30, 1, -1)
- c) (3, 4, 7), (12, 9, 6), (1,1,1)
- d) (2, 2, 2), (3, 5, 8), (5, 5, 5)
- e) (0,0,0), (minint, maxint, maxint), (0, 0, -1)

➡️ **[Ver resposta](#2006--q56-teste-de-valores-limite)**

---

### Questão 57 — Teste do critério de todos os ramos

O código implementa o MDC de dois inteiros pelo algoritmo de Euclides. Qual dos conjuntos de teste poderiam ser usados para atender ao critério de todos os ramos?

- a) {(0, 3), (4, −2), (5, 4)}
- b) {(0, −1), (4, 0), (−1, 0)}
- c) {(6, 3), (4, 2), (0, 0)}
- d) {(12, 9), (0, 2), (4, 0)}
- e) {(3, 5), (−1, −1), (9, 4)}

➡️ **[Ver resposta](#2006--q57-teste-do-critério-de-todos-os-ramos)**

---

## 2007

> Caderno `2007/caderno_2007.pdf`.

### Questão 29 — Conceitos de orientação a objetos (encapsulamento, polimorfismo, herança)

- **I.** Encapsulamento é a capacidade de uma operação atuar de modos diversos em classes diferentes.
- **II.** Polimorfismo é o compartilhamento de atributos e métodos entre classes com base em um relacionamento hierárquico.
- **III.** Herança consiste no processo de ocultação dos detalhes internos de implementação de um objeto.
- **IV.** Sobreposição é a redefinição das funções de um método herdado. Os métodos apresentam assinaturas iguais.
- **V.** Em JAVA, todos os métodos numa classe abstrata devem ser declarados como abstratos.

- a) apenas a afirmativa IV está correta.
- b) apenas as afirmativas III e IV estão corretas.
- c) apenas as afirmativas I, IV e V estão corretas.
- d) apenas as afirmativas I, III e V estão corretas.
- e) todas as afirmativas são falsas.

➡️ **[Ver resposta](#2007--q29-conceitos-de-orientação-a-objetos-encapsulamento-polimorfismo-herança)**

---

### Questão 36 — Agregação (modelagem OO)

- **I.** Uma agregação é formada por agregado (todo) e componentes (partes).
- **II.** Uma agregação não é transitiva e, portanto, não pode modelar situações desse tipo.
- **III.** A simetria é uma das principais características de uma agregação.

- a) as três afirmativas são falsas.
- b) as três afirmativas são verdadeiras.
- c) apenas a afirmativa I é verdadeira.
- d) apenas as afirmativas I e II são verdadeiras.
- e) apenas a afirmativa III é verdadeira.

➡️ **[Ver resposta](#2007--q36-agregação-modelagem-oo)**

---

### Questão 37 — Multiplicidade um-para-muitos (UML)

Assinale a que apresenta uma situação de associação um-para-muitos (1:n), seguindo a notação "associação (classe1, classe2)".

- a) Comprar (Jornal, Leitor)
- b) Casar (Marido, Esposa)
- c) Torcer (Time, Pessoa)
- d) Votar (Prefeito, Eleitor)
- e) Escrever (Coluna, Colunista)

➡️ **[Ver resposta](#2007--q37-multiplicidade-um-para-muitos-uml)**

---

### Questão 52 — Diagramas da UML 2.0

- **I.** O Diagrama de Comunicação dá ênfase à troca de mensagens entre os objetos; embora partilhe elementos com o Diagrama de Sequências, não apresenta linhas de vida.
- **II.** Ao detalhar um estado individual no Diagrama de Máquina de Estados, podemos utilizar o recurso estado composto, que possibilita a representação de subestados.
- **III.** A UML 2.0 disponibiliza o Diagrama de Tempo, que descreve as mudanças de estado de um objeto ao longo do tempo.
- **IV.** A UML 2.0 oferece o Diagrama de Interação Geral, uma variação do Diagrama de Atividades no qual são utilizados quadros ao invés de nós de ação.

- a) são verdadeiras todas as afirmativas.
- b) nenhuma das afirmativas é verdadeira.
- c) somente as afirmativas II e III são verdadeiras.
- d) somente as afirmativas III e IV são verdadeiras.
- e) somente as afirmativas I, II e III são verdadeiras.

➡️ **[Ver resposta](#2007--q52-diagramas-da-uml-20)**

---

### Questão 53 — Diagrama de Casos de Uso (include/extends)

> _Depende da figura do diagrama de casos de uso (sistema de EAD) no caderno._

- **I.** O relacionamento `<include>` entre "Elaborar Novo Curso", "Configurar Curso" e "Selecionar Material Didático" representa um caminho obrigatório de execução.
- **II.** O caso de uso "Consultar Detalhes sobre Material Didático" só é executado se "Selecionar Material Didático" tiver sido executado anteriormente.
- **III.** Os relacionamentos especiais `<include>` e `<extends>` são exclusivos para casos de uso.
- **IV.** A utilização de diferentes perfis de usuário (atores "Aluno" e "Professor") é representada por composição.

- a) todas as afirmativas são verdadeiras.
- b) nenhuma das afirmativas é verdadeira.
- c) somente as afirmativas II e III são verdadeiras.
- d) somente as afirmativas III e IV são verdadeiras.
- e) somente as afirmativas I, II e III são verdadeiras.

➡️ **[Ver resposta](#2007--q53-diagrama-de-casos-de-uso-includeextends)**

---

### Questão 54 — Qualidade de software (MPS.BR, CMMI, rastreabilidade)

- **I.** O MPS.br está em conformidade com a ISO/IEC 12207, mas não apresenta estratégia de compatibilidade com o CMMI.
- **II.** A rastreabilidade de requisitos proporciona melhor visibilidade para a gerência de qualidade do projeto.
- **III.** Uma empresa certificada por CMMI ou MPS.br oferece produtos de software também certificados.
- **IV.** A padronização é um dos fundamentos básicos da gerência da qualidade (na documentação, no código e no processo).

- a) Todas as afirmativas são verdadeiras.
- b) Nenhuma das afirmativas é verdadeira.
- c) Somente as afirmativas II e III são verdadeiras.
- d) Somente as afirmativas II e IV são verdadeiras.
- e) Somente as afirmativas I, II e III são verdadeiras.

➡️ **[Ver resposta](#2007--q54-qualidade-de-software-mpsbr-cmmi-rastreabilidade)**

---

### Questão 55 — Documento de projeto de software

Assinale a alternativa que contém tópicos de um modelo de guia para o documento de projeto.

- a) Objetivo, escopo, requisitos, principais características do projeto e detalhes do código.
- b) Objetivo, prioridades gerais, visão geral do projeto, principais características do projeto e detalhes do projeto.
- c) Visão geral do projeto, escopo, objetivo, principais características do projeto e detalhes do código.
- d) Objetivo, prioridades gerais, requisitos, escopo e detalhes do projeto.
- e) Nenhuma das anteriores.

➡️ **[Ver resposta](#2007--q55-documento-de-projeto-de-software)**

---

## 2008

> Caderno `2008/caderno_2008.pdf`.

### Questão 5 — Métodos ágeis, UML, padrões de projeto e requisitos (assertivas INCORRETAS)

- **I.** Extreme Programming, RUP e Prototipação são exemplos de métodos ágeis.
- **II.** Na UML2, diagramas de contextos são usados para representar o sistema e sua interação com atores e ambiente externo.
- **III.** Os padrões de projeto de software são classificados em padrões de criação, estruturais e comportamentais.
- **IV.** A falha para cumprir um requisito funcional pode degradar o sistema e a falha em cumprir um requisito não-funcional pode tornar todo um sistema inútil.

- a) todas as afirmativas.
- b) apenas as afirmativas I e II.
- c) apenas as afirmativas I, II e III.
- d) apenas as afirmativas I, III e IV.
- e) apenas as afirmativas II e III.

➡️ **[Ver resposta](#2008--q5-métodos-ágeis-uml-padrões-de-projeto-e-requisitos-assertivas-incorretas)**

---

### Questão 6 — Processos, gerência de projeto, teste e manutenção (assertivas CORRETAS)

- **I.** No ciclo de vida clássico, a especificação pode ser desenvolvida gradativamente à medida que os usuários compreendem melhor suas necessidades.
- **II.** O gerente de projeto é responsável pelo planejamento, gerenciamento de riscos e estimativa de custo e esforço.
- **III.** O teste estrutural requer o conhecimento do algoritmo e da implementação do programa na definição dos casos de teste.
- **IV.** A etapa de manutenção tem por objetivo unicamente corrigir erros e defeitos encontrados no software.

- a) todas as afirmativas.
- b) apenas as afirmativas I e II.
- c) apenas as afirmativas I, II e III.
- d) apenas as afirmativas II e III.
- e) apenas as afirmativas II, III e IV.

➡️ **[Ver resposta](#2008--q6-processos-gerência-de-projeto-teste-e-manutenção-assertivas-corretas)**

---

### Questão 20 — Conceitos de OO (assertivas INCORRETAS)

- **I.** Ocultar dados dentro das classes e disponibilizá-los apenas por métodos chama-se sobrescrita de atributos.
- **II.** Uma subclasse reimplementar métodos herdados chama-se sobrecarga de métodos.
- **III.** Em Java não existe herança múltipla como em C++; a única maneira de obter algo parecido é via interfaces.

- a) apenas a afirmativa I está incorreta.
- b) apenas a afirmativa II está incorreta.
- c) apenas a afirmativa III está incorreta.
- d) apenas as afirmativas I e III estão incorretas.
- e) apenas as afirmativas I e II estão incorretas.

➡️ **[Ver resposta](#2008--q20-conceitos-de-oo-assertivas-incorretas)**

---

### Questão 39 — Associações reflexivas (modelagem OO)

- **I.** Acontecem quando instâncias de uma mesma classe se relacionam.
- **II.** Não permitem o uso de papéis (rótulos) para clarificar os relacionamentos.
- **III.** Permitem multiplicidade somente do tipo um-para-um (1:1).

- a) as três afirmativas são falsas.
- b) as três afirmativas são verdadeiras.
- c) apenas a afirmativa I é verdadeira.
- d) as afirmativas I e II são verdadeiras.
- e) apenas a afirmativa III é verdadeira.

➡️ **[Ver resposta](#2008--q39-associações-reflexivas-modelagem-oo)**

---

### Questão 40 — Multiplicidade de associação (UML)

Assinale a alternativa que melhor descreve a multiplicidade da associação Casar(Marido, Esposa).

- a) 1:1
- b) 1:n
- c) n:n
- d) 2:1
- e) 1:2

➡️ **[Ver resposta](#2008--q40-multiplicidade-de-associação-uml)**

---

### Questão 41 — Visibilidade de membros de classe (modelagem OO)

Um dado que só deve ser acessado por instâncias da própria classe deve ser:

- a) Somente público
- b) Somente privado
- c) Somente protegido
- d) Privado ou público
- e) Privado ou protegido

➡️ **[Ver resposta](#2008--q41-visibilidade-de-membros-de-classe-modelagem-oo)**

---

## 2009

> Caderno `2009/caderno_2009.pdf`.

### Questão 51 — Teste de software (casos de teste e grafo de fluxo)

Refere-se a um trecho de programa que classifica triângulos.

- **I.** É possível exercitar todos os comandos do programa com 5 casos de teste.
- **II.** Um limite superior do número de caminhos linearmente independentes do grafo de fluxo do programa é 4.
- **III.** Admitindo condições compostas por nó, o número de regiões de seu grafo de fluxo é 4.

- a) Apenas a afirmativa I é verdadeira.
- b) Apenas a afirmativa II é verdadeira.
- c) Apenas a afirmativa III é verdadeira.
- d) Apenas as afirmativas I e II são verdadeiras.
- e) Todas as afirmativas são verdadeiras.

➡️ **[Ver resposta](#2009--q51-teste-de-software-casos-de-teste-e-grafo-de-fluxo)**

---

### Questão 52 — Modelos prescritivos de processo (prototipação, RAD, Processo Unificado)

- **I.** Uma das vantagens do modelo de prototipação é servir como base para entendimento dos requisitos do sistema.
- **II.** Um dos problemas do modelo RAD é a necessidade de conseguir recursos suficientes para a montagem de vários grupos operando em paralelo.
- **III.** O caso de negócio (Business Case) é um dos produtos da fase de Concepção do Processo Unificado.

- a) Apenas a afirmativa I é verdadeira
- b) Apenas a afirmativa II é verdadeira
- c) Apenas a afirmativa III é verdadeira
- d) Apenas as afirmativas I e II são verdadeiras
- e) Todas as afirmativas são verdadeiras

➡️ **[Ver resposta](#2009--q52-modelos-prescritivos-de-processo-prototipação-rad-processo-unificado)**

---

### Questão 53 — Requisitos funcionais e não-funcionais

- **I.** Requisitos não-funcionais não são mensuráveis.
- **II.** Requisitos funcionais descrevem as funções que o software deverá executar.
- **III.** Requisitos não-funcionais expressam condições que o software deve atender ou qualidades específicas que o software deve ter.

- a) Somente as afirmativas I e II são verdadeiras.
- b) Somente as afirmativas II e III são verdadeiras.
- c) Somente a afirmativa III é verdadeira.
- d) As afirmativas I, II e III são falsas.
- e) Todas as afirmativas são verdadeiras.

➡️ **[Ver resposta](#2009--q53-requisitos-funcionais-e-não-funcionais)**

---

### Questão 65 — Diagrama de Casos de Uso (interpretação)

> _Depende da figura do diagrama de casos de uso no caderno (não reproduzida no texto extraído)._

Assinale a alternativa FALSA:

- a) O Ator 1 pode participar do Caso de Uso B.
- b) O Ator 1 pode participar do Caso de Uso D.
- c) O Ator 2 pode participar do Caso de Uso A.
- d) O Ator 2 pode participar do Caso de Uso B.
- e) O Ator 2 pode participar do Caso de Uso C.

➡️ **[Ver resposta](#2009--q65-diagrama-de-casos-de-uso-interpretação)**

---

### Questão 66 — Diagrama de Classes (associações e multiplicidade)

> _Depende da figura do diagrama de classes no caderno (não reproduzida no texto extraído)._

Assinale a alternativa FALSA:

- a) Todo Professor está associado a um Departamento.
- b) Todo Funcionario está associado a um Departamento.
- c) Um Departamento pode ter nenhum Professor associado.
- d) Um Departamento pode ter nenhum Funcionário associado.
- e) Todo Departamento tem ao menos um Funcionário.

➡️ **[Ver resposta](#2009--q66-diagrama-de-classes-associações-e-multiplicidade)**

---

## 2010

> Caderno `2010/caderno_2010.pdf`.

### Questão 62 — Engenharia de Requisitos

- **I.** A Engenharia de Requisitos precisa ser adaptada às necessidades do processo, do projeto, do produto e do pessoal.
- **II.** No levantamento e análise, a equipe técnica trabalha com cliente e usuários finais para descobrir o domínio, os serviços, o desempenho exigido, as restrições de hardware etc.
- **III.** Na medida em que a informação de vários pontos de vista é coletada, os requisitos emergentes são consistentes.
- **IV.** A validação de requisitos se ocupa de mostrar que estes realmente definem o sistema que o cliente deseja.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e IV são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2010--q62-engenharia-de-requisitos)**

---

### Questão 63 — Relacionamentos na UML (dependência, generalização, associação)

Correlacione os tipos de relacionamentos e suas descrições.

- **(I)** É um relacionamento de utilização: um item usa as informações e serviços de outro, mas não necessariamente o inverso.
- **(II)** É um relacionamento entre itens gerais e tipos mais específicos desses itens.
- **(III)** É um relacionamento estrutural que conecta objetos de itens, permitindo navegar de um objeto de uma classe até o de outra e vice-versa.

(A) Associação · (B) Dependência · (C) Generalização

- a) I-A; II-B; III-C.
- b) I-B; II-A; III-C.
- c) I-B; II-C; III-A.
- d) I-C; II-B; III-A.
- e) I-C; II-A; III-B.

➡️ **[Ver resposta](#2010--q63-relacionamentos-na-uml-dependência-generalização-associação)**

---

### Questão 67 — Ciclo de vida de desenvolvimento de software

- **I.** O desenvolvimento em cascata baseia-se em desenvolver uma implementação inicial, discuti-la com o usuário e aprimorá-la por versões subsequentes.
- **II.** No modelo espiral, cada loop representa uma fase; exige a consideração direta dos riscos técnicos em todos os estágios.
- **III.** O RAD é um modelo incremental que enfatiza um ciclo de desenvolvimento rápido, adaptando o cascata com construção baseada em componentes.
- **IV.** O modelo incremental combina elementos do cascata aplicado de maneira iterativa, com estágios de entrega de subconjuntos das funcionalidades.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e IV são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2010--q67-ciclo-de-vida-de-desenvolvimento-de-software)**

---

## 2011

> Caderno `2011/caderno_2011.pdf`.

### Questão 57 — Diagramas UML

Em relação aos diagramas da UML, é correto afirmar:

- a) Os diagramas de interação descrevem como grupos de classes colaboram. O diagrama de sequência captura o comportamento de vários cenários, mostrando como as classes e mensagens são passadas no contexto de um conjunto de casos de uso.
- b) O diagrama de máquina de estados permite visualizar um workflow ou processo de negócio, útil para detalhar um caso de uso com workflow complexo, muitas partes e ações concorrentes.
- c) A UML 2.0 divide os diagramas em estruturais e comportamentais. O diagrama de componentes é um diagrama comportamental que representa a topologia física do sistema e suas dependências.
- d) O diagrama de casos de uso apresenta as funcionalidades externamente observáveis do sistema e os elementos externos que interagem com ele (atores), que podem ser pessoas, outros sistemas e equipamentos.
- e) O modelo de domínio representa classes conceituais do mundo real e as restrições da tecnologia da solução, devendo conter atributos e operações de cada classe.

➡️ **[Ver resposta](#2011--q57-diagramas-uml)**

---

### Questão 60 — Verificação, validação e testes

- **I.** Validação: "Estamos construindo o produto certo?"; Verificação: "Estamos construindo o produto corretamente?".
- **II.** Para um ano de nascimento válido entre 1900 e 2011, a análise de valor limite gera 1899, 1900, 1901, 2010, 2011, 2012 e 0.
- **III.** V&V envolvem análise estática e dinâmica, e apenas a análise dinâmica envolve a execução do produto.
- **IV.** Um dos objetivos do teste de caixa-preta é garantir que todos os caminhos do programa sejam exercitados ao menos uma vez, aplicando-se a técnica do caminho básico.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e IV são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2011--q60-verificação-validação-e-testes)**

---

## 2012

> Caderno `2012/caderno_2012.pdf`.

### Questão 52 — Teste estrutural (fluxo de dados: todas-definições e todos-usos)

Variável X definida nos vértices 1, 3, 8 e 10; usada nos vértices 4, 7 e 9; usada nas arestas (6,7) e (6,8). Número de requisitos de teste dos critérios todas-definições e todos-usos, respectivamente:

- a) 3 e 8
- b) 3 e 12
- c) 4 e 8
- d) 4 e 12
- e) 4 e 15

➡️ **[Ver resposta](#2012--q52-teste-estrutural-fluxo-de-dados-todas-definições-e-todos-usos)**

---

### Questão 54 — Técnicas e critérios de teste de software

Relacione as técnicas de teste com os seus critérios.

- **(I)** Funcional · **(II)** Estrutural · **(III)** Baseado em defeitos · **(IV)** Baseado em modelo
- **(A)** Teste de mutação · **(B)** MCDC · **(C)** Método W · **(D)** Grafo causa-efeito

- a) I-B, II-D, III-A, IV-C.
- b) I-B, II-D, III-C, IV-A.
- c) I-C, II-B, III-A, IV-D.
- d) I-D, II-B, III-A, IV-C.
- e) I-D, II-C, III-B, IV-A.

➡️ **[Ver resposta](#2012--q54-técnicas-e-critérios-de-teste-de-software)**

---

## 2013

> Caderno `2013/caderno_2013.pdf`.

### Questão 52 — Desenvolvimento rápido/incremental de software

- **I.** Esses processos requerem que os requisitos estejam todos especificados completamente antes de projetar, construir e testar.
- **II.** O software é desenvolvido como uma série de incrementos, cada um com novas funcionalidades.
- **III.** Usuários finais e stakeholders são envolvidos na especificação e avaliação de cada versão, podendo propor alterações e novos requisitos.
- **IV.** Os incrementos de uma nova versão são disponibilizados aos clientes a cada duas ou três semanas, por exemplo.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2013--q52-desenvolvimento-rápidoincremental-de-software)**

---

### Questão 54 — Técnicas de teste (caixa-preta e caixa-branca)

- **I.** O teste Caixa Preta visa encontrar funções não encontradas ou incorretas e erros de interface.
- **II.** O teste Caixa Branca garante que todos os caminhos independentes de um módulo sejam executados ao menos uma vez e executa todas as decisões lógicas nos caminhos verdadeiro e falso.
- **III.** O teste de Estruturas de Controle verifica a hierarquia entre classes e problemas de conexão entre elas.
- **IV.** Testes baseados em cenários concentram-se no produto para identificar erros e corrigi-los no menor tempo possível.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2013--q54-técnicas-de-teste-caixa-preta-e-caixa-branca)**

---

## 2014

> Caderno `2014/caderno_2014.pdf`.

### Questão 53 — Níveis e tipos de teste de software

Assinale a alternativa correta.

- a) O método da caixa preta objetiva executar um subconjunto de testes previamente executados.
- b) Os testes de aceitação têm como objetivo a verificação de um elemento tratado, logicamente, como uma unidade de implementação.
- c) Os testes de integração objetivam verificar se as unidades implementadas funcionam em conjunto com as unidades implementadas em iterações anteriores.
- d) Os testes de unidade objetivam validar o produto, verificando se ele atende às funcionalidades requisitadas.
- e) Os testes de regressão objetivam determinar os defeitos da estrutura interna do produto, exercitando os caminhos de execução.

➡️ **[Ver resposta](#2014--q53-níveis-e-tipos-de-teste-de-software)**

---

### Questão 56 — Requisitos de software

- **I.** A descoberta de falhas e inadequações, assim como a falta de detalhes, podem alterar os requisitos de um produto.
- **II.** Funcionalidades, interfaces externas e desempenho devem ser incluídas na especificação dos requisitos.
- **III.** Requisitos como custo, cronograma e critérios de V&V são aspectos gerenciais e devem ser excluídos das especificações dos requisitos de software.
- **IV.** O usuário chave é uma pessoa capacitada para implementar as funcionalidades básicas do produto.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2014--q56-requisitos-de-software)**

---

## 2015

> Caderno `2015/caderno_2015.pdf`.

### Questão 38 — Diagrama de classes UML (agregação e navegabilidade)

> _Depende do diagrama de classes (Cliente, Compra, Item) no caderno._

Nesse diagrama,

- a) a navegabilidade da classe "Cliente" para a classe "Compra" indica que, em termos de código, o atributo "compras" é da classe "Compra".
- b) a representação gráfica de agregação indica que não existe compra sem item.
- c) a representação gráfica indica que existe um atributo itens na classe "Cliente".
- d) a cardinalidade das duas relações gera atributos listas nas classes correspondentes.
- e) as relações "compras" e "itens" não geram atributos em termos de código.

➡️ **[Ver resposta](#2015--q38-diagrama-de-classes-uml-agregação-e-navegabilidade)**

---

## 2016

> Caderno `2016/caderno_2016.pdf`.

### Questão 31 — Diagrama de classes UML (polimorfismo)

> _Depende do diagrama de classes (Veículo, Roda, Peça) no caderno._

Assinale a alternativa que se relaciona diretamente com o conceito de Polimorfismo.

- a) A relação entre as classes "Veículo" e "Roda".
- b) O método "solicita_compra()" das classes "Peça" e "Veículo".
- c) Os atributos "aro: Integer" e "cor: String" da classe "Roda".
- d) O atributo "nome: String" da classe "Peça".
- e) O atributo "ano: Integer" da classe "Veículo".

➡️ **[Ver resposta](#2016--q31-diagrama-de-classes-uml-polimorfismo)**

---

### Questão 33 — Padrão de projeto Singleton

Assinale a alternativa correta em relação ao padrão de projeto Singleton.

- a) Possui apenas 2 classes.
- b) É instanciado através da chamada de um método público e estático.
- c) Possui um membro privado não estático da própria classe.
- d) Tem que ter o construtor público para funcionar.
- e) Não é um padrão de criação.

➡️ **[Ver resposta](#2016--q33-padrão-de-projeto-singleton)**

---

### Questão 53 — Teste de software (análise de valor limite)

Componente que verifica se a leitura está dentro da escala Likert (intervalo fechado de 1 a 5), fracionando em três classes. Selecione o conjunto que expressa a análise de valor limite.

- a) Classe 1: 0 e 1; Classe 2: 2 e 4; Classe 3: 5 e 6.
- b) Classe 1: 0 e -1; Classe 2: 2 e 4; Classe 3: 5 e -6.
- c) Classe 1: 0; Classe 2: 2 e 4; Classe 3: 5 e 6.
- d) Classe 1: 0; Classe 2: 3 e 4; Classe 3: 6.
- e) Classe 1: 0; Classe 2: 2 e 4; Classe 3: 7.

➡️ **[Ver resposta](#2016--q53-teste-de-software-análise-de-valor-limite)**

---

### Questão 56 — Valores da metodologia XP (ágil)

Os cinco valores fundamentais da metodologia XP são?

- a) Comunicação, simplicidade, feedback, coragem e respeito.
- b) Ética, capacitação, transparência, união e fidelização.
- c) Comunicação, ética, feedback, tecnologia e resultados.
- d) Liberdade, igualdade, ética, respeito e fraternidade.
- e) Comunicação, ética, união, resultados e liberdade.

➡️ **[Ver resposta](#2016--q56-valores-da-metodologia-xp-ágil)**

---

### Questão 70 — Consistência entre diagramas UML

> _Depende da figura com os três diagramas (caso de uso, sequência e classes) no caderno._

Ao analisar esses diagramas, é correto afirmar que:

- a) Existe uma inconsistência entre os diagramas de classe e sequência.
- b) O objeto :Interface não poderia estar presente no diagrama de sequência, pois não possui classe correspondente.
- c) Os diagramas estão consistentes.
- d) As trocas de mensagens do diagrama de sequência possuem os métodos correspondentes no diagrama de classes.
- e) O objeto candidato não pode ser "estereotipado" como ator.

➡️ **[Ver resposta](#2016--q70-consistência-entre-diagramas-uml)**

---

## 2017

> Caderno `2017/caderno_2017_tipo1.pdf`. Gabarito comum aos tipos 1 e 2.

### Questão 28 — Diagrama de classes UML (polimorfismo)

> _Depende do diagrama de classes (Artefato, Livro, Capítulo, Página) no caderno._

Assinale a alternativa que se relaciona diretamente com o conceito de polimorfismo.

- a) A relação entre as classes "Livro" e "Capítulo".
- b) Os atributos "número: int" e "númeroDePágs: int" da classe "Capítulo".
- c) O método "ImprimeNome" das classes "Artefato" e "Livro".
- d) O atributo "autor: String" da classe "Livro".
- e) A relação entre as classes "Capítulo" e "Página".

➡️ **[Ver resposta](#2017--q28-diagrama-de-classes-uml-polimorfismo)**

---

### Questão 53 — Gerência de configuração

Atividades essenciais à gestão de configuração:

- ___ de gerenciamento de configuração.
- Gerenciamento de ___.
- Gerenciamento de versões e de ___.
- ___ de sistemas.

- a) Planejamento – mudanças – componentes – Auditoria
- b) Definição – auditoria – releases – Construção
- c) Definição – mudanças – itens de configuração – Auditoria
- d) Planejamento – mudanças – releases – Construção
- e) Planejamento – auditoria – itens de configuração – Construção

➡️ **[Ver resposta](#2017--q53-gerência-de-configuração)**

---

### Questão 56 — Diagramas UML (implantação, componentes, sequência, pacotes)

- Diagrama de ___: modela a arquitetura em tempo de execução (nós de hardware e mapeamento de componentes).
- Diagrama de ___: modela a organização estrutural em termos de componentes de software e dependências.
- Diagrama de ___: modela a troca de mensagens entre objetos, enfatizando o sequenciamento no tempo.
- Diagrama de ___: modela a arquitetura por agrupamentos lógicos e dependências entre eles.

- a) Implantação – Classes – Sequência – Componentes
- b) Componentes – Classes – Interação – Pacotes
- c) Implantação – Componentes – Sequência – Pacotes
- d) Componentes – Pacotes – Sequência – Classes
- e) Implantação – Componentes – Comunicação – Pacotes

➡️ **[Ver resposta](#2017--q56-diagramas-uml-implantação-componentes-sequência-pacotes)**

---

### Questão 70 — Requisitos não funcionais

- ___: o software deve ser desenvolvido em Java versão 7.4.
- ___: deve ser possível acessar o sistema a partir dos browsers Chrome, Internet Explorer e Safari.
- ___: o sistema deve extrair os tweets utilizando a API REST disponível.

- a) Desempenho – Portabilidade – Padrões
- b) Eficiência – Padrões – Portabilidade
- c) Implementação – Interoperabilidade – Portabilidade
- d) Implementação – Portabilidade – Interoperabilidade
- e) Eficiência – Padrões – Interoperabilidade

➡️ **[Ver resposta](#2017--q70-requisitos-não-funcionais)**

---

## 2018

> Caderno `2018/caderno_2018.pdf`.

### Questão 28 — Diagrama de classes UML (polimorfismo)

> _Depende do diagrama de classes (Artefato, Veículo, Roda, Pneu, Aerofólio) no caderno._

Assinale a alternativa correta.

- a) O relacionamento entre "Veículo" e "Roda" se relaciona diretamente com polimorfismo.
- b) O relacionamento entre "Roda" e "Pneu" se relaciona diretamente com polimorfismo.
- c) O relacionamento entre "Veículo" e "Pneu" se relaciona diretamente com polimorfismo.
- d) O relacionamento entre "Artefato" e "Veículo" se relaciona diretamente com polimorfismo.
- e) O relacionamento entre "Veículo" e "Aerofólio" se relaciona diretamente com polimorfismo.

➡️ **[Ver resposta](#2018--q28-diagrama-de-classes-uml-polimorfismo)**

---

### Questão 53 — Gestão de riscos (gerência de projetos)

- ( ) A análise de riscos deve associar a cada risco uma probabilidade de ocorrência e uma avaliação de impacto.
- ( ) Um plano de contingência visa reduzir a probabilidade de ocorrência de um risco e minimizar seu impacto.
- ( ) A gerência de riscos é um processo contínuo; à medida que o projeto avança, os riscos e as estratégias podem se alterar.

- a) V – F – V.
- b) V – F – F.
- c) F – V – F.
- d) F – F – V.
- e) V – V – V.

➡️ **[Ver resposta](#2018--q53-gestão-de-riscos-gerência-de-projetos)**

---

### Questão 56 — Notação UML 2.0 (classes, comunicação, componentes)

- **I.** Um diagrama de classes ressalta relações estruturais entre classificadores (classes e interfaces).
- **II.** Diagramas de comunicação modelam a troca de mensagens entre objetos, enfatizando as relações estruturais.
- **III.** Um diagrama de componentes mostra os componentes de software instalados em unidades de processamento (e.g. servidores).

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) Apenas II e III.

➡️ **[Ver resposta](#2018--q56-notação-uml-20-classes-comunicação-componentes)**

---

### Questão 70 — Testes de sistema (recuperação, stress, implantação)

- Teste de ___: fazer o software falhar de diferentes maneiras para verificar a capacidade de recuperação.
- Teste de ___: exercitar o sistema em situações de demanda anormal de recursos (quantidade, frequência ou volume).
- Teste ___: exercitar o software em cada ambiente/plataforma; pode incluir procedimentos de instalação e documentação.

- a) recuperação – stress – de implantação
- b) segurança – stress – beta
- c) recuperação – carga – de implantação
- d) segurança – carga – de implantação
- e) recuperação – stress – beta

➡️ **[Ver resposta](#2018--q70-testes-de-sistema-recuperação-stress-implantação)**

---

## 2019

> Caderno `2019/caderno_2019.pdf`.

### Questão 28 — Diagrama de classes UML — **ANULADA**

> _Questão anulada pela banca (gabarito oficial marca `*`). Dependia de figura de diagrama de classes (composição, herança, polimorfismo)._

---

### Questão 53 — Testes de regressão

- ( ) Uma suite de testes de regressão bem planejada deve conter dois tipos de casos de teste: os focados nos componentes diretamente relacionados à mudança e os que exercitam funcionalidades existentes que possam ter sido afetadas.
- ( ) A execução manual de testes de regressão é inviável.
- ( ) Testes de regressão podem estar relacionados tanto a testes funcionais quanto a testes não funcionais.

- a) F – V – F.
- b) V – V – V.
- c) V – F – V.
- d) F – F – F.
- e) F – F – V.

➡️ **[Ver resposta](#2019--q53-testes-de-regressão)**

---

### Questão 56 — Padrões arquiteturais de software (MVC, Broker)

- ( ) Um padrão arquitetural nem sempre é adequado; contexto e sistema de forças fazem parte da escolha.
- ( ) O padrão MVC é uma adaptação do padrão Camadas: Visão (apresentação), Modelo (objetos da aplicação) e Controle (entre as duas, com as regras do negócio).
- ( ) O padrão Broker é voltado a ambientes distribuídos; um componente (broker) media e desacopla clientes e servidores.

- a) V – V – V.
- b) F – F – V.
- c) V – V – F.
- d) V – F – V.
- e) F – V – F.

➡️ **[Ver resposta](#2019--q56-padrões-arquiteturais-de-software-mvc-broker)**

---

### Questão 70 — Gerência de projetos de software

- ( ) A gerência efetiva deve abranger três aspectos: produto, processo e projeto.
- ( ) A análise de risco visa analisar a viabilidade de produzir software dentro do custo e esforço estimados.
- ( ) O desenvolvimento de cronogramas pode ser auxiliado por modelos como PERT ou CPM.

- a) V – V – V.
- b) V – F – V.
- c) F – F – F.
- d) F – F – V.
- e) V – V – F.

➡️ **[Ver resposta](#2019--q70-gerência-de-projetos-de-software)**

---

## 2022

> Caderno `2022/caderno_2022.pdf`.

### Questão 27 — Diagrama de classes UML

> _Depende do diagrama de classes (Sofá, Rack, Mesa, Cadeira) no caderno._

Assinale a alternativa correta.

- a) A classe "Sofá" tem uma relação de polimorfismo com a classe "Rack".
- b) A classe "Sofá" tem uma relação de composição com a classe "Rack".
- c) A classe "Cadeira" é herdada da classe "Mesa".
- d) Todas as classes devem implementar o método "float calculaPreço()" obrigatoriamente.
- e) Quando uma instância da classe "Mesa" é apagada, a(s) instância(s) da classe "Cadeira" permanece(m).

➡️ **[Ver resposta](#2022--q27-diagrama-de-classes-uml)**

---

### Questão 31 — Diagrama de classes UML (polimorfismo)

> _Depende do diagrama de classes (Artefato, Livro, Capítulo) no caderno._

Assinale a alternativa que se relaciona diretamente com o conceito de polimorfismo.

- a) A relação entre as classes "Livro" e "Capitulo".
- b) O método "ImprimeNome" das classes "Artefato" e "Livro".
- c) Os atributos "numero: Integer" e "numeroDeFiguras: Integer" da classe "Capitulo".
- d) O atributo "autor: String" da classe "Livro".
- e) A cardinalidade da relação entre "Livro" e "Capitulo".

➡️ **[Ver resposta](#2022--q31-diagrama-de-classes-uml-polimorfismo)**

---

### Questão 53 — Manutenção de software

- **I.** As atividades de Reparação de Defeitos lidam com erros no código, enquanto Adaptação ao Ambiente lida com requisitos mal compreendidos ou incorretamente implementados.
- **II.** A adição de novas funcionalidades em um sistema em manutenção costuma ser mais cara que implementá-las durante o desenvolvimento original.
- **III.** A reengenharia de sistemas, também denominada refatoração (refactoring), é o processo de melhorar a estrutura de sistemas e programas.

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) Apenas II e III.

➡️ **[Ver resposta](#2022--q53-manutenção-de-software)**

---

### Questão 56 — Requisitos não funcionais (Sommerville)

Classifique as subclasses de requisitos não funcionais (de cima para baixo):

- Requisitos de Ambiente (funcionar em determinados sistemas operacionais).
- Requisitos de Legislação (direito dos pacientes à privacidade em um sistema médico).
- Requisitos de Usabilidade (acessibilidade por pessoas com deficiências).

- a) Produto – Organizacional – Externo.
- b) Organizacional – Externo – Externo.
- c) Produto – Organizacional – Produto.
- d) Organizacional – Externo – Produto.
- e) Produto – Externo – Produto.

➡️ **[Ver resposta](#2022--q56-requisitos-não-funcionais-sommerville)**

---

### Questão 70 — Gestão da qualidade de software

- **I.** Um objetivo da gestão de qualidade em nível de projeto é verificar que os entregáveis atendam aos requisitos funcionais e não funcionais especificados.
- **II.** Idealmente, o time de gestão de qualidade não deve estar vinculado a nenhum projeto específico e deve reportar a níveis superiores ao da gestão de projetos.
- **III.** A gestão de qualidade em nível organizacional estabelece os processos de desenvolvimento e as padronizações aplicáveis.

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) Apenas II e III.

➡️ **[Ver resposta](#2022--q70-gestão-da-qualidade-de-software)**

---

## 2023

> Caderno `2023/caderno_2023.pdf`.

### Questão 34 — Diagrama de classes UML (associação/navegabilidade)

> _Depende do diagrama de classes (Pessoa, Funcionário, Tarefa) da Figura 4 do caderno._

Assinale a alternativa correta.

- a) A classe "Pessoa" se associa com a classe "Funcionario", que por sua vez tem uma relação de generalização com a classe "Tarefa".
- b) A classe "Pessoa" herda da classe "Funcionario", que tem uma relação de associação com a classe "Tarefa".
- c) A associação com navegabilidade de "Funcionario" para "Tarefa" gera no código um atributo "lista de objetos" da classe "Tarefa" na classe "Funcionario".
- d) A classe "Tarefa" faz parte da classe "Funcionario", constituindo uma relação de agregação.
- e) O método "addTarefa(tarefa: Tarefa)" pode ser invocado a partir de uma instância da classe "Pessoa", através de polimorfismo.

➡️ **[Ver resposta](#2023--q34-diagrama-de-classes-uml-associaçãonavegabilidade)**

---

### Questão 58 — Reúso em engenharia de software

Quais assertivas representam fatores que **comprometem** o reúso de software?

- **I.** Muitos desenvolvedores preferem reescrever seus componentes acreditando que a qualidade será melhor (síndrome do "Não inventado aqui").
- **II.** O reúso pressupõe bibliotecas de componentes reutilizáveis; criar, manter e assegurar seu uso pode ser custoso.
- **III.** Desenvolver com reúso adiciona complexidade muito grande ao código e exige especialistas em reúso, tornando-o muito caro.

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) I, II e III.

➡️ **[Ver resposta](#2023--q58-reúso-em-engenharia-de-software)**

---

### Questão 59 — Revisão técnica formal (RTF)

Assinale a alternativa que NÃO representa uma boa prática na condução de uma RTF.

- a) Revisar o produto (artefato), e não quem o desenvolveu.
- b) Definir uma agenda de revisão inicial, mas estender as discussões enquanto forem encontrados problemas nos artefatos revisados.
- c) Identificar áreas problemáticas, sem tentar resolver os problemas apontados.
- d) Limitar o número de participantes e exigir preparação prévia de todos.
- e) Fornecer treinamento adequado a todos os revisores.

➡️ **[Ver resposta](#2023--q59-revisão-técnica-formal-rtf)**

---

### Questão 60 — Requisitos não funcionais (usabilidade)

Entre os RNF de produto abaixo, quais são classificados como requisitos de **usabilidade**?

- **I.** As interfaces on-line devem funcionar nos navegadores Google Chrome e Safari.
- **II.** Os funcionários devem poder usar todas as funções após quatro horas de treinamento, com no máximo 2 erros por hora em média.
- **III.** Todos os pedidos pela interface gráfica devem ter tempo de resposta máximo de 1 segundo.

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) I, II e III.

➡️ **[Ver resposta](#2023--q60-requisitos-não-funcionais-usabilidade)**

---

## 2024

> Caderno `2024/caderno_2024.pdf`.

### Questão 35 — Diagrama de classes UML (polimorfismo)

> _Depende do diagrama de classes (Ponto, Círculo, Quadro) no caderno._

Assinale a alternativa que contém o(s) elemento(s) polimórfico(s).

- a) A relação entre as classes Ponto e Quadro.
- b) Os atributos -x e -y da classe Ponto.
- c) Os métodos +getX() e +getY() da classe Ponto.
- d) Os métodos +print() das classes Ponto e Círculo.
- e) O método +setRaio() da classe Círculo.

➡️ **[Ver resposta](#2024--q35-diagrama-de-classes-uml-polimorfismo)**

---

### Questão 58 — Qualidade de software (Pressman)

O resultado final de termos um software de alta qualidade, segundo Pressman & Maxim, são os seguintes, **EXCETO**:

- a) Aumentar a complexidade dos processos de negócios.
- b) Gerar maior receita pelo produto de software.
- c) Obter maior rentabilidade quando uma aplicação suporta um processo de negócio.
- d) Obter maior disponibilidade de informações cruciais para o negócio.
- e) Obter menor exigência de manutenção, menos correções de erros e menos suporte ao cliente.

➡️ **[Ver resposta](#2024--q58-qualidade-de-software-pressman)**

---

### Questão 59 — Atividades fundamentais do processo de software (Sommerville)

"É o processo de entender e definir quais serviços são exigidos do sistema e identificar as restrições na operação e no desenvolvimento do sistema." Refere-se a qual atividade fundamental?

- a) Desenvolvimento de software.
- b) Validação de software.
- c) Evolução de software.
- d) Especificação de software.
- e) Projeto de software.

➡️ **[Ver resposta](#2024--q59-atividades-fundamentais-do-processo-de-software-sommerville)**

---

### Questão 60 — Gerenciamento de configuração de software (Pressman)

- **I.** Os elementos que constituem todas as informações geradas durante o processo de software são a configuração de software.
- **II.** À medida que o trabalho de engenharia de software progride, forma-se uma hierarquia de itens de configuração de software.
- **III.** O gerenciamento de configuração consiste em atividades para administrar as mudanças ao longo do ciclo de vida do software.

- a) Todas as assertivas estão corretas.
- b) Todas as assertivas estão incorretas.
- c) Apenas as assertivas I e II estão corretas.
- d) Apenas as assertivas I e III estão corretas.
- e) Apenas as assertivas II e III estão corretas.

➡️ **[Ver resposta](#2024--q60-gerenciamento-de-configuração-de-software-pressman)**

---

## 2025

> Caderno `2025/caderno_2025.pdf`. **Gabarito não incluído** (a pedido); as respostas oficiais destas questões não estão listadas aqui.

### Questão 35 — Polimorfismo em POO

- **I.** Polimorfismo é a capacidade de um objeto assumir diferentes formas, permitindo que métodos com o mesmo nome se comportem de maneira distinta em diferentes classes de uma hierarquia.
- **II.** O polimorfismo pode ser alcançado por sobrescrita (overriding) e, em alguns contextos, por sobrecarga (overloading), esta última considerada polimorfismo de tempo de compilação.
- **III.** O polimorfismo de inclusão (por subtipo) permite que um objeto de uma subclasse seja tratado como um objeto de sua superclasse.
- **IV.** O polimorfismo visa aumentar a coesão e reduzir o acoplamento entre as classes, tornando o código mais flexível e extensível.

- a) Apenas I e III.
- b) Apenas II e IV.
- c) Apenas III e IV.
- d) Apenas I, II e III.
- e) I, II, III e IV.

---

### Questão 58 — Padrão de projeto (Strategy)

O desenvolvedor deve modificar o código para trocar a rotina de cálculo por um modelo treinado de IA, sendo possível trocar entre eles em tempo de execução e adicionar novas formas de cálculo, com o módulo encapsulado para os que se comunicam com ele. Qual padrão de projeto usar?

- a) Decorator.
- b) Factory Method.
- c) Proxy.
- d) Builder.
- e) Strategy.

---

### Questão 59 — Modelo de ciclo de vida (Incremental)

A diretoria optou por uma estratégia baseada na entrega de versões operacionais do software em partes; cada entrega é um software completo e utilizável que se integra aos anteriores. Qual modelo de ciclo de vida essa abordagem descreve?

- a) Modelo Espiral.
- b) Modelo Incremental.
- c) Modelo Cascata.
- d) Prototipação.
- e) Modelo em V.

---

### Questão 60 — Reengenharia de software

Análise de inventário → engenharia reversa → reestruturação do código → reestruturação dos dados → engenharia direta. O conjunto completo dessas atividades descreve, na Engenharia de Software, o processo de:

- a) Refatoração de software.
- b) Manutenção adaptativa de software.
- c) Reengenharia de software.
- d) Melhoria do processo de software.
- e) Garantia da qualidade de software.

---

## Índice de anos processados

| Ano  | Caderno usado                     | Questões no escopo |
|------|-----------------------------------|--------------------|
| 2002 | Tecnologia                        | 3 (47, 48, 50)     |
| 2003 | Tecnologia                        | 5 (52–56)          |
| 2004 | Único                             | 6 (46–51)          |
| 2005 | Único                             | 5 (47–51)          |
| 2006 | Único                             | 8 (39, 40, 52–57)  |
| 2007 | Único                             | 7 (29, 36, 37, 52–55) |
| 2008 | Único                             | 6 (5, 6, 20, 39–41) |
| 2009 | Único                             | 5 (51–53, 65, 66)  |
| 2010 | Único                             | 3 (62, 63, 67)     |
| 2011 | Único                             | 2 (57, 60)         |
| 2012 | Único                             | 2 (52, 54)         |
| 2013 | Único                             | 2 (52, 54)         |
| 2014 | Único                             | 2 (53, 56)         |
| 2015 | Único                             | 1 (38)             |
| 2016 | Único                             | 5 (31, 33, 53, 56, 70) |
| 2017 | Tipo 1                            | 4 (28, 53, 56, 70) |
| 2018 | Único                             | 4 (28, 53, 56, 70) |
| 2019 | Único                             | 4 (28*, 53, 56, 70) |
| 2022 | Único                             | 5 (27, 31, 53, 56, 70) |
| 2023 | Único                             | 4 (34, 58, 59, 60) |
| 2024 | Único                             | 4 (35, 58, 59, 60) |
| 2025 | Único (sem gabarito)              | 4 (35, 58, 59, 60) |

> **Total: 91 questões** em 22 anos (2020 e 2021 não têm prova nesta pasta). `*` = questão anulada.

---

---

## Gabarito comentado

> Resolva as questões acima antes de consultar esta seção. As respostas estão agrupadas por ano.

### 2002

#### 2002 — Q47 (UML)

**Resposta: d)** Apenas as alternativas II e III. [↩ voltar](#questão-47--uml)

> _Observação:_ a I é falsa porque a UML é uma **linguagem de modelagem**, não um método/processo de desenvolvimento; a IV é falsa porque a UML representa vários outros relacionamentos (dependência, generalização/herança, realização etc.).

#### 2002 — Q48 (Diagrama de Fluxo de Dados (DFD) / Análise Estruturada)

**Resposta: b)** [↩ voltar](#questão-48--diagrama-de-fluxo-de-dados-dfd--análise-estruturada)

> _Observação:_ o **nível 0** do DFD corresponde ao **Diagrama de Contexto**, e o processo é um transformador de informação **dentro** do sistema (por isso as alternativas que dizem que o processo está "fora do sistema" estão erradas).

#### 2002 — Q50 (Métricas de Software)

**Resposta: a)** Todas as alternativas. [↩ voltar](#questão-50--métricas-de-software)

### 2003

#### 2003 — Q52 (Modelo de desenvolvimento em Espiral (Boehm))

**Resposta: d)** as afirmações I, II e III estão corretas. [↩ voltar](#questão-52--modelo-de-desenvolvimento-em-espiral-boehm)

#### 2003 — Q53 (Engenharia reversa, manutenibilidade e CMM)

**Resposta: e)** engenharia reversa, manutenibilidade, Capability Maturity Model (CMM). [↩ voltar](#questão-53--engenharia-reversa-manutenibilidade-e-cmm)

#### 2003 — Q54 (Acoplamento)

**Resposta: e)** acoplamento. [↩ voltar](#questão-54--acoplamento)

#### 2003 — Q55 (Teste de software (afirmação incorreta))

**Resposta: d)** A atividade de teste é o processo de executar um programa com a intenção de demonstrar a ausência de erros. [↩ voltar](#questão-55--teste-de-software-afirmação-incorreta)

> _Observação:_ é incorreta porque o teste busca revelar a **presença** de erros, não demonstrar sua ausência.

#### 2003 — Q56 (Ciclo de vida em cascata (waterfall))

**Resposta: b)** a abordagem sistemática para realização das atividades do desenvolvimento de software de modo que elas seguem um fluxo sequencial. [↩ voltar](#questão-56--ciclo-de-vida-em-cascata-waterfall)

### 2004

#### 2004 — Q46 (Processos de software (waterfall e incremental))

**Resposta: c)** apenas a I e a III estão corretas. [↩ voltar](#questão-46--processos-de-software-waterfall-e-incremental)

> _Observação:_ a afirmação II descreve erroneamente o waterfall com características do modelo incremental.

#### 2004 — Q47 (Diagramas que NÃO pertencem à UML)

**Resposta: d)** Diagramas Entidade-Relacionamento (entity-relationship diagrams). [↩ voltar](#questão-47--diagramas-que-não-pertencem-à-uml)

#### 2004 — Q48 (Diagramas UML (casos de uso, estado, atividade, sequência))

**Resposta: d)** as afirmações I, II e III estão corretas. [↩ voltar](#questão-48--diagramas-uml-casos-de-uso-estado-atividade-sequência)

#### 2004 — Q49 (Pontos por Função, CMM e Engenharia Reversa)

**Resposta: e)** as afirmações I, II e III estão corretas. [↩ voltar](#questão-49--pontos-por-função-cmm-e-engenharia-reversa)

#### 2004 — Q50 (Padrões de Projeto (GoF))

**Resposta: c)** apenas a I e a III estão corretas. [↩ voltar](#questão-50--padrões-de-projeto-gof)

> _Observação:_ a afirmação II está errada — os padrões GoF são **23** e se dividem em **três** categorias (criação, estruturais e comportamentais).

#### 2004 — Q51 (Desenvolvimento Ágil e XP)

**Resposta: a)** apenas a I e a II estão corretas. [↩ voltar](#questão-51--desenvolvimento-ágil-e-xp)

> _Observação:_ a afirmação III está errada — o XP **não abole** testes nem padrões de codificação; ao contrário, os enfatiza.

### 2005

#### 2005 — Q47 (Engenharia de requisitos e casos de uso (FURPS+, UML))

**Resposta: d)** As afirmações (I), (II) e (III) estão corretas. [↩ voltar](#questão-47--engenharia-de-requisitos-e-casos-de-uso-furps-uml)

#### 2005 — Q48 (Artefatos da disciplina de Requisitos (Processo Unificado))

**Resposta: c)** Modelo do Domínio. [↩ voltar](#questão-48--artefatos-da-disciplina-de-requisitos-processo-unificado)

#### 2005 — Q49 (Validação de software)

**Resposta: b)** Somente a afirmação (III). [↩ voltar](#questão-49--validação-de-software)

> _Observação:_ validação responde "estamos construindo o produto certo?"; a afirmação I descreve **verificação**.

#### 2005 — Q50 (Diagrama de classes e modelos UML)

**Resposta: e)** Afirmações (I), (II) e (III). [↩ voltar](#questão-50--diagrama-de-classes-e-modelos-uml)

#### 2005 — Q51 (Início da atividade de teste)

**Resposta: c)** inicial de desenvolvimento. [↩ voltar](#questão-51--início-da-atividade-de-teste)

### 2006

#### 2006 — Q39 (Associações em POO (multiplicidade, ordenação, papéis))

**Resposta: c)** Apenas a afirmação I é verdadeira. [↩ voltar](#questão-39--associações-em-poo-multiplicidade-ordenação-papéis)

#### 2006 — Q40 (Associação um-para-muitos (UML))

**Resposta: a)** Votar (Presidente, Eleitor). [↩ voltar](#questão-40--associação-um-para-muitos-uml)

#### 2006 — Q52 (Diagrama de atividades (UML))

**Resposta: d)** Diagrama de atividades. [↩ voltar](#questão-52--diagrama-de-atividades-uml)

#### 2006 — Q53 (Testes de software (afirmação falsa))

**Resposta: c)** As atividades de teste começam após o término da fase de codificação. [↩ voltar](#questão-53--testes-de-software-afirmação-falsa)

> _Observação:_ é falsa porque o planejamento e o projeto dos testes começam já nas fases iniciais do desenvolvimento.

#### 2006 — Q54 (Pontos de função)

**Resposta: a)** Entradas e saídas externas, interações com usuários, interfaces externas, e arquivos utilizados pelo sistema. [↩ voltar](#questão-54--pontos-de-função)

#### 2006 — Q55 (Setores do desenvolvimento em espiral)

**Resposta: e)** Definição de objetivos, avaliação e redução dos riscos, desenvolvimento e validação, e planejamento. [↩ voltar](#questão-55--setores-do-desenvolvimento-em-espiral)

#### 2006 — Q56 (Teste de valores-limite)

**Resposta: b)** (101, 20, 5), (1, 0, 0), (30, 1, -1). [↩ voltar](#questão-56--teste-de-valores-limite)

#### 2006 — Q57 (Teste do critério de todos os ramos)

**Resposta: d)** {(12, 9), (0, 2), (4, 0)}. [↩ voltar](#questão-57--teste-do-critério-de-todos-os-ramos)

### 2007

#### 2007 — Q29 (Conceitos de orientação a objetos (encapsulamento, polimorfismo, herança))

**Resposta: a)** apenas a afirmativa IV está correta. [↩ voltar](#questão-29--conceitos-de-orientação-a-objetos-encapsulamento-polimorfismo-herança)

> _Observação:_ as definições de encapsulamento, polimorfismo e herança em I, II e III estão trocadas entre si.

#### 2007 — Q36 (Agregação (modelagem OO))

**Resposta: c)** apenas a afirmativa I é verdadeira. [↩ voltar](#questão-36--agregação-modelagem-oo)

#### 2007 — Q37 (Multiplicidade um-para-muitos (UML))

**Resposta: d)** Votar (Prefeito, Eleitor). [↩ voltar](#questão-37--multiplicidade-um-para-muitos-uml)

#### 2007 — Q52 (Diagramas da UML 2.0)

**Resposta: a)** são verdadeiras todas as afirmativas. [↩ voltar](#questão-52--diagramas-da-uml-20)

#### 2007 — Q53 (Diagrama de Casos de Uso (include/extends))

**Resposta: e)** somente as afirmativas I, II e III são verdadeiras. [↩ voltar](#questão-53--diagrama-de-casos-de-uso-includeextends)

#### 2007 — Q54 (Qualidade de software (MPS.BR, CMMI, rastreabilidade))

**Resposta: d)** Somente as afirmativas II e IV são verdadeiras. [↩ voltar](#questão-54--qualidade-de-software-mpsbr-cmmi-rastreabilidade)

#### 2007 — Q55 (Documento de projeto de software)

**Resposta: b)** Objetivo, prioridades gerais, visão geral do projeto, principais características do projeto e detalhes do projeto. [↩ voltar](#questão-55--documento-de-projeto-de-software)

### 2008

#### 2008 — Q5 (Métodos ágeis, UML, padrões de projeto e requisitos (assertivas INCORRETAS))

**Resposta: b)** apenas as afirmativas I e II (estão incorretas). [↩ voltar](#questão-5--métodos-ágeis-uml-padrões-de-projeto-e-requisitos-assertivas-incorretas)

> _Observação:_ RUP e Prototipação não são métodos ágeis; na UML2 não existe "diagrama de contexto" padrão.

#### 2008 — Q6 (Processos, gerência de projeto, teste e manutenção (assertivas CORRETAS))

**Resposta: d)** apenas as afirmativas II e III. [↩ voltar](#questão-6--processos-gerência-de-projeto-teste-e-manutenção-assertivas-corretas)

#### 2008 — Q20 (Conceitos de OO (assertivas INCORRETAS))

**Resposta: e)** apenas as afirmativas I e II estão incorretas. [↩ voltar](#questão-20--conceitos-de-oo-assertivas-incorretas)

> _Observação:_ ocultar dados é **encapsulamento**; reimplementar método herdado é **sobrescrita/sobreposição** (não sobrecarga).

#### 2008 — Q39 (Associações reflexivas (modelagem OO))

**Resposta: c)** apenas a afirmativa I é verdadeira. [↩ voltar](#questão-39--associações-reflexivas-modelagem-oo)

#### 2008 — Q40 (Multiplicidade de associação (UML))

**Resposta: a)** 1:1. [↩ voltar](#questão-40--multiplicidade-de-associação-uml)

#### 2008 — Q41 (Visibilidade de membros de classe (modelagem OO))

**Resposta: b)** Somente privado. [↩ voltar](#questão-41--visibilidade-de-membros-de-classe-modelagem-oo)

### 2009

#### 2009 — Q51 (Teste de software (casos de teste e grafo de fluxo))

**Resposta: a)** Apenas a afirmativa I é verdadeira. [↩ voltar](#questão-51--teste-de-software-casos-de-teste-e-grafo-de-fluxo)

#### 2009 — Q52 (Modelos prescritivos de processo (prototipação, RAD, Processo Unificado))

**Resposta: e)** Todas as afirmativas são verdadeiras. [↩ voltar](#questão-52--modelos-prescritivos-de-processo-prototipação-rad-processo-unificado)

#### 2009 — Q53 (Requisitos funcionais e não-funcionais)

**Resposta: b)** Somente as afirmativas II e III são verdadeiras. [↩ voltar](#questão-53--requisitos-funcionais-e-não-funcionais)

#### 2009 — Q65 (Diagrama de Casos de Uso (interpretação))

**Resposta: a)** O Ator 1 pode participar do Caso de Uso B. (afirmativa FALSA) [↩ voltar](#questão-65--diagrama-de-casos-de-uso-interpretação)

#### 2009 — Q66 (Diagrama de Classes (associações e multiplicidade))

**Resposta: e)** Todo Departamento tem ao menos um Funcionário. (afirmativa FALSA) [↩ voltar](#questão-66--diagrama-de-classes-associações-e-multiplicidade)

### 2010

#### 2010 — Q62 (Engenharia de Requisitos)

**Resposta: d)** Somente as afirmativas I, II e IV são corretas. [↩ voltar](#questão-62--engenharia-de-requisitos)

#### 2010 — Q63 (Relacionamentos na UML (dependência, generalização, associação))

**Resposta: c)** I-B; II-C; III-A. [↩ voltar](#questão-63--relacionamentos-na-uml-dependência-generalização-associação)

#### 2010 — Q67 (Ciclo de vida de desenvolvimento de software)

**Resposta: e)** Somente as afirmativas II, III e IV são corretas. [↩ voltar](#questão-67--ciclo-de-vida-de-desenvolvimento-de-software)

> _Observação:_ a afirmativa I descreve, na verdade, o modelo de prototipação/incremental, não o cascata.

### 2011

#### 2011 — Q57 (Diagramas UML)

**Resposta: d)** O diagrama de casos de uso apresenta as funcionalidades externamente observáveis do sistema e os atores que interagem com ele. [↩ voltar](#questão-57--diagramas-uml)

> _Observação:_ o diagrama de componentes é **estrutural** (não comportamental); o modelo de domínio não inclui operações nem restrições tecnológicas.

#### 2011 — Q60 (Verificação, validação e testes)

**Resposta: b)** Somente as afirmativas I e III são corretas. [↩ voltar](#questão-60--verificação-validação-e-testes)

> _Observação:_ a afirmativa IV descreve teste de **caixa-branca** (caminho básico), não caixa-preta.

### 2012

#### 2012 — Q52 (Teste estrutural (fluxo de dados: todas-definições e todos-usos))

**Resposta: b)** 3 e 12. [↩ voltar](#questão-52--teste-estrutural-fluxo-de-dados-todas-definições-e-todos-usos)

#### 2012 — Q54 (Técnicas e critérios de teste de software)

**Resposta: d)** I-D, II-B, III-A, IV-C. [↩ voltar](#questão-54--técnicas-e-critérios-de-teste-de-software)

### 2013

#### 2013 — Q52 (Desenvolvimento rápido/incremental de software)

**Resposta: e)** Somente as afirmativas II, III e IV são corretas. [↩ voltar](#questão-52--desenvolvimento-rápidoincremental-de-software)

> _Observação:_ a afirmativa I contradiz o desenvolvimento ágil/incremental, que não exige requisitos completos de antemão.

#### 2013 — Q54 (Técnicas de teste (caixa-preta e caixa-branca))

**Resposta: a)** Somente as afirmativas I e II são corretas. [↩ voltar](#questão-54--técnicas-de-teste-caixa-preta-e-caixa-branca)

### 2014

#### 2014 — Q53 (Níveis e tipos de teste de software)

**Resposta: c)** Os testes de integração objetivam verificar se as unidades implementadas funcionam em conjunto com as unidades implementadas em iterações anteriores. [↩ voltar](#questão-53--níveis-e-tipos-de-teste-de-software)

#### 2014 — Q56 (Requisitos de software)

**Resposta: d)** Somente as afirmativas I, II e III são corretas. [↩ voltar](#questão-56--requisitos-de-software)

> _Observação:_ resposta da banca; a afirmativa III é conceitualmente discutível (ver [conflitos](#conflitos-e-observações-de-verificação)).

### 2015

#### 2015 — Q38 (Diagrama de classes UML (agregação e navegabilidade))

**Resposta: d)** a cardinalidade das duas relações gera atributos listas nas classes correspondentes. [↩ voltar](#questão-38--diagrama-de-classes-uml-agregação-e-navegabilidade)

### 2016

#### 2016 — Q31 (Diagrama de classes UML (polimorfismo))

**Resposta: b)** O método "solicita_compra()" das classes "Peça" e "Veículo". [↩ voltar](#questão-31--diagrama-de-classes-uml-polimorfismo)

#### 2016 — Q33 (Padrão de projeto Singleton)

**Resposta: b)** É instanciado através da chamada de um método público e estático. [↩ voltar](#questão-33--padrão-de-projeto-singleton)

#### 2016 — Q53 (Teste de software (análise de valor limite))

**Resposta: a)** Classe 1: 0 e 1; Classe 2: 2 e 4; Classe 3: 5 e 6. [↩ voltar](#questão-53--teste-de-software-análise-de-valor-limite)

#### 2016 — Q56 (Valores da metodologia XP (ágil))

**Resposta: a)** Comunicação, simplicidade, feedback, coragem e respeito. [↩ voltar](#questão-56--valores-da-metodologia-xp-ágil)

#### 2016 — Q70 (Consistência entre diagramas UML)

**Resposta: a)** Existe uma inconsistência entre os diagramas de classe e sequência. [↩ voltar](#questão-70--consistência-entre-diagramas-uml)

### 2017

#### 2017 — Q28 (Diagrama de classes UML (polimorfismo))

**Resposta: c)** O método "ImprimeNome" das classes "Artefato" e "Livro". [↩ voltar](#questão-28--diagrama-de-classes-uml-polimorfismo)

#### 2017 — Q53 (Gerência de configuração)

**Resposta: d)** Planejamento – mudanças – releases – Construção. [↩ voltar](#questão-53--gerência-de-configuração)

#### 2017 — Q56 (Diagramas UML (implantação, componentes, sequência, pacotes))

**Resposta: c)** Implantação – Componentes – Sequência – Pacotes. [↩ voltar](#questão-56--diagramas-uml-implantação-componentes-sequência-pacotes)

#### 2017 — Q70 (Requisitos não funcionais)

**Resposta: d)** Implementação – Portabilidade – Interoperabilidade. [↩ voltar](#questão-70--requisitos-não-funcionais)

### 2018

#### 2018 — Q28 (Diagrama de classes UML (polimorfismo))

**Resposta: d)** O relacionamento entre "Artefato" e "Veículo" se relaciona diretamente com polimorfismo. [↩ voltar](#questão-28--diagrama-de-classes-uml-polimorfismo-1)

> _Observação:_ a herança (generalização) entre "Artefato" e "Veículo" é a que viabiliza o polimorfismo.

#### 2018 — Q53 (Gestão de riscos (gerência de projetos))

**Resposta: a)** V – F – V. [↩ voltar](#questão-53--gestão-de-riscos-gerência-de-projetos)

> _Observação:_ o plano de contingência atua quando o risco se concretiza (não reduz sua probabilidade), por isso a segunda é falsa.

#### 2018 — Q56 (Notação UML 2.0 (classes, comunicação, componentes))

**Resposta: d)** Apenas I e II. [↩ voltar](#questão-56--notação-uml-20-classes-comunicação-componentes)

> _Observação:_ a afirmativa III descreve o diagrama de **implantação**, não o de componentes.

#### 2018 — Q70 (Testes de sistema (recuperação, stress, implantação))

**Resposta: a)** recuperação – stress – de implantação. [↩ voltar](#questão-70--testes-de-sistema-recuperação-stress-implantação)

### 2019

#### 2019 — Q53 (Testes de regressão)

**Resposta: e)** F – F – V. [↩ voltar](#questão-53--testes-de-regressão)

> _Observação:_ resposta oficial da banca. É uma questão **discutível** — a 1ª assertiva é comumente considerada verdadeira (o que sugeriria a alternativa `c`). Ver [conflitos](#conflitos-e-observações-de-verificação).

#### 2019 — Q56 (Padrões arquiteturais de software (MVC, Broker))

**Resposta: d)** V – F – V. [↩ voltar](#questão-56--padrões-arquiteturais-de-software-mvc-broker)

#### 2019 — Q70 (Gerência de projetos de software)

**Resposta: d)** F – F – V. [↩ voltar](#questão-70--gerência-de-projetos-de-software)

### 2022

#### 2022 — Q27 (Diagrama de classes UML)

**Resposta: d)** Todas as classes devem implementar o método "float calculaPreço()" obrigatoriamente. [↩ voltar](#questão-27--diagrama-de-classes-uml)

#### 2022 — Q31 (Diagrama de classes UML (polimorfismo))

**Resposta: b)** O método "ImprimeNome" das classes "Artefato" e "Livro". [↩ voltar](#questão-31--diagrama-de-classes-uml-polimorfismo-1)

#### 2022 — Q53 (Manutenção de software)

**Resposta: b)** Apenas II. [↩ voltar](#questão-53--manutenção-de-software)

#### 2022 — Q56 (Requisitos não funcionais (Sommerville))

**Resposta: d)** Organizacional – Externo – Produto. [↩ voltar](#questão-56--requisitos-não-funcionais-sommerville)

#### 2022 — Q70 (Gestão da qualidade de software)

**Resposta: e)** Apenas II e III. [↩ voltar](#questão-70--gestão-da-qualidade-de-software)

### 2023

#### 2023 — Q34 (Diagrama de classes UML (associação/navegabilidade))

**Resposta: c)** A associação com navegabilidade de "Funcionario" para "Tarefa" gera um atributo "lista de objetos" da classe "Tarefa" na classe "Funcionario". [↩ voltar](#questão-34--diagrama-de-classes-uml-associaçãonavegabilidade)

#### 2023 — Q58 (Reúso em engenharia de software)

**Resposta: d)** Apenas I e II. [↩ voltar](#questão-58--reúso-em-engenharia-de-software)

#### 2023 — Q59 (Revisão técnica formal (RTF))

**Resposta: b)** Estender as discussões indefinidamente não é boa prática (a agenda deve ser respeitada). [↩ voltar](#questão-59--revisão-técnica-formal-rtf)

#### 2023 — Q60 (Requisitos não funcionais (usabilidade))

**Resposta: b)** Apenas II. [↩ voltar](#questão-60--requisitos-não-funcionais-usabilidade)

### 2024

#### 2024 — Q35 (Diagrama de classes UML (polimorfismo))

**Resposta: d)** Os métodos +print() das classes Ponto e Círculo. [↩ voltar](#questão-35--diagrama-de-classes-uml-polimorfismo)

#### 2024 — Q58 (Qualidade de software (Pressman))

**Resposta: a)** Aumentar a complexidade dos processos de negócios. [↩ voltar](#questão-58--qualidade-de-software-pressman)

#### 2024 — Q59 (Atividades fundamentais do processo de software (Sommerville))

**Resposta: d)** Especificação de software. [↩ voltar](#questão-59--atividades-fundamentais-do-processo-de-software-sommerville)

#### 2024 — Q60 (Gerenciamento de configuração de software (Pressman))

**Resposta: a)** Todas as assertivas estão corretas. [↩ voltar](#questão-60--gerenciamento-de-configuração-de-software-pressman)

---

## Conflitos e observações de verificação

Registro das divergências, ajustes e ressalvas encontrados ao cruzar as transcrições com os gabaritos oficiais:

1. **2019, Questão 53 (testes de regressão) — divergência corrigida.** A leitura conceitual sugeria a alternativa `c) V – F – V` (a 1ª assertiva sobre a composição da suíte de regressão é normalmente considerada verdadeira). O **gabarito oficial, porém, é `e) F – F – V`**. Mantida a resposta oficial (`e`); é uma questão de resposta contraintuitiva/discutível.

2. **2014, Questão 56 (requisitos de software) — resposta oficial discutível.** O gabarito marca `d) I, II e III`, o que implica considerar correta a assertiva III ("custo, cronograma e critérios de V&V devem ser excluídos das especificações"). Esse ponto é conceitualmente debatível, mas foi mantida a resposta oficial da banca.

3. **2025 — gabarito deixado de fora.** As respostas oficiais das questões de 2025 **não** foram incluídas neste arquivo, a pedido. As questões (35, 58, 59, 60) permanecem listadas apenas pelo enunciado e alternativas. (O arquivo `2025/gabarito_2025.pdf` existe, mas é uma imagem sem camada de texto.)

4. **2019, Questão 28 — anulada.** Marcada com `*` no gabarito oficial; a pontuação foi revertida a todos os candidatos. Mantida na listagem apenas como registro.

5. **Questões dependentes de figuras.** Várias questões de leitura de diagrama exigem a imagem do caderno original (não reproduzível em texto). O enunciado e as alternativas foram transcritos, mas a interpretação completa exige consultar o PDF. São elas: **2007** Q53; **2009** Q65 e Q66; **2015** Q38; **2016** Q31 e Q70; **2017** Q28; **2018** Q28; **2019** Q28; **2022** Q27 e Q31; **2023** Q34; **2024** Q35.

6. **Cadernos com seções separadas (2002–2003).** Nesses anos a prova era dividida em cadernos de *Matemática*, *Fundamentos* e *Tecnologia*. As questões de engenharia de software estão no caderno de **Tecnologia**; os demais foram verificados e não contêm questões no escopo.

7. **Demais anos conferidos.** Todas as outras respostas listadas (2002–2004, 2005–2018 e 2022–2024) foram confirmadas exatamente contra os respectivos gabaritos oficiais, sem divergência.
