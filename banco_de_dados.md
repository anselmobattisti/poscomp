# Questões de Banco de Dados — POSCOMP

> [← Voltar ao índice](README.md)

Este arquivo reúne as questões das provas do POSCOMP que têm relação com
**banco de dados**, extraídas dos cadernos desta pasta.

As provas completas, de todos os anos, podem ser obtidas no link https://github.com/amimaro/Provas-POSCOMP.

O corpo do documento traz apenas os **enunciados e as alternativas**, para que o
aluno possa resolvê-los antes de ver a solução. As **respostas comentadas** ficam
reunidas na seção [Gabarito comentado](#gabarito-comentado), ao final.

As respostas foram **conferidas contra o gabarito oficial** de cada ano. Casos
duvidosos, questões dependentes de figuras, decisões de escopo e demais ressalvas
estão registrados na seção [Conflitos e observações de verificação](#conflitos-e-observações-de-verificação) ao final.

**Escopo considerado:** modelo relacional, álgebra e cálculo relacional, SQL,
modelagem conceitual (modelo Entidade-Relacionamento) e mapeamento ER → relacional,
dependências funcionais e normalização, chaves e integridade, transações (ACID),
controle de concorrência, recuperação após falha, organização de arquivos e
indexação (árvores B/B+, hashing em disco), segurança de BD, transações
distribuídas e mineração de dados quando classificada pela banca como Banco de Dados.
Ficaram de fora: sistemas de arquivos do SO, estruturas de dados em memória
(tabelas hash etc.), UML/OO e demais áreas.

**Notação:** chaves primárias sublinhadas no original aparecem como <ins>sublinhado</ins>;
dentro de blocos de código (onde não há sublinhado), aparecem entre `[ ]`.

---

## 2002

> Caderno `2002/caderno_tecnologia_2002.pdf` (cadernos `caderno_fundamentos_2002.pdf` e `caderno_matematica_2002.pdf` também verificados, sem questões de BD). Gabarito: `2002/gabarito_2002.pdf`.

### Questão 41 — Restrição de integridade referencial (chave estrangeira)

Supondo a Relação PROJ (PNO, Nome, Orçam), com chave primária PNO e a Relação DSG (ENO, PNO, Dur, Resp), com chave primária {ENO, PNO} e chave estrangeira PNO em relação a PROJ, a asserção abaixo NÃO expressa:

`∀g ∈ DSG, ∃j ∈ PROJ : g.PNO = j.PNO`

- a) Uma restrição que define um estado consistente do banco de dados.
- b) Uma restrição a ser verificada na inserção de tuplas em DSG.
- c) Uma restrição de integridade de chave primária em PROJ.
- d) Uma restrição de integridade de chave estrangeira em DSG.
- e) Uma restrição a ser verificada na atualização de tuplas em DSG.

➡️ **[Ver resposta](#2002--q41-restrição-de-integridade-referencial)**

---

### Questão 42 — Normalização (conceitos)

Dentre as definições a seguir, ligadas ao conceito de normalização do modelo relacional, qual delas é INCORRETA?

- a) As formas normais se baseiam em certas estruturas de dependências.
- b) A primeira forma normal estabelece que os atributos da relação contêm apenas valores atômicos.
- c) A normalização é um processo passo a passo reversível de substituição de uma dada coleção de relações por sucessivas coleções de relações as quais possuem uma estrutura progressivamente mais simples e mais regular.
- d) As relações que obedecem à primeira forma normal não apresentam anomalias.
- e) O objetivo da normalização é eliminar várias anomalias (ou aspectos indesejáveis) de uma relação.

➡️ **[Ver resposta](#2002--q42-normalização)**

---

### Questão 43 — Visões no modelo relacional

Dentre as definições a seguir, ligadas ao conceito de visões do modelo relacional, qual delas é INCORRETA?

- a) Programas aplicativos do banco de dados podem ser executados sobre visões de relações da base de dados.
- b) Uma visão relacional é uma relação virtual que nunca é materializada.
- c) Uma visão relacional é uma relação virtual, derivada de relações base a partir da especificação de operações da álgebra relacional.
- d) Uma visão é útil por representar uma percepção particular do banco de dados, compartilhado por muitos aplicativos.
- e) O gerenciamento de visões envolve a conversão da consulta do usuário sobre as visões para a consulta sobre as relações base.

➡️ **[Ver resposta](#2002--q43-visões)**

---

### Questão 44 — Equivalência entre SQL e álgebra relacional

Supondo a Relação PROJ (PNO, Orçam), com chave primária PNO, a Relação EMP (ENO, ENome, Cargo) com chave primária ENO, e a Relação DSG (ENO, PNO, Dur, Resp), com chave primária {ENO, PNO}, chave estrangeira PNO em relação a PROJ e chave estrangeira ENO em relação a EMP. Qual das expressões da álgebra relacional abaixo NÃO corresponde à seguinte consulta SQL:

```sql
SELECT ENome
FROM EMP, PROJ, DSG
WHERE EMP.ENO = DSG.ENO
      AND PROJ.PNO = DSG.PNO
      AND Dur > 36
```

(Na notação abaixo, `⋈_X` indica junção pelo atributo X.)

- a) `π ENome (PROJ ⋈_PNO (EMP ⋈_ENO σ Dur>36 (DSG)))`
- b) `π ENome (PROJ ⋈_PNO ((π ENome,ENO (EMP)) ⋈_ENO (σ Dur>36 (DSG))))`
- c) `π ENome (PROJ ⋈_PNO (σ Dur>36 (EMP ⋈_ENO (DSG))))`
- d) `π ENome (σ Dur>36 ((π PNO (PROJ)) ⋈_PNO (EMP ⋈_ENO DSG)))`
- e) `π ENome (PROJ ⋈_PNO (EMP ⋈_ENO σ Dur>36 (π Dur (DSG))))`

➡️ **[Ver resposta](#2002--q44-sql--álgebra-relacional)**

---

### Questão 45 — Modelo relacional × modelo de objetos

Dentre as características do modelo relacional e do modelo de objetos em bancos de dados, qual afirmação é INCORRETA?

- a) O relacionamento de herança é diretamente representado no modelo relacional.
- b) O relacionamento binário N x M é representado de modo semelhante nos dois modelos.
- c) O modelo de objetos possui mais recursos estruturais para a representação de dados que o relacional.
- d) O modelo de objetos provê uma representação bem próxima de linguagens de programação.
- e) O modelo de objetos é mais adequado para a representação de tipos abstratos de dados.

➡️ **[Ver resposta](#2002--q45-modelo-relacional--modelo-de-objetos)**

---

### Questão 57 — Bloqueio em duas fases (2PL)

Sistemas de processamento de transações, tais como sistemas de reservas aéreas, devem prover um mecanismo que garanta que cada transação não é afetada por outras transações que possam estar ocorrendo ao mesmo tempo. Transações de duas fases obedecem a um protocolo que garante essa atomicidade. Em transações de duas fases:

- a) Todas as operações de leitura ocorrem antes da primeira operação de escrita.
- b) Todas as ações de travamento (lock) ocorrem antes da primeira ação de destravamento.
- c) Uma trava compartilhada sobre um objeto deve ser obtida antes de uma trava exclusiva sobre o objeto ser obtida.
- d) Qualquer objeto correntemente travado deve ser destravado antes que outro objeto possa ser travado.
- e) Verifica-se a disponibilidade de todas as travas antes de executar qualquer ação de travamento.

➡️ **[Ver resposta](#2002--q57-bloqueio-em-duas-fases)**

---

## 2003

> Caderno `2003/caderno_tecnologia_2003.pdf` (cadernos `caderno_fundamentos_2003.pdf` e `caderno_matematica_2003.pdf` também verificados, sem questões de BD). Gabarito: `2003/gabarito_2003.pdf`.

### Questão 41 — Álgebra relacional (junção externa)

Considere as seguintes tabelas em uma base de dados relacional:

```
Departamento (CodDepto, NomeDepto)
Empregado (CodEmp, NomeEmp, CodDepto)
```

Deseja-se obter uma tabela na qual cada linha é a concatenação de uma linha da tabela Departamento com uma linha da tabela de Empregado. Caso um departamento não possua empregados, sua linha no resultado deve conter vazio (NULL) nos campos referentes ao empregado. A operação de álgebra relacional que deve ser aplicada para combinar estas duas tabelas é:

- a) Divisão
- b) Junção interna
- c) Junção externa
- d) União
- e) Projeção

➡️ **[Ver resposta](#2003--q41-junção-externa)**

---

### Questão 42 — Integridade referencial (ON DELETE/ON UPDATE RESTRICT)

Considere as seguintes tabelas em uma base de dados relacional (chaves primárias sublinhadas — aqui indicadas entre `[ ]`):

```
Departamento ([CodDepto], NomeDepto)
Empregado ([CodEmp], NomeEmp, CodDepto)
```

Considere as seguintes restrições de integridade sobre esta base de dados relacional:

- Empregado.CodDepto é sempre diferente de NULL
- Empregado.CodDepto é chave estrangeira da tabela Departamento com cláusulas ON DELETE RESTRICT e ON UPDATE RESTRICT

Qual das seguintes validações não é especificada por estas restrições de integridade:

- a) Sempre que uma nova linha for inserida em Empregado, deve ser garantido que o valor de Empregado.CodDepto aparece na coluna Departamento.CodDepto.
- b) Sempre que uma linha for excluída de Departamento, deve ser garantido que o valor de Departamento.CodDepto não aparece na coluna Empregado.CodDepto.
- c) Sempre que o valor de Empregado.CodDepto for alterado, deve ser garantido que o novo valor de Empregado.CodDepto aparece em Departamento.CodDepto.
- d) Sempre que o valor de Departamento.CodDepto for alterado, deve ser garantido que não há uma linha com o antigo valor de Departamento.CodDepto na coluna Empregado.CodDepto
- e) Sempre que uma nova linha for inserida em Departamento, deve ser garantido que o valor de Departamento.CodDepto aparece na coluna Empregado.CodDepto

➡️ **[Ver resposta](#2003--q42-integridade-referencial)**

---

### Questão 43 — Dependências funcionais e formas normais

Considere a seguinte tabela em uma base de dados relacional (chave primária sublinhada — aqui indicada entre `[ ]`):

```
Tabela1([CodAluno, CodDisciplina, AnoSemestre], NomeAluno, NomeDisciplina,
        CodNota, DescricaoNota)
```

Considere as seguintes dependências funcionais:

- CodAluno → NomeAluno
- CodDisciplina → NomeDisciplina
- (CodAluno, CodDisciplina, AnoSemestre) → CodNota
- (CodAluno, CodDisciplina, AnoSemestre) → DescricaoNota
- CodNota → DescricaoNota

Considerando as formas normais, qual das afirmativas abaixo se aplica:

- a) A tabela encontra-se na primeira forma normal, mas não na segunda forma normal.
- b) A tabela encontra-se na segunda forma normal, mas não na terceira forma normal.
- c) A tabela encontra-se na terceira forma normal, mas não na quarta forma normal.
- d) A tabela não está na primeira forma normal.
- e) A tabela está na quarta forma normal.

➡️ **[Ver resposta](#2003--q43-formas-normais)**

---

### Questão 44 — SQL com GROUP BY e HAVING

Considere as seguintes tabelas em uma base de dados relacional:

```
Departamento (CodDepto, NomeDepto)
Empregado (CodEmp, NomeEmp, CodDepto, Salario)
```

Considere a seguinte consulta escrita em SQL:

```sql
SELECT D.CodDepto, NomeDepto, SUM(E.Salario)
FROM Departamento D, Empregado E
WHERE D.CodDepto = E.CodDepto
GROUP BY D.CodDepto, NomeDepto
HAVING COUNT(*) > 2 AND AVG(E.Salario) > 40
```

A consulta acima obtém o seguinte resultado:

- a) Para cada empregado que tem mais que dois departamentos, ambos com média salarial maior que 40, obter o código de departamento, seguido do nome do departamento, seguido da soma dos salários dos empregados do departamento.
- b) Para cada departamento que tem mais que dois empregados e cuja média salarial é maior que 40, obter o código de departamento, seguido do nome do departamento, seguido da soma dos salários dos empregados do departamento.
- c) Para cada departamento que tem mais que dois empregados e cuja média salarial, considerando todos empregados do departamento, exceto os dois primeiros, é maior que 40, obter o código de departamento, seguido do nome do departamento, seguido da soma dos salários dos empregados do departamento.
- d) A consulta não retorna nada pois está incorreta.
- e) Para cada departamento que tem mais que dois empregados e cuja média salarial é maior que 40 obter um grupo de linhas que contém, para cada empregado do departamento, o código de seu departamento, seguido do nome de seu departamento, seguido da soma dos salários dos empregados do departamento.

➡️ **[Ver resposta](#2003--q44-group-byhaving)**

---

### Questão 45 — Índice em árvore B sobre chave composta

Considere a seguinte tabela para uma base de dados relacional:

```
Empregado (CodEmp, NomeEmp, CodDepto)
```

Considere que esta tabela tem um índice na forma de uma árvore B sobre as colunas (CodEmp, CodDepto), nesta ordem. Quanto a este índice, considere as seguintes afirmativas:

- **1)** Este índice pode ser usado pelo SGBD relacional para acelerar uma consulta na qual são fornecidos os valores de CodEmp e CodDepto.
- **2)** Este índice pode ser usado pelo SGBD relacional para acelerar uma consulta na qual é fornecido um valor de CodEmp.
- **3)** Este índice não é adequado para ser usado pelo SGBD relacional para acelerar uma consulta na qual é fornecido um valor de CodDepto.
- **4)** O algoritmo que faz inserções e remoções de entradas do índice tem por objetivo garantir que o índice fique organizado de tal forma que o acesso a cada nodo da árvore implique em número de acessos semelhantes.
- **5)** O índice por árvore-B não é adequado para tabelas que sofrem grande número de inclusões e exclusões, pois exige reorganizações freqüentes.

Quanto a estas afirmativas pode se dizer que:

- a) Nenhuma das afirmativas está correta
- b) Apenas as afirmativas 1), 2), 3) e 4) estão corretas
- c) Todas afirmativas estão corretas
- d) Apenas as afirmativas 1), 2) e 4) estão corretas
- e) Apenas as afirmativas 1), 2) e 5) estão corretas

➡️ **[Ver resposta](#2003--q45-índice-árvore-b-composto)**

---

## 2004

> Caderno `2004/caderno_2004.pdf`. Gabarito: `2004/gabarito_2004.pdf`.

### Questão 41 — SQL: departamentos sem empregados (EXCEPT)

Considere as seguintes tabelas em uma base de dados relacional, contendo informações sobre empregados, departamentos e a vinculação entre eles:

```
Departamento (CodDepto, NomeDepto)
Empregado (CodEmp, NomeEmp, CodDepto)
```

Deseja-se obter os nomes dos departamentos (NomeDepto) que não estão vinculados a nenhum Empregado. Para obter este resultado a consulta correta em SQL/2 é a seguinte:

- a)
  ```sql
  SELECT NomeDepto
  FROM Departamento D, Empregado E
  WHERE D.CodDepto=E.CodDepto AND
        E.CodEmp IS NULL
  ```
- b)
  ```sql
  SELECT NomeDepto
  FROM Departamento D
  WHERE EXISTS
     (SELECT *
      FROM Empregado E
      WHERE CodDepto=D.CodDepto)
  ```
- c)
  ```sql
  (SELECT NomeDepto
   FROM Departamento D)
  EXCEPT
  (SELECT NomeDepto
   FROM Departamento D, Empregado E
   WHERE D.CodDepto=E.CodDepto)
  ```
- d)
  ```sql
  SELECT NomeDepto
  FROM Departamento D, Empregado E
  WHERE D.CodDepto<>E.CodDepto
  ```
- e)
  ```sql
  SELECT NomeDepto
  FROM Departamento D
  WHERE CodDepto IN
     (SELECT CodDepto
      FROM Empregado E)
  ```

➡️ **[Ver resposta](#2004--q41-departamentos-sem-empregados)**

---

### Questão 42 — Mapeamento ER → relacional (auto-relacionamento n:n)

Considere um modelo entidade-relacionamento de uma indústria. Este modelo representa peças com suas propriedades, bem como a composição de peças (peças podem ser usadas na composição de outras peças). Este modelo entidade-relacionamento contém:

- Uma entidade Peça, com atributos código e nome e peso.
- Um auto-relacionamento de Peça, chamado Composição. Neste auto-relacionamento uma peça tem papel de componente e outra peça papel de composto. O auto-relacionamento tem cardinalidade n:n e tem um atributo *quantidade*, que informa quantas unidades da peça componente são usadas na peça composto.

Uma base de dados relacional que implementa corretamente este modelo entidade-relacionamento e está na terceira forma normal é (chaves primárias estão sublinhadas — aqui indicadas entre `[ ]`):

- a)
  ```
  Peca ([CodPeca], NomePeca, PesoPeca)
  Composicao([CodPecaComposto, CodPecaComponente], Quantidade)
     Composição.CodPecaComposto referencia Peca
     Composição.CodPecaComponente referencia Peca
  ```
- b)
  ```
  Peca ([CodPeca], NomePeca, PesoPeca, CodPecaComposto, Quantidade)
     Peca.CodPecaComposto referencia Peca
  ```
- c)
  ```
  Peca ([CodPeca], NomePeca, PesoPeca)
  Composicao([CodPecaComposto], CodPecaComponente, Quantidade)
     Composição.CodPecaComposto referencia Peca
     Composição.CodPecaComponente referencia Peca
  ```
- d)
  ```
  Peca ([CodPeca], NomePeca, PesoPeca, CodPecaComposto, CodPecaComponente, Quantidade)
     Peca.CodPecaComposto referencia Peca
     Peca.CodPecaComponente referencia Peca
  ```
- e)
  ```
  Composto ([CodPeca], NomePeca, PesoPeca)
  Componente ([CodPeca], NomePeca, PesoPeca, CodPecaComposto, Quantiade)
     Componente.CodPecaComposto referencia Composto
  ```

➡️ **[Ver resposta](#2004--q42-er--relacional-auto-relacionamento-nn)**

---

### Questão 43 — Álgebra relacional (junção interna)

Na álgebra relacional, a operação de junção interna entre duas tabelas A e B e com critério de junção C tem a função de:

- a) Concatenar cada linha da tabela A com cada linha da tabela B sempre que o critério de junção C for verdadeiro. Linhas de A e B para as quais o critério de junção não é verdadeiro não aparecem no resultado.
- b) Concatenar cada linha da tabela A com cada linha da tabela B sempre que o critério de junção C for verdadeiro. Caso para uma linha de A não exista nenhuma linha em B que torne o critério verdadeiro, a linha de A aparece no resultado concatenada com campos vazios (NULL).
- c) Concatenar cada linha da tabela A com cada linha da tabela B sempre que o critério de junção C for verdadeiro. Caso para uma linha de B não exista nenhuma linha em A que torne o critério verdadeiro, a linha de A aparece no resultado concatenada com campos vazios (NULL).
- d) Concatenar cada linha da tabela A com cada linha da tabela B.
- e) Concatenar a tabela A com a tabela B, isto é, formar uma tabela formada por linhas que aparecem em A ou B.

➡️ **[Ver resposta](#2004--q43-junção-interna)**

---

### Questão 44 — SQL: WHERE × HAVING com agregação

Considere as seguintes tabelas em uma base de dados relacional, contendo informações sobre empregados, departamentos e a vinculação entre eles:

```
Departamento (CodDepto, NomeDepto)
Empregado (CodEmp, NomeEmp, CodDepto, SalarioEmp)
```

Considere a seguinte consulta sobre esta base de dados:

```sql
SELECT D.CodDepto, AVG(SalarioEmp)
FROM Departamento D,
     Empregado E
WHERE E.CodDepto=D.CodDepto AND
      E.SalarioEmp > 300
GROUP BY D.CodDepto
HAVING COUNT(*) > 20
```

Esta consulta SQL tem o seguinte resultado:

- a) Para departamentos com mais que 20 empregados que tenham salário maior que 300, obter o código do departamento e a média salarial dos empregados do departamento.
- b) Para departamentos que tem mais que 20 empregados nos quais todos empregados tem salário maior que 300, obter o código do departamento e a média salarial dos empregados que ganham mais que 300.
- c) Para departamentos que tem mais que 20 empregados nos quais todos empregados tem salário maior que 300, obter o código do departamento e a média salarial dos empregados do departamento.
- d) Para departamentos que tem mais que 20 empregados, obter o código do departamento e a média salarial dos empregados que ganham mais que 300.
- e) Para departamentos com mais que 20 empregados que tenham salário maior que 300, obter o código do departamento e a média salarial dos empregados do departamento que ganham mais que 300.

➡️ **[Ver resposta](#2004--q44-where--having)**

---

### Questão 45 — Transações: propriedades ACID (isolamento e durabilidade)

Transações em SGBD relacionais normalmente preenchem os requisitos ACID (atomicidade, consistência, isolamento e durabilidade). Considere as seguintes afirmações:

- **I)** Isolamento significa que o efeito das operações de alteração efetuadas por uma transação T não são vistas por outras transações, até que a transação T encerre.
- **II)** Isolamento significa que os dados protegidos para alteração por uma transação não podem ser protegidos para alteração por outra transação.
- **III)** Durabilidade significa que o efeito de uma operação (INSERT, DELETE ou UPDATE) sobre a base de dados não pode ser desfeito.
- **IV)** Durabilidade significa que o efeito das operações de alteração executadas por uma transação não pode ser desfeito, após do final bem sucedido (COMMIT) da transação.

Quanto a estas afirmativas vale que:

- a) Somente as afirmativas I) e III) são corretas.
- b) Somente as afirmativas I) e IV) são corretas.
- c) Somente as afirmativas II) e III) são corretas.
- d) Somente as afirmativas II) e IV) são corretas.
- e) Somente a afirmativa I) é correta.

➡️ **[Ver resposta](#2004--q45-acid)**

---

## 2005

> Caderno `2005/caderno_2005.pdf`. Gabarito: `2005/gabarito_2005.pdf`.

### Questão 27 — Árvore B de ordem n (propriedades)

Dadas as seguintes características para uma Árvore B de ordem n:

- **(I)** Toda página contém no máximo 2n itens (chaves).
- **(II)** Toda página, exceto a página raiz, contém no mínimo n itens.
- **(III)** Toda página ou é uma página folha, ou tem m + 1 descendentes, onde m é o número de chaves.
- **(IV)** Todas as páginas folhas aparecem no mesmo nível.

Qual das seguintes opções é verdadeira:

- a) As características (I), (II), (III) e (IV) são falsas.
- b) As características (I) e (IV) são verdadeiras.
- c) As características (II), (III) e (IV) são verdadeiras.
- d) As características (I), (II), (III) e (IV) são verdadeiras.
- e) As características (II), (III) e (IV) são falsas

➡️ **[Ver resposta](#2005--q27-árvore-b-de-ordem-n)**

---

### Questão 41 — Formas normais (FNBC, 3FN) e dependências multivaloradas

Qual das seguintes afirmações é verdadeira?

- a) Nem toda relação que está na FNBC (Forma Normal de "Boyce-Codd") está também na 3FN (Terceira Forma Normal).
- b) Se a relação R possui somente uma chave candidata, ela sempre está na FNBC.
- c) Se a relação R está na 3FN e toda chave candidata é simples, então não podemos afirmar que R está na FNBC.
- d) Uma dependência funcional multivalorada na relação R, na forma X ↠ Y, é dita trivial somente se XY = R .
- e) Uma dependência funcional multivalorada na relação R, na forma X ↠ Y, é dita trivial se Y ⊆ X ou XY = R

➡️ **[Ver resposta](#2005--q41-fnbc-3fn-e-dmv)**

---

### Questão 42 — Álgebra relacional (operações necessárias a uma consulta)

Em um banco de dados relacional, considere os esquemas de relação (chaves sublinhadas — aqui indicadas entre `[ ]`):

- Pessoa ([CPF], Profissao)
- Trabalha ([CPF], [CGC], Periodo)
- Firma ([CGC], nome, endereco)

e considere as operações de álgebra relacional União, Interseção, Diferença, Junção Natural, Projeção e Seleção.

A consulta **"Qual a profissão das pessoas que trabalham em alguma firma de nome X"** exige ao menos a seguinte operação para ser processada:

- a) Interseção de Pessoa, Trabalha e Firma.
- b) Junção Natural de Pessoa, Trabalha e Firma.
- c) União de Pessoa, Trabalha e Firma.
- d) Seleção de Pessoa, Trabalha e Firma.
- e) Nada pode ser afirmado porque os dados não foram fornecidos.

➡️ **[Ver resposta](#2005--q42-operações-de-álgebra-relacional)**

---

### Questão 43 — Processamento de consultas e uso de índices (custo de E/S)

Em um banco de dados relacional, considere os esquemas de relação (chaves sublinhadas — aqui indicadas entre `[ ]`):

- Pessoa ([CPF], Profissao)
- Trabalha ([CPF], [CGC], Periodo)
- Firma ([CGC], nome, endereco)

e considere as operações de álgebra relacional União, Interseção, Diferença, Junção Natural, Projeção e Seleção.

Considere que cada relação tenha 1 milhão de tuplas e que existe um índice no banco de dados para cada chave de relação. Considere as consultas a seguir, supondo que antes do processamento de cada uma nenhum pedaço das relações já esteja na memória.

- **C1** Quais as profissões de todas as pessoas?
- **C2** Qual a profissão da pessoa de CPF = 'X', onde X é um CPF válido?
- **C3** Qual o endereço da firma de CGC diferente de 'Z', onde Z é um CGC válido?
- **C4** Quais os períodos na década 1990-1999 em que ninguém trabalhou, onde o banco de dados contém informações entre 1980 e 2005?

Qual das consultas acima é mais rápida em termos de operações de E/S? Assinale a afirmação correta.

- a) A consulta C1 porque só exige uma projeção na relação Pessoa sem precisar olhar o índice.
- b) A consulta C2 porque pode ser processada diretamente via índice de CPF para acessar Pessoa.
- c) A consulta C3 porque pode ser processada seqüencialmente sobre a relação Firma descartando-se a tupla com CGC de valor Z.
- d) A consulta C4 porque requer apenas selecionar os períodos não cadastrados na relação Trabalha.
- e) Nada se pode afirmar porque rapidez, neste caso, não pode ser medida.

➡️ **[Ver resposta](#2005--q43-custo-de-es-com-índice)**

---

### Questão 44 — Controle de concorrência: 2PL e deadlock

Sejam T1 e T2 duas transações sendo processadas por um SGBD. Os termos lockR e lockW correspondem a pedidos de tranca de leitura e gravação, respectivamente, e Unlock liberação de tranca. A, B e C são dados do banco de dados.

O trecho a seguir é um pedaço do escalonamento de T1 e T2 definido pelo escalonador do SGBD (o trecho não está completo):

```
start(T1); lockR(T1, A); read (T1, A); start(T2);
lockR(T2, B); read (T2, B); lockW (T1, C); read(T1,C);
write(T1,C); unlock(T1, C); lockW (T1, B); lockW (T2, A); lockR(T2,C);
...
```

Considere as seguintes afirmações:

- **(I)** O trecho mostra um exemplo de aplicação do protocolo 2PL (two phase lock ou tranca em 2 fases).
- **(II)** O trecho viola o protocolo 2PL.
- **(III)** O trecho mostra um exemplo em que há deadlock (impasse) entre T1 e T2.
- **(IV)** O trecho não tem deadlock entre T1 e T2.
- **(V)** Nada se pode afirmar.

Estão corretas as afirmações:

- a) Somente (I) e (III)
- b) Somente (II) e (IV)
- c) Somente (II) e (III)
- d) Somente (I) e (IV)
- e) Somente (V)

➡️ **[Ver resposta](#2005--q44-2pl-e-deadlock)**

---

## 2006

> Caderno `2006/caderno_2006.pdf`. Gabarito: `2006/gabarito_2006.pdf`.

### Questão 41 — Operadores da álgebra relacional

Sobre os operadores da Álgebra Relacional, é correto afirmar que:

- a) O operador de SELEÇÃO seleciona as colunas de uma tupla que satisfazem a uma determinada condição.
- b) O número de tuplas resultantes da aplicação do operador de PROJEÇÃO em uma dada relação R é sempre igual ao número de tuplas de R.
- c) O número de tuplas resultantes da aplicação do operador de JUNÇÃO em duas relações R e S é sempre maior do que o número de tuplas resultantes do PRODUTO CARTESIANO de R e S.
- d) A aplicação das operações de UNIÃO e INTERSEÇÃO requerem que as relações envolvidas sejam compatíveis quanto à união.
- e) O número de tuplas resultantes da aplicação do operador de SELEÇÃO em uma relação R é sempre menor do que o número de tuplas de R.

➡️ **[Ver resposta](#2006--q41-operadores-da-álgebra-relacional)**

---

### Questão 42 — Cálculo relacional de tuplas

Considere os esquemas das relações abaixo:

- Empregado(rg, nome, rua, cidade, rg-gerente), onde o atributo "rg" é chave da relação Empregado.
- Empresa(cod, nome, cidade), onde o atributo "cod" é chave da relação Empresa.
- Trabalha(rg-emp, cod-empresa, salario), onde "rg-emp" referencia o atributo "rg" na relação Empregado, "cod-empresa" referencia o atributo "cod" na relação Empresa e os atributos "rg-emp" e "cod-empresa" formam a chave da relação trabalha.

A consulta expressa em Cálculo Relacional

`{e.nome | e ∈ Empregado AND t ∈ Trabalha AND a ∈ Empresa AND e.rg = t.rg-emp AND t.cod-empresa = a.cod AND e.cidade = a.cidade}`

tem como melhor tradução a consulta:

- a) "Quais são os nomes dos empregados que trabalham na cidade em que moram?"
- b) "Quais são os nomes dos gerentes dos empregados que trabalham na cidade em que moram?"
- c) "Quais são os nomes dos empregados que trabalham em alguma cidade?"
- d) "Quais são os nomes dos gerentes dos empregados?"
- e) "Quais os nomes dos empregados que trabalham na cidade em que mora o seu gerente?"

➡️ **[Ver resposta](#2006--q42-cálculo-relacional)**

---

### Questão 43 — Custo de junção por laço aninhado em blocos

Considere uma relação A com 1000 registros e taxa de ocupação de 5 registros por página de disco e uma relação B com 800 registros e taxa de ocupação de 16 registros por página de disco.

Quantos acessos a disco são necessários para fazer a junção de A com B usando o algoritmo de laço aninhado usando bloco, onde o bloco disponível de memória para realizar a junção é de 22 páginas e A é a relação externa do laço?

- a) 455
- b) 500
- c) 809
- d) 810
- e) 700

➡️ **[Ver resposta](#2006--q43-junção-por-laço-aninhado-em-blocos)**

---

### Questão 44 — Transações: níveis de isolamento e propriedades ACID

Assinalar a opção correta acerca das sentenças abaixo:

- **I)** Os níveis de isolamento de uma transação SQL são: Read Uncommitted, Read Committed, Repeatable Read e Serializable.
- **II)** Atomicidade e Durabilidade são garantidas pelo Gerenciador de Recuperação do SGBD.
- **III)** São propriedades de uma transação: Atomicidade, Consistência, Integridade e Durabilidade.

- a) Apenas I é verdadeira.
- b) Apenas I e II são verdadeiras.
- c) Apenas II e III são verdadeiras.
- d) Apenas I e III são verdadeiras.
- e) Todas são verdadeiras

➡️ **[Ver resposta](#2006--q44-isolamento-e-acid)**

---

### Questão 45 — SQL: HAVING com subconsulta e ALL

Considere os seguintes esquemas de relação:

```
Departamentos (codDepto, nome, gerente)
Empregados  (codEmp, nome, codDepto, salario)
```

Considere também que o atributo codDepto na relação Empregados é uma chave estrangeira que faz referência à relação Departamentos. Suponha a seguinte consulta formulada na linguagem SQL (transcrita como no caderno):

```sql
SELECT d.codDepto
   FROM Empregados e, Departamentos d
        WHERE e.codDepto = d.codDepto
        GROUP BY d.codDepto
        HAVING AVG(sal) > ALL (SELECT e.sal
                FROM Empregados e, Departamentos d
                WHERE e.codDepto = d.codDepto
                             AND d.nome = 'vendas)
```

Escolha, dentre as afirmativas abaixo, a correta:

- a) A consulta retorna os códigos dos departamentos cujos empregados têm salário maior do que a média dos salários dos empregados que trabalham no departamento de vendas.
- b) A consulta retorna os códigos dos departamentos cujos empregados têm salário maior do que os salários dos empregados que trabalham no departamento de vendas.
- c) A consulta retorna os códigos dos departamentos cuja média de salário dos seus empregados é maior do que a média dos salários dos empregados que trabalham no departamento de vendas.
- d) A consulta está formulada incorretamente.
- e) Nenhuma das afirmativas acima está correta.

➡️ **[Ver resposta](#2006--q45-having-com-all)**

---

## 2007

> Caderno `2007/caderno_2007.pdf`. Gabarito: `2007/gabarito_2007.pdf`.

### Questão 41 — Otimização de consultas (ordem de seleção, projeção e junção)

Considere um banco de dados com as seguintes tabelas e campos:

```
ALUNOS (nome-aluno, código-aluno, cidade, código-curso)
CURSOS (nome-curso, código-curso, carga-horária)
```

Assinale a alternativa que apresenta a forma mais otimizada de realizar a consulta "*encontrar o nome dos alunos que pertencem ao curso Computação*". (operações em ordem de execução)

- a) Junção de cursos com alunos, seleção de linhas em que nome-curso = "Computação", projeção do resultado sobre nome-aluno.
- b) Junção de cursos com alunos, projeção do resultado sobre nome-aluno, seleção de linhas em que nome-curso = "Computação".
- c) Seleção de linhas em cursos em que nome-curso = "Computação", projeção do resultado sobre código-curso, junção com alunos, projeção do resultado sobre nome-aluno.
- d) Seleção de linhas em cursos em que nome-curso = "Computação", junção com alunos, projeção do resultado sobre nome-aluno.
- e) Seleção de linhas em cursos em que nome-curso = "Computação", projeção do resultado sobre nome-aluno.

➡️ **[Ver resposta](#2007--q41-otimização-de-consultas)**

---

### Questão 42 — Recuperação após falha (log, checkpoint, UNDO/REDO)

Considere o conteúdo do arquivo de log abaixo, em que um registro ⟨Ti, start⟩ indica o início da transação Ti, um registro ⟨Ti, commit⟩ indica o seu final, e IA, IB, ... indicam os itens afetados pelas transações. Assim, no registro ⟨T1, IA, 200, 500⟩, temos respectivamente T1 como um identificador de transação, IA como o item afetado, 200 o seu valor antigo e 500 o seu novo valor. Os números seqüenciais indicam o timestamping da ação.

| # | Registro | # | Registro | # | Registro |
|---|---|---|---|---|---|
| 1 | ⟨T1, start⟩ | 6 | ⟨T2, ID, 659, 333⟩ | 11 | ⟨T3, IF, 445, 559⟩ |
| 2 | ⟨T1, IA, 200, 500⟩ | 7 | ⟨T2, commit⟩ | 12 | ⟨T3, commit⟩ |
| 3 | ⟨T2, start⟩ | 8 | CHECKPOINT | 13 | FALHA |
| 4 | ⟨T2, IB, 400, 500⟩ | 9 | ⟨T3, start⟩ | | |
| 5 | ⟨T1, IC, 560, 340⟩ | 10 | ⟨T1, IE, 2234, 344⟩ | | |

Note que no tempo 8 ocorreu um checkpoint e que, no tempo 13, ocorreu uma falha de sistema (por exemplo, uma falta de energia).

Considere que está sendo utilizada a técnica de atualização imediata do banco de dados, estratégia que também é conhecida como algoritmo UNDO/REDO. Avalie as seguintes afirmativas.

- **I)** A transação T1 deverá ser refeita (REDO).
- **II)** A transação T1 deverá ser desfeita (UNDO).
- **III)** A transação T2 deverá ser refeita (REDO).
- **IV)** A transação T2 deverá ser desfeita (UNDO).
- **V)** A transação T3 deverá ser refeita (REDO).
- **VI)** A transação T3 deverá ser desfeita (UNDO).
- **VII)** Não é preciso fazer nada com respeito à transação T1.
- **VIII)** Não é preciso fazer nada com respeito à transação T2.
- **IX)** Não é preciso fazer nada com respeito à transação T3.

Com base nessas afirmativas, assinale a alternativa que apresenta os três itens CORRETOS.

- a) VIII, V e II.
- b) VII, IV e VI.
- c) VIII, VI e I.
- d) IX, III e I.
- e) VII, VI e III.

➡️ **[Ver resposta](#2007--q42-recuperação-undoredo)**

---

### Questão 43 — BD distribuído: protocolo de efetivação em duas fases (2PC)

Considere que um Banco de Dados Distribuído siga o protocolo TWO-PHASED COMMIT e que o nodo X tenha retornado uma resposta negativa na primeira fase, indicando que não pode realizar a operação que lhe cabe. Nesse caso, durante a segunda fase, o coordenador da transação deverá

- a) avisar o nodo X para completar a tarefa de qualquer forma porque os demais nodos participantes também deverão completar a transação.
- b) avisar o nodo X para não completar a tarefa e avisar os demais nodos participantes para completarem a transação.
- c) completar ele mesmo a tarefa que cabia ao nodo X e avisar aos demais nodos participantes para completarem a transação.
- d) avisar a todos os nodos participantes para completarem a transação.
- e) avisar a todos os nodos participantes para não completarem a transação.

➡️ **[Ver resposta](#2007--q43-2pc)**

---

### Questão 44 — Dependências funcionais e chaves candidatas

Considere o esquema de relação R(A, B, C, D, E, F). Suponha que F = {E → C, C → B, A → D, CDE → A} é o conjunto de dependências funcionais não triviais válidas em R. Considere os seguintes conjuntos de atributos.

- S1 = {C, D, E},
- S2 = {D, E, F}, e
- S3 = {A, E, F}.

Entre as afirmativas abaixo, assinale a que contém a informação CORRETA.

- a) S1 e S2 são chaves candidatas de R.
- b) S2 e S3 são chaves candidatas de R.
- c) S1 é a única chave candidata de R.
- d) S2 é a única chave candidata de R.
- e) S3 é a única chave candidata de R.

➡️ **[Ver resposta](#2007--q44-chaves-candidatas)**

---
## 2008

> Caderno `2008/caderno_2008.pdf`. Gabarito: `2008/gabarito_2008.pdf`.

### Questão 1 — Mapeamento do modelo E-R para tabelas relacionais

Considere o projeto lógico do banco de dados representado pelo modelo E-R abaixo.

_Descrição do diagrama:_ entidades **ARTISTAS** (atributos <ins>cod-art</ins>, nome, gênero), **DISCOS** (atributos <ins>cod-disco</ins>, título, data) e **GRAVADORA** (atributos <ins>cod-grav</ins>, nome-grav). O relacionamento **PARTICIPANTES** liga ARTISTAS (N) a DISCOS (M). O relacionamento **PRODUÇÃO** liga GRAVADORA (1) a DISCOS (N) e possui o atributo estúdio.

> _Esta questão depende de figura do caderno original; consulte o PDF._

Diga de que tabelas e campos ele resulta (obs: campos chave estão sublinhados):

- a) ARTISTAS (<ins>cod-art</ins>, nome, gênero); PARTICIPANTES (<ins>cod-art</ins>, <ins>cod-disco</ins>); DISCOS (<ins>cod-disco</ins>, título, data); PRODUÇÃO (<ins>cod-grav</ins>, <ins>cod-disco</ins>, estúdio); GRAVADORA (<ins>cod-grav</ins>, nome-grav)
- b) ARTISTAS (<ins>cod-art</ins>, nome, gênero); PARTICIPANTES (<ins>cod-art</ins>, <ins>cod-disco</ins>); DISCOS (<ins>cod-disco</ins>, título, data, cod-grav, estúdio); GRAVADORA (<ins>cod-grav</ins>, nome-grav)
- c) ARTISTAS (<ins>cod-art</ins>, nome, gênero); PARTICIPANTES (<ins>cod-art</ins>, <ins>cod-disco</ins>); DISCOS (<ins>cod-disco</ins>, título, data, cod-grav, nome-grav, estúdio)
- d) ARTISTAS (<ins>cod-art</ins>, nome, gênero); DISCOS (<ins>cod-disco</ins>, título, data, cod-art); PRODUÇÃO (<ins>cod-grav</ins>, <ins>cod-disco</ins>, estúdio); GRAVADORA (<ins>cod-grav</ins>, nome-grav)
- e) ARTISTAS (<ins>cod-art</ins>, nome, gênero); DISCOS (<ins>cod-disco</ins>, título, data, cod-grav, estúdio, cod-art); GRAVADORA (<ins>cod-grav</ins>, nome-grav)

➡️ **[Ver resposta](#2008--q1-mapeamento-do-modelo-e-r-para-tabelas-relacionais)**

---

### Questão 2 — Propriedades ACID de transações

Considere que as transações T1 e T2 abaixo possam ocorrer simultaneamente.

| T1 | T2 |
|---|---|
| Leitura(A); | Leitura(B); |
| A = A + 100; | Leitura(A); |
| Escrita(A); | Print (A+B); |
| Leitura(B); | |
| B = B - 100; | |
| Escrita(B); | |

Analise as seguintes situações.

- **I)** A operação Leitura(A) de T2 é executada após a operação Escrita(A) e antes da operação Leitura(B) de T1. Entretanto, a operação Escrita(B) de T1 causa uma violação de integridade, e a transação T1 é abortada, sendo suas operações desfeitas.
- **II)** Após as operações da transação T1 terem sido executadas, é enviada uma mensagem ao usuário informando que a transação foi completada com êxito. Entretanto, antes que os buffers relativos a T1 sejam descarregados para o meio físico, ocorre uma falha, e os dados não são efetivamente gravados.

As propriedades das transações que foram violadas nessas duas situações são, respectivamente,

- a) Atomicidade e Consistência.
- b) Durabilidade e Atomicidade.
- c) Atomicidade e Durabilidade.
- d) Durabilidade e Isolamento.
- e) Isolamento e Durabilidade.

➡️ **[Ver resposta](#2008--q2-propriedades-acid-de-transações)**

---

## 2009

> Caderno `2009/caderno_2009.pdf`. Gabarito: `2009/gabarito_2009.pdf`.

### Questão 67 — Normalização (2FN/3FN) e dependências funcionais

Considere a relação abaixo, obtida via processo de engenharia reversa em documentos de uma empresa.

Emp (<ins>CodEmp</ins>, <ins>CodDept</ins>, <ins>CodMaq</ins>, Nome, Sala, NomeDept, NomeMáquina)

Através de um processo de normalização (não necessariamente completo), chegou-se ao seguinte conjunto de relações:

- R1 (<ins>CodEmp</ins>, Nome, CodDept, CodMaq)
- R2 (<ins>CodDept</ins>, NomeDept, Sala)
- R3 (<ins>CodMaq</ins>, NomeMáquina).

Considere que as seguintes dependências funcionais se aplicam a estas relações:

- CodEmp → Nome
- CodDept → {NomeDept, Sala}
- CodMáquina → NomeMáquina

Assinale a alternativa CORRETA:

- a) A relação Emp encontra-se na segunda forma normal (2FN).
- b) Todas as três relações R1, R2 e R3 encontram-se na segunda forma normal (2FN).
- c) Somente as relações R1 e R3 encontram-se na segunda forma normal (2FN).
- d) Somente a relação R3 encontra-se na terceira forma normal (3FN).
- e) Nenhuma das afirmativas anteriores é verdadeira.

➡️ **[Ver resposta](#2009--q67-normalização-2fn3fn)**

---

### Questão 68 — Operações da álgebra relacional

Com relação às operações da álgebra relacional está ERRADO afirmar que o comando:

- a) SELECT extrai tuplas específicas de uma relação específica.
- b) UNION constrói uma relação consistindo em todas as tuplas que aparecem em um par de relações específicas que são compatíveis.
- c) PROJECT extrai atributos específicos de uma relação específica.
- d) JOIN constrói uma relação a partir de duas relações específicas, consistindo em todas as possibilidades de pares de tuplas, uma de cada uma das relações específicas.
- e) DIFFERENCE constrói uma relação a partir de duas relações específicas que são compatíveis, consistindo em todas as tuplas que aparecem na primeira relação e não aparecem na segunda.

➡️ **[Ver resposta](#2009--q68-operações-da-álgebra-relacional)**

---

### Questão 69 — Mapeamento de diagrama E-R (relacionamento 1:N) para tabelas

Dado o diagrama de entidades e relacionamentos abaixo, qual o conjunto de relações que representam as tabelas estritamente necessárias para implementá-lo, onde as chaves primárias aparecem sublinhadas:

_Descrição do diagrama (notação "pé de galinha"):_ entidade **Aluno** (atributos registroAcad — identificador — e nomeAluno) ligada pelo relacionamento **Estuda** à entidade **Curso** (atributo identificador nomeCurso). No lado de Aluno, a cardinalidade é "zero ou muitos"; no lado de Curso, "exatamente um".

> _Esta questão depende de figura do caderno original; consulte o PDF._

- a) Aluno (<ins>registroAcad</ins>, nomeAluno); Curso (<ins>nomeCurso</ins>, registroAcad)
- b) Aluno (<ins>codAluno</ins>, registroAcad, nomeAluno, codCurso); Curso (<ins>codCurso</ins>, nomeDept)
- c) Aluno (<ins>codAluno</ins>, registroAcad, nomeAluno); Curso (<ins>codCurso</ins>, nomeCurso); Estuda (<ins>codAluno</ins>, <ins>codCurso</ins>)
- d) Aluno (<ins>registroAcad</ins>, nomeAluno); Curso (<ins>nomeCurso</ins>); Estuda (<ins>registroAcad</ins>, <ins>nomeCurso</ins>)
- e) Aluno (<ins>registroAcad</ins>, nomeAluno, nomeCurso); Curso (<ins>nomeCurso</ins>)

➡️ **[Ver resposta](#2009--q69-mapeamento-e-r-1n)**

---

### Questão 70 — SQL: junção, subconsulta com AVG e ORDER BY

Sejam as seguintes tabelas em um banco de dados relacional:

**COMPRADORES**

| CID | CNOME | CIDADE | DESCONTO |
|---|---|---|---|
| C001 | Lojas Cacique | Rio de Janeiro | 10,00 |
| C002 | Lojas Livres | São Paulo | 12,00 |
| C003 | Mercado Fácil | Curitiba | 8,00 |
| C004 | Papelaria Simão | Recife | 6,00 |
| C005 | Lojas da Silva | Manaus | 0,00 |

**PRODUTO**

| PID | NOME | CLIENTE | QUANT | PRECO |
|---|---|---|---|---|
| p01 | Pente | C001 | 11000 | 10 |
| p02 | Escova | C002 | 20000 | 10 |
| p03 | Barbeador | C003 | 15000 | 20 |
| p04 | Caneta | C003 | 20000 | 1 |
| p05 | Lápis | C004 | 10000 | 1 |
| p06 | Caderno | C004 | 14000 | 5 |
| p07 | Bloco | C005 | 5000 | 1,5 |

Qual o resultado da seguinte consulta em SQL

```sql
SELECT CNOME, NOME, PRECO*(1-DESCONTO/100) AS PF
FROM COMPRADORES, PRODUTO
WHERE
 DESCONTO>(SELECT AVG(DESCONTO) FROM COMPRADORES)
 AND CID=CLIENTE
ORDER BY NOME,CNOME;
```

- a)

  | CNOME | NOME | PF |
  |---|---|---|
  | Lojas Cacique | Pente | 9 |
  | Lojas Livres | Escova | 8,8 |
  | Mercado Fácil | Barbeador | 18,4 |
  | Mercado Fácil | Caneta | 0,92 |

- b)

  | CNOME | NOME | PF |
  |---|---|---|
  | Lojas Cacique | Pente | 9 |
  | Lojas Livres | Escova | 8,8 |
  | Mercado Fácil | Barbeador | 18,4 |
  | Mercado Fácil | Caneta | 0,92 |
  | Papelaria Simão | Lápis | 0,94 |
  | Papelaria Simão | Caderno | 4,7 |
  | Lojas da Silva | Bloco | 1,5 |

- c)

  | CNOME | NOME | PF |
  |---|---|---|
  | Mercado Fácil | Barbeador | 18,4 |
  | Mercado Fácil | Caneta | 0,92 |
  | Lojas Livres | Escova | 8,8 |
  | Lojas Cacique | Pente | 9 |

- d)

  | CNOME | NOME | PF |
  |---|---|---|
  | Mercado Fácil | Barbeador | 20 |
  | Mercado Fácil | Caneta | 1 |
  | Lojas Livres | Escova | 10 |
  | Lojas Cacique | Pente | 10 |

- e) Nenhuma das respostas anteriores.

➡️ **[Ver resposta](#2009--q70-sql-com-subconsulta-avg)**

---

## 2010

> Caderno `2010/caderno_2010.pdf`. Gabarito: `2010/gabarito_2010.pdf`.

### Questão 47 — Índices (densos, esparsos, primários e secundários)

Índices são estruturas de acesso auxiliares usados para aumentar a velocidade de recuperação de registros na resposta a certas condições de busca.

Com base nos conhecimentos sobre índices, considere as afirmativas a seguir.

- **I)** Um índice esparso possui uma entrada de índice para cada valor da chave de busca (portanto, para cada registro) do arquivo de dados. Um índice denso possui entradas de índice para apenas alguns dos valores da chave de busca.
- **II)** Um arquivo de índice é um exemplo de arquivo sequencial; os pares chave-ponteiro podem ser tratados como registros classificados pelo valor da chave de pesquisa.
- **III)** Um arquivo pode ter, no máximo, um índice secundário, utilizado para ordenar fisicamente os registros do arquivo no disco, porém um arquivo pode ter diversos índices primários, que podem ser especificados sobre qualquer campo de um arquivo.
- **IV)** Inserir ou eliminar registros no arquivo de dados resulta na mesma ação sobre o seu arquivo de índices (se ele for denso), à medida que um par chave-ponteiro para esse registro é inserido ou eliminado.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas II e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas I, III e IV são corretas.

➡️ **[Ver resposta](#2010--q47-índices)**

---

### Questão 48 — Organização de arquivos (sequencial, hashing, heap)

Um arquivo é organizado logicamente como uma sequência de registros. Esses registros são mapeados em blocos de discos.

Com base no conhecimento sobre organização de arquivos, considere as afirmativas a seguir.

- **I)** As organizações de arquivos sequenciais exigem uma estrutura de índice para localizar os dados. De outra forma, organizações de arquivos baseadas em hashing permitem-nos encontrar o endereço de um item de dado diretamente por meio do cálculo de uma função sobre o valor da chave de procura do registro desejado.
- **II)** As operações em arquivos são geralmente divididas em operações de recuperação e operações de atualização: as primeiras não alteram nenhum valor no arquivo, apenas localizam certos registros, de forma que seus valores de campo possam ser examinados e processados; as últimas mudam o arquivo por meio da inclusão ou da exclusão de registros ou pela modificação de valores dos campos.
- **III)** Registros de tamanho fixo permitem campos repetidos, tamanhos variáveis para um ou mais campos e ainda o armazenamento de múltiplos tipos de registro.
- **IV)** Nos arquivos desordenados (também conhecidos como arquivos pilha), os registros são posicionados no arquivo segundo a ordem pela qual foram incluídos, ou seja, novos registros são acrescentados no final do arquivo. Incluir um novo registro é muito eficiente, entretanto a pesquisa por um registro, usando qualquer condição, envolve uma pesquisa sequencial bloco a bloco do arquivo, procedimento dispendioso.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e IV são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2010--q48-organização-de-arquivos)**

---

### Questão 49 — Árvore B (particionamento de nós)

Em uma Árvore B de ordem m, temos que: (i) cada nó contém no mínimo m registros (e m+1 descendentes) e no máximo 2m registros (e 2m+1 descendentes), exceto o nó raiz que pode conter entre 1 e 2m registros; (ii) todos os nós folha aparecem no mesmo nível. Sobre Árvores B, é correto afirmar:

- a) O particionamento de nós em uma Árvore B ocorre quando um registro precisa ser inserido em um nó com 2m registros.
- b) O particionamento de nós em uma Árvore B ocorre quando um registro precisa ser inserido em um nó com menos de 2m registros.
- c) O particionamento de nós em uma Árvore B ocorre quando a chave do registro a ser inserido contém um valor (conteúdo) intermediário entre os valores das chaves dos registros contidos no mesmo nó.
- d) O particionamento de nós ocorre quando é necessário diminuir a altura da árvore.
- e) Em uma Árvore B, aumenta em um nível sua altura, toda vez que ocorre o particionamento de um nó.

➡️ **[Ver resposta](#2010--q49-árvore-b)**

---

### Questão 61 — SQL: NOT EXISTS / MINUS e divisão relacional

Considere um banco de dados relacional composto pelas tabelas definidas a seguir, na linguagem SQL, em que são cadastrados alunos, disciplinas e as matrículas de alunos em disciplinas.

```sql
CREATE TABLE Aluno (
   RA           INTEGER NOT NULL,
   Nome         VARCHAR2(20) NOT NULL,
   Curso        INTEGER NOT NULL,
   PRIMARY KEY (RA) );
CREATE TABLE Disciplina (
   Codigo       INTEGER NOT NULL,
   Nome         VARCHAR2(20) NOT NULL,
   Departamento INTEGER NOT NULL,
   PRIMARY KEY (Codigo) );
CREATE TABLE Matricula (
   RA           INTEGER NOT NULL,
   Codigo       INTEGER NOT NULL,
   Ano          INTEGER NOT NULL,
   PRIMARY KEY (RA, Codigo),
   FOREIGN KEY (Codigo) REFERENCES Disciplina,
   FOREIGN KEY (RA) REFERENCES Aluno);
```

Considere também a consulta a seguir, expressa na linguagem SQL, em que o operador MINUS realiza a operação de subtração de relações.

```sql
SELECT Nome FROM Aluno A
WHERE NOT EXISTS ( (SELECT D.Codigo FROM Disciplina D WHERE D.Departamento = 5)
                     MINUS
                   (SELECT M.Codigo FROM Matricula M WHERE M.RA = A.RA)
                 )
      AND EXISTS (SELECT D.Codigo FROM Disciplina D WHERE D.Departamento = 5)
```

Considere, por fim, as afirmativas a seguir, sobre a consulta apresentada.

- **I)** A consulta retorna os nomes dos alunos matriculados em todas as disciplinas do departamento 5.
- **II)** A consulta retorna os nomes dos alunos matriculados em, pelo menos, uma disciplina do departamento 5.
- **III)** A consulta retorna os nomes das disciplinas do departamento 5 nas quais todos os alunos estão matriculados.
- **IV)** A estrutura dessa consulta permite implementar, na linguagem SQL, a operação de divisão da Álgebra Relacional.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2010--q61-sql-e-divisão-relacional)**

---

### Questão 69 — SQL: GROUP BY, HAVING e subconsulta

Considere o esquema de um banco de dados relacional EMPRESA a seguir. As setas indicam as chaves estrangeiras e o sublinhado indica a chave primária.

- EMPREGADO (PNOME, <ins>SSN</ins>, DATANASC, SALARIO, DNO)
- DEPARTAMENTO (DNOME, <ins>DNUMERO</ins>, GERSSN)
- PROJETO (PJNOME, <ins>PNUMERO</ins>, DNUM)
- TRABALHA_EM (<ins>ESSN</ins>, <ins>PNO</ins>, HORAS)

_Chaves estrangeiras indicadas por setas na figura:_ EMPREGADO.DNO → DEPARTAMENTO.DNUMERO; DEPARTAMENTO.GERSSN → EMPREGADO.SSN; PROJETO.DNUM → DEPARTAMENTO.DNUMERO; TRABALHA_EM.PNO → PROJETO.PNUMERO.

Considere a especificação dos seguintes comandos em SQL aplicados sobre o esquema de banco de dados apresentado.

I.

```sql
SELECT    DNUMERO, COUNT(*)
FROM      DEPARTAMENTO, EMPREGADO
WHERE     DNUMERO=DNO AND SALARIO>40000 AND
          DNO IN (SELECT DNO
                  FROM EMPREGADO
                  GROUP BY DNO
                  HAVING COUNT(*)>5)
GROUP BY  DNUMERO;
```

II.

```sql
SELECT    DNO, COUNT(*), AVG(SALARIO)
FROM      EMPREGADO
GROUP BY  DNO;
```

Assinale a alternativa correta.

- a) Na consulta do item I, para cada cinco ou mais departamentos, a consulta retorna o número do departamento e o número dos empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada empregado, a consulta retorna o número do seu departamento e a média de salários de cada departamento.
- b) Na consulta do item I, para cada departamento que tenha mais de cinco empregados, a consulta retorna o número do departamento que possui empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada empregado, a consulta retorna o número do seu departamento, o número de empregados que nele trabalham e o somatório de seus salários.
- c) Na consulta do item I, para cada departamento que tenha mais de cinco empregados, a consulta retorna o número dos empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada empregado, a consulta retorna o número do seu departamento, o número de empregados que trabalham com ele e o somatório de seus salários.
- d) Na consulta do item I, para cada cinco ou mais empregados, a consulta retorna o número do departamento que possui empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada departamento, a consulta retorna o número do seu departamento, o número de empregados que nele trabalham e o somatório de seus salários.
- e) Na consulta do item I, para cada departamento que tenha mais de cinco empregados, a consulta retorna o número do departamento e o número dos empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada departamento, a consulta retorna o número do departamento, o número de empregados que nele trabalham e a média de seus salários.

➡️ **[Ver resposta](#2010--q69-sql-com-group-byhaving)**

---

### Questão 70 — Normalização (1FN, 2FN, 3FN, dependências parcial e transitiva)

O processo de normalização baseia-se no conceito de forma normal, que é uma regra que deve ser obedecida por uma relação para que seja considerada bem projetada.

Com base nos conhecimentos sobre normalização, considere as afirmativas a seguir.

- **I)** A Primeira Forma Normal (1FN) define que a relação não deve conter atributos não atômicos ou as relações aninhadas. A ação que deve ser tomada para deixar uma relação na 1FN é formar uma nova relação para cada atributo não atômico ou para cada relação aninhada.
- **II)** A Segunda Forma Normal (2FN) define que, além de estar na 1FN, para as relações que possuam chaves primárias com vários atributos, nenhum atributo externo à chave deve ser funcionalmente dependente de parte da chave primária. A ação que deve ser tomada é decompor e montar uma nova relação para cada chave parcial com seu(s) atributo(s) dependente(s).
- **III)** A Terceira Forma Normal (3FN) define que, além de estar na 2FN, as relações não devem ter atributos que não pertençam a uma chave, funcionalmente determinados por outro atributo que também não pertença a uma chave (ou por um conjunto de atributos não chave). A ação que deve ser tomada é decompor e montar uma relação que contenha o(s) atributo(s) não chave que determina(m) funcionalmente o(s) outro(s) atributo(s).
- **IV)** Uma dependência parcial ocorre quando um atributo, além de depender da chave primária, depende de outro atributo ou conjunto de atributos da relação. Uma dependência transitiva ocorre quando um atributo depende apenas de parte de uma chave primária composta.

Assinale a alternativa correta.

- a) Somente as afirmativas I e IV são corretas.
- b) Somente as afirmativas II e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas I, II e IV são corretas.

➡️ **[Ver resposta](#2010--q70-normalização)**

---

## 2011

> Caderno `2011/caderno_2011.pdf`. Gabarito: `2011/gabarito_2011.pdf`.

### Questão 51 — SQL: consultas equivalentes (MAX, ALL, MINUS)

Considere a relação a seguir, definida na linguagem SQL padrão.

```sql
CREATE TABLE EMPREGADO
(      CODIGO       NUMBER(4) PRIMARY KEY,
       NOME         VARCHAR2(10),
       SALARIO      NUMBER(7,2)
)
```

Considere também as consultas (C1, C2, C3 e C4) a seguir, expressas na linguagem SQL.

C1:

```sql
select NOME from EMPREGADO
where CODIGO in ((select CODIGO from EMPREGADO)
                   minus
                  (select E1.CODIGO from EMPREGADO E1, EMPREGADO E2
                   where E1.SALARIO < E2.SALARIO)
                )
```

Obs: o operador minus realiza a operação de subtração entre relações.

C2:

```sql
select NOME from EMPREGADO
where SALARIO = (select max(SALARIO) from EMPREGADO)
```

C3:

```sql
Select NOME from EMPREGADO
where SALARIO >= all (select SALARIO from EMPREGADO)
```

C4:

```sql
select NOME from EMPREGADO
where CODIGO in ( select E1.CODIGO from EMPREGADO E1, EMPREGADO E2
                  where E1.SALARIO > E2.SALARIO
                )
```

Com relação às consultas, assinale a alternativa correta.

- a) Apenas as consultas C2 e C3 são equivalentes.
- b) Todas as consultas são equivalentes.
- c) Apenas as consultas C1 e C3 são equivalentes.
- d) Apenas as consultas C1 e C4 são equivalentes.
- e) Apenas as consultas C1, C2 e C3 são equivalentes.

➡️ **[Ver resposta](#2011--q51-consultas-sql-equivalentes)**

---

### Questão 53 — Escalonamentos: serializabilidade de conflito e de visão

Considere, a seguir, as escalas S1 e S2, de execução de transações (T).

**S1**

| T1 | T2 |
|---|---|
| Read (A) | |
| Write (A) | |
| | Read (A) |
| | Write (A) |
| Read (B) | |
| Write (B) | |
| | Read (B) |
| | Write (B) |

**S2**

| T1 | T2 | T3 |
|---|---|---|
| Read (A) | | |
| | Write (A) | |
| Write (A) | | |
| | | Write (A) |

Com base nessas informações, considere as afirmativas a seguir.

- **I)** S2 é serializável no conflito.
- **II)** S1 é serializável no conflito.
- **III)** S1 é serializável na visão.
- **IV)** S2 é serializável na visão.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e III são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e IV são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2011--q53-serializabilidade-de-conflito-e-de-visão)**

---

## 2012

> Caderno `2012/caderno_2012.pdf`. Gabarito: `2012/gabarito_2012.pdf`.

### Questão 33 — Métodos de acesso a arquivos (sequencial e direto)

Arquivos são organizados em sequência de dados ou registros que são mapeados para o armazenamento em blocos no disco.

Sobre os métodos de acesso a arquivos, assinale a alternativa correta.

- a) O método de acesso sequencial é simples, pois consiste em acessar os dados de maneira aleatória, o que faz com que seja rápido e eficiente.
- b) O método de acesso sequencial é simples, pois consiste em acessar os dados através de uma estrutura de índice, o que faz com que seja rápido e eficiente.
- c) O método de acesso direto é simples, pois consiste em acessar todos os dados do arquivo do início ao fim, na sequência em que foram armazenados.
- d) O método de acesso direto é simples, pois consiste em acessar todos os dados do arquivo diretamente, o que faz com que seja lento e pouco eficiente.
- e) O método de acesso sequencial é simples, pois consiste em acessar os dados na ordem em que estão armazenados, porém não é o método mais rápido.

➡️ **[Ver resposta](#2012--q33-métodos-de-acesso-a-arquivos)**

---

### Questão 34 — Arquivos indexados: índices densos e esparsos

Arquivos são organizados em sequência de dados ou registros, que são mapeados para blocos de armazenamento secundário. Existem três tipos de arquivos: sequencial, direto e indexado.

Sobre arquivos indexados, considere as afirmativas a seguir.

- **I)** Em um índice denso, existe um registro para cada valor de chave no arquivo principal.
- **II)** Em um índice esparso, existe um registro para cada conjunto de valores de chave no arquivo principal.
- **III)** Com o índice denso, o tempo para localizar dados no arquivo principal é menor do que com o índice esparso.
- **IV)** Com o índice esparso, o espaço utilizado com o arquivo de índice é maior do que com índice denso.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2012--q34-índices-densos-e-esparsos)**

---

### Questão 39 — Pesquisa sequencial e binária em arquivos

Com relação a técnicas de pesquisa em arquivos, assinale a alternativa correta.

- a) Para a pesquisa binária funcionar, o arquivo precisa estar ordenado de acordo com algum campo aleatório.
- b) Para a pesquisa sequencial funcionar, o arquivo precisa estar ordenado.
- c) Para a pesquisa binária funcionar, o arquivo precisa estar ordenado de acordo com o campo de busca.
- d) Para as pesquisas sequencial e binária funcionarem, o arquivo precisa estar ordenado de acordo com o campo de busca.
- e) Para as pesquisas sequencial e binária funcionarem, o arquivo não precisa estar ordenado.

➡️ **[Ver resposta](#2012--q39-pesquisa-em-arquivos)**

---

### Questão 51 — Mapeamento E-R (relacionamento 1:N) para o modelo relacional em 3FN

Analise o diagrama Entidade-Relacionamento a seguir.

_Descrição do diagrama:_ entidade **EntA** (atributos <ins>idA</ins>, atrib1, atrib2) ligada por um relacionamento (losango sem nome) à entidade **EntB** (atributos <ins>idB</ins>, atrib3); cardinalidade 1 do lado de EntA e N do lado de EntB, com linha dupla (participação total) do lado de EntB.

> _Esta questão depende de figura do caderno original; consulte o PDF._

Considere o diagrama Entidade-Relacionamento, em que uma entidade do tipo EntA pode estar relacionada a várias entidades do tipo EntB e cada entidade do tipo EntB está relacionada a uma entidade do tipo EntA.

Se esse diagrama for convertido para o modelo relacional, qual destes conjuntos de tabelas apresenta o melhor mapeamento que segue a Terceira Forma Normal?

- a) EntA (<ins>idA</ins>, atrib1, atrib2), EntB (<ins>idB</ins>, atrib3).
- b) EntAB (<ins>idA</ins>, <ins>idB</ins>, atrib1, atrib2, atrib3).
- c) EntA (<ins>idA</ins>, atrib1, atrib2), EntB (<ins>idB</ins>, atrib3, <ins>idA</ins>).
- d) EntAB (<ins>idA</ins>, <ins>idB</ins>, atrib1, atrib2, atrib3).
- e) EntA (<ins>idA</ins>, atrib1, atrib2), AB (idA, idB), EntB (<ins>idB</ins>, atrib3).

➡️ **[Ver resposta](#2012--q51-mapeamento-e-r-1n-em-3fn)**

---

### Questão 53 — SQL: junção (theta-join e INNER JOIN)

Considere as tabelas, a seguir, criadas em um banco de dados relacional através da linguagem SQL.

```sql
CREATE TABLE Empregado
( ecod int PRIMARY KEY,
  nome varchar (32),
  salario number (7,2),
  dcod int FOREIGN KEY REFERENCES Departamento (dcod));
CREATE TABLE Departamento
( dcod int PRIMARY KEY,
  dnome varchar (12),
  chefe int FOREIGN KEY REFERENCES Empregado (ecod));
```

Sejam as consultas (C1, C2 e C3) também em SQL, a seguir.

```sql
C1. SELECT nome, salario FROM Empregado E, Departamento D
      WHERE E.dcod = D.dcod AND E.ecod = D.chefe;
C2. SELECT nome, salario FROM Empregado as E INNER JOIN Departamento as D
      ON E.dcod=D.dcod WHERE E.ecod = D.chefe;
C3. SELECT nome, salario FROM E.ecod = D.chefe;
```

Com relação às consultas, assinale a alternativa correta.

- a) Apenas a consulta C1 retorna o nome e o salário dos chefes dos departamentos.
- b) Apenas a consulta C2 retorna o nome e o salário dos chefes dos departamentos.
- c) Apenas a consulta C3 retorna o nome e o salário dos chefes dos departamentos.
- d) As consultas C1, C2 e C3 são equivalentes e retornam o nome e o salário dos chefes dos departamentos.
- e) As consultas C1 e C2 são equivalentes e retornam o nome e o salário dos chefes dos departamentos.

➡️ **[Ver resposta](#2012--q53-junção-em-sql)**

---

### Questão 56 — Grafo de precedência e serializabilidade

Considere o grafo de precedência, a seguir, definido para seis transações diferentes que acessam o mesmo item de dados.

_Arestas do grafo de precedência (figura):_ T1 → T2, T1 → T3, T2 → T3, T2 → T4, T3 → T5, T4 → T5, T5 → T6.

> _Esta questão depende de figura do caderno original; consulte o PDF._

Assinale a alternativa que apresenta, corretamente, a agenda correspondente.

- a) É serializável.
- b) Não é serializável.
- c) Não possui conflitos.
- d) Não possui agenda serial equivalente.
- e) Possui uma agenda serial equivalente.

➡️ **[Ver resposta](#2012--q56-grafo-de-precedência)**

---

## 2013

> Caderno `2013/caderno_2013.pdf`. Gabarito: `2013/gabarito_2013.pdf`.

### Questão 51 — SQL: autojunção (self-join) para encontrar homônimos

Uma empresa de auditoria foi contratada para analisar o banco de dados do SUS (Sistema Único de Saúde). A primeira tarefa é encontrar os pares de médicos cadastrados que possuem o mesmo nome (homônimos) e números diferentes no CRM (Conselho Regional de Medicina) para verificar possíveis fraudes. Considere que a tabela que armazena os médicos possui o cadastro no CRM como chave primária e as seguintes colunas: nome, endereço, telefone, especialidade, datadeingresso.

Assinale a alternativa que apresenta, corretamente, a consulta em SQL que busca os resultados ordenados pelo nome dos médicos.

- a)
  ```sql
  SELECT M1.nome, M1.crm, M2.crm FROM Medicos as M1, Medicos as M2
  WHERE M1.nome = M2.nome AND crm1 > crm2
  GROUP BY nome;
  ```
- b)
  ```sql
  SELECT M1.nome, M1.crm, M2.crm FROM Medicos M1 JOIN Medicos M2
  ON M1.nome = M2.nome WHERE M1.crm > M2.crm
  ORDER BY M1.nome;
  ```
- c)
  ```sql
  SELECT M1.nome, M1.crm, M2.crm FROM Medicos M1
  WHERE nome IN (SELECT nome FROM Medicos M2 WHERE M1.nome = nome AND M1.crm > crm)
  ORDER BY nome;
  ```
- d)
  ```sql
  SELECT nome, M1.crm, M2.crm FROM Medicos M1 NATURAL JOIN Medicos M2 WHERE
  M1.crm > M2.crm
  ORDER BY nome;
  ```
- e)
  ```sql
  SELECT * FROM Medicos as M1, Medicos as M2
  WHERE M1.nome LIKE M2.nome AND crm1 > crm2
  GROUP BY M1.nome;
  ```

➡️ **[Ver resposta](#2013--q51-autojunção-em-sql)**

---

### Questão 53 — Arquitetura de SGBD: conflitos, recuperação (ARIES), bloqueios e ACID

Sobre a arquitetura de Sistemas de Gerenciamento de Bancos de Dados, considere as afirmativas a seguir.

- **I)** Duas operações estão em conflito quando pertencem a duas transações diferentes, acessam o mesmo item de dados e pelo menos uma delas é operação de escrita.
- **II)** Mecanismos de recuperação de transações, por exemplo, o ARIES, são necessários para retornar o banco de dados a um estado consistente após uma falha.
- **III)** Os mecanismos de bloqueio exclusivo e compartilhado (exclusive/shared lock) impedem que duas operações acessem o mesmo item de dados.
- **IV)** Um mecanismo comum de controle de concorrência de transações é baseado nas propriedades ACID: atomicidade, concorrência, independência e durabilidade.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2013--q53-arquitetura-de-sgbd)**

---

### Questão 55 — Mapeamento E-R: entidade fraca e atributo multivalorado

Considere o diagrama ER (Entidade-Relacionamento), a seguir, sobre Médicos, suas especialidades e vários telefones.

_Descrição do diagrama:_ entidade **Médico** (atributos <ins>CRM</ins>, nome e o atributo multivalorado especialidade) ligada por um relacionamento identificador (losango duplo) à entidade fraca **Telefone** (retângulo duplo; atributos número — chave parcial, sublinhada —, ramal e tipo); cardinalidade 1 do lado de Médico e N do lado de Telefone.

> _Esta questão depende de figura do caderno original; consulte o PDF._

Nesse diagrama, as entidades são retângulos, os relacionamentos são losangos, os atributos são ovais, os atributos multivalorados são ovais com linhas duplas, as entidades fracas são retângulos com linhas duplas e os relacionamentos identificadores são losangos com linhas duplas. Esse diagrama precisa ser mapeado a fim de armazenar dados em um Sistema de Gerenciamento de Bancos de Dados Relacional.

Com base nas regras de mapeamento e da Terceira Forma Normal (3FN), atribua V (verdadeiro) ou F (falso) às afirmativas a seguir.

- ( ) A chave primária da tabela Telefone será composta por CRM e número.
- ( ) Uma tabela específica será criada para Médico e outra para Telefone, com uma chave estrangeira.
- ( ) Uma tabela específica será criada para Médico e outra para Telefone, sem qualquer chave estrangeira.
- ( ) Uma tabela específica será criada para o atributo Especialidade com uma chave estrangeira para a tabela Médico.
- ( ) Uma tabela específica será criada para o relacionamento entre Médico e Telefone, com as respectivas chaves estrangeiras.

Assinale a alternativa que contém, de cima para baixo, a sequência correta.

- a) V, V, F, V, F.
- b) V, F, V, F, V.
- c) F, V, F, V, F.
- d) F, V, F, F, V.
- e) F, F, V, V, V.

➡️ **[Ver resposta](#2013--q55-entidade-fraca-e-atributo-multivalorado)**

---
## 2014

> Caderno `2014/caderno_2014.pdf`. Gabarito: `2014/gabarito_2014.pdf`.

### Questão 51 — Fundamentos de banco de dados (SGBD, restrições, gatilhos, impedância)

Sobre fundamentos de banco de dados, assinale a alternativa correta.

- a) Considerando uma aplicação em C++ que utiliza um SGBD orientado a objetos, um objeto é considerado persistente se sobrevive ao término da execução, podendo ser recuperado posteriormente por outro programa C++.
- b) Considerando uma aplicação de controle acadêmico, a afirmação "Cada registro de turma deve estar relacionado a um registro de disciplina" caracteriza um princípio de restrição de banco de dados conhecido como restrição de chave ou singularidade.
- c) Em um Sistema Gerenciador de Banco de Dados, o módulo de buffering ou caching é o módulo responsável por escolher um plano de execução eficiente para cada consulta, com base nas estruturas de armazenamento existentes.
- d) Hashing é uma forma de regra que é ativada por atualizações em uma tabela, que resulta na realização de algumas operações adicionais em algumas tabelas, por envio de mensagens ou por outras ações desejadas.
- e) O problema conhecido como divergência de impedância em banco de dados ocorre quando um banco de dados orientado a objetos apresenta diferença de compatibilidade com estruturas de dados de uma ou mais linguagens de programação orientada a objetos.

➡️ **[Ver resposta](#2014--q51-fundamentos-de-banco-de-dados)**

---

### Questão 52 — SGBDs em arquitetura cliente/servidor (ODBC, JDBC, três camadas)

Sobre SGBDs em arquiteturas Cliente/Servidor, considere as afirmativas a seguir.

- **I)** O padrão de conectividade ODBJ, criado para a linguagem de programação Java, permite que programas cliente em Java acessem um ou mais SGBDs por meio da interface padrão.
- **II)** O padrão ODBC oferece uma API, que permite que os programas cliente acessem o SGBD, desde que as máquinas cliente e servidor tenham o software necessário instalado.
- **III)** Um programa cliente pode se conectar a vários SGBDs relacionais e enviar solicitações de consulta e transação usando a API da ODBC, que são processadas nos servidores.
- **IV)** Em aplicações Web que fazem uso de arquitetura de três camadas, a camada intermediária entre as camadas cliente e servidor é chamada servidor de aplicação ou servidor Web.

Assinale a alternativa correta.

- a) Somente as afirmativas I e II são corretas.
- b) Somente as afirmativas I e IV são corretas.
- c) Somente as afirmativas III e IV são corretas.
- d) Somente as afirmativas I, II e III são corretas.
- e) Somente as afirmativas II, III e IV são corretas.

➡️ **[Ver resposta](#2014--q52-sgbds-clienteservidor)**

---

### Questão 55 — SQL: DDL e tipos de dados (esquema, visões, domínios, UNIQUE, BLOB)

Sobre SQL e seus tipos, atribua V (verdadeiro) ou F (falso) às afirmativas a seguir.

- ( ) No comando SQL: `CREATE TABLE EMPRESA.FUNCIONÁRIO ...;`, EMPRESA corresponde ao nome do esquema em que o FUNCIONÁRIO será conectado explicitamente no banco de dados.
- ( ) As relações declaradas por meio das instruções: `CREATE VIEW ...` são chamadas tabelas de base ou relações de base, nas quais a relação e suas tuplas são realmente criadas e armazenadas como um arquivo pelo SGBD.
- ( ) O comando: `CREATE DOMAIN TIPO_CPF AS CHAR(11);` possibilita que TIPO_CPF seja usado como uma especificação de atributo para facilitar, por exemplo, a alteração de um tipo de dado para um domínio, que seja usado por diversos atributos em um esquema.
- ( ) A cláusula UNIQUE especifica chaves alternativas (secundárias), mas também pode ser especificada diretamente para uma chave secundária, se esta for um único atributo, como em `Dnome VARCHAR(15) UNIQUE`.
- ( ) O tipo de dado de atributo em SQL chamado BINARY LARGE OBJECT – BLOB é um tipo de dado de cadeia de caracteres de tamanho variável, disponível para especificar colunas que possuem grandes valores de texto, como documentos.

Assinale a alternativa que contém, de cima para baixo, a sequência correta.

- a) V, V, V, F, F.
- b) V, F, V, V, F.
- c) V, F, F, F, V.
- d) F, V, V, F, V.
- e) F, F, F, V, V.

➡️ **[Ver resposta](#2014--q55-sql-ddl-e-tipos)**

---

## 2015

> Caderno `2015/caderno_2015.pdf`. Gabarito: `2015/gabarito_2015.pdf`.

### Questão 34 — Índices (densos, esparsos, primários, secundários)

Índices são estruturas de acesso auxiliares usadas para aumentar a velocidade de recuperação de registros de resposta a certas condições de busca. Nesse sentido, um índice

- a) esparso possui uma entrada de índice para cada valor da chave de busca (portanto, para cada registro) do arquivo de dados. Um índice denso possui entradas de índice para apenas alguns dos valores da chave de busca.
- b) secundário sobre um campo não chave de um arquivo de dados implica que vários registros podem ter o mesmo valor para o campo de indexação. Esse índice pode ser denso, com várias entradas no índice com o mesmo valor, uma para cada registro.
- c) secundário sobre um campo não chave de um arquivo de dados implica que vários registros podem ter o mesmo valor para o campo de indexação. Esse índice pode ser esparso, com várias entradas no índice com o mesmo valor, uma para cada registro.
- d) secundário serve para ordenar fisicamente os registros no disco; um arquivo de dados pode ter diversos índices primários e, no máximo, um índice secundário. O índice primário pode ser especificado sobre qualquer campo de um arquivo.
- e) esparso deve inserir ou eliminar registros no arquivo de dados, resultando na mesma ação sobre o seu índice, à medida que um par chave-ponteiro para esse registro é inserido ou eliminado.

➡️ **[Ver resposta](#2015--q34-índices)**

---

### Questão 51 — Consulta SQL com junções, GROUP BY e HAVING

Considere o esquema de banco de dados relacional para uma clínica médica, em que as chaves primárias estão sublinhadas:

- PACIENTE (<ins>CPF</ins>, Nome, Sexo, DataDeNascimento)
- MEDICO (<ins>CRM</ins>, Nome, Sexo)
- CONSULTA (<ins>CPF, DataHora</ins>, CRM, Sala)
- MEDICAMENTO (<ins>Codigo</ins>, Nome, PrincipioAtivo)
- PRESCRICAO (<ins>CPF, DataHora, Codigo</ins>, Posologia)

Os atributos CPF em CONSULTA, CRM em CONSULTA, (CPF, DataHora) em PRESCRICAO e Codigo em PRESCRICAO são chaves estrangeiras que referenciam, respectivamente, PACIENTE, MEDICO, CONSULTA e MEDICAMENTO. A expressão SQL pertinente à consulta "qual o nome dos medicamentos prescritos mais de uma vez, por um particular médico para um mesmo paciente, restrito às consultas em que médico e paciente possuem o mesmo nome?" é:

- a)
  ```sql
  SELECT DISTINCT X.NOME FROM MEDICAMENTO X WHERE 2 < ( SELECT COUNT(*) FROM PACIENTE V JOIN
  MEDICO W JOIN CONSULTA Y JOIN PRESCRICAO Z ON V.CPF = Y.CPF AND W.CRM = Y.CRM AND Z.CPF = Y.CPF
  AND Z.DATAHORA = Y.DATAHORA WHERE Z.CODIGO = X.CODIGO AND V.NOME = W.NOME )
  ```
- b)
  ```sql
  SELECT DISTINCT X.NOME FROM PACIENTE V JOIN MEDICO W JOIN MEDICAMENTO X JOIN CONSULTA Y
  JOIN PRESCRICAO Z ON V.CPF = Y.CPF AND W.CRM = Y.CRM AND Z.CPF = Y.CPF AND Z.DATAHORA = Y.DATAHORA
  AND Z.CODIGO = X.CODIGO WHERE V.NOME = W.NOME GROUP BY Y.CPF, Y.CRM, X.CODIGO, X.NOME
  ```
- c)
  ```sql
  SELECT DISTINCT X.NOME FROM MEDICAMENTO X WHERE 2 > ( SELECT COUNT(*) FROM PACIENTE V JOIN
  MEDICO W JOIN CONSULTA Y JOIN PRESCRICAO Z ON V.CPF = Y.CPF AND W.CRM = Y.CRM AND Z.CPF = Y.CPF
  AND Z.DATAHORA = Y.DATAHORA WHERE Z.CODIGO = X.CODIGO AND V.NOME = W.NOME )
  ```
- d)
  ```sql
  SELECT DISTINCT X.NOME FROM PACIENTE V JOIN MEDICO W JOIN MEDICAMENTO X JOIN CONSULTA Y
  JOIN PRESCRICAO Z ON V.CPF = Y.CPF AND W.CRM = Y.CRM AND Z.CPF = Y.CPF AND Z.DATAHORA = Y.DATAHORA
  AND Z.CODIGO = X.CODIGO WHERE V.NOME = W.NOME GROUP BY Y.CPF, Y.CRM, X.CODIGO, X.NOME
  HAVING COUNT(*) > 1
  ```
- e)
  ```sql
  SELECT DISTINCT X.NOME FROM PACIENTE V NATURAL JOIN MEDICO W NATURAL JOIN MEDICAMENTO X
  NATURAL JOIN CONSULTA Y NATURAL JOIN PRESCRICAO Z WHERE V.NOME = W.NOME GROUP BY X.CODIGO,
  X.NOME HAVING COUNT(*) > 1
  ```

➡️ **[Ver resposta](#2015--q51-consulta-sql-com-group-byhaving)**

---

### Questão 52 — Prevenção de deadlock em transações (espera-cautelosa)

*Deadlock* ocorre quando cada transação, em um conjunto de duas ou mais transações, está em estado de espera por algum item de dado, que está bloqueado por alguma outra transação no conjunto.

Considere o seguinte cenário: há duas transações, T1 e T2, em que T1 está bloqueando o item de dado X e T2 necessita bloquear X. Um protocolo de tratamento de *deadlock* possui as seguintes características: é um protocolo de prevenção de *deadlock*; a decisão por qual transação abortar não considera o *timestamp* de T1 e T2; se T1 já estiver em estado de espera no momento em que T2 precisou bloquear X, T2 será abortada, caso contrário T2 entrará em estado de espera. Esse protocolo é denominado

- a) tempo expirado (*timeout*).
- b) baseado no grafo (*wait-for*).
- c) espera-cautelosa (*cautious-waiting*).
- d) esperar-ou-morrer (*wait-die*).
- e) ferir-ou-esperar (*wound-wait*).

➡️ **[Ver resposta](#2015--q52-prevenção-de-deadlock)**

---

### Questão 55 — Recuperação baseada em log (NO-UNDO/REDO e UNDO/NO-REDO)

No processo de recuperação de bancos de dados baseado em log, dois recursos básicos são: UNDO, que desfaz o efeito das operações de uma transação no banco de dados; e REDO, que refaz o efeito das operações de uma transação no banco de dados. Considere duas técnicas para a recuperação após falhas: a primeira, NO-UNDO/REDO, que não emprega UNDO, mas utiliza REDO; a segunda, UNDO/NO-REDO, que emprega UNDO, mas não utiliza REDO. Com relação à persistência, os dados atualizados por uma transação serão gravados no banco de dados, quando se aplicam as técnicas, respectivamente,

- a) após a gravação do commit da transação no log, e antes da gravação do commit da transação no log.
- b) após a gravação do commit da transação no log, e antes ou após a gravação do commit da transação no log.
- c) antes da gravação do commit da transação no log, e após a gravação do commit da transação no log.
- d) antes da gravação do commit da transação no log, e antes ou após a gravação do commit da transação no log.
- e) antes ou após a gravação do commit da transação no log, e após a gravação do commit da transação no log.

➡️ **[Ver resposta](#2015--q55-recuperação-baseada-em-log)**

---

## 2016

> Caderno `2016/caderno_2016.pdf`. Gabarito: `2016/gabarito_2016.pdf`.

### Questão 29 — Organização de arquivos (heap, ordenado, hash)

A organização de arquivo Sorted File mantém registros

- a) armazenados em regiões indexados por uma função, enquanto a Heap file mantém registros armazenados em ordem da chave de busca.
- b) armazenados em ordem da chave de busca, enquanto a Hashed file mantém registros distribuídos aleatoriamente nas páginas.
- c) distribuídos aleatoriamente nas páginas, enquanto a Hashed file mantém registros armazenados em regiões, indexados por uma função.
- d) armazenados em ordem da chave de busca, enquanto a Heap file mantém registros distribuídos aleatoriamente nas páginas.
- e) distribuídos aleatoriamente nas páginas, enquanto a Heap file mantém registros armazenados em ordem da chave de busca.

➡️ **[Ver resposta](#2016--q29-organização-de-arquivos)**

---

### Questão 35 — Tipos de índice: número de entradas e densidade

Quanto às propriedades de cada tipo de índice, ao comparar número de entradas de índice e densidade, é correto afirmar que:

- a) O tipo de índice primário possui número de blocos no arquivo de dados e é denso.
- b) O tipo de índice agrupamento possui número de valores de campo de índice distintos e é denso.
- c) O tipo de índice secundário (chave) possui número de registros no arquivo de dados e não é denso.
- d) O tipo de índice secundário (não chave) possui número de valores de campo de índice distintos, no caso de manter as próprias entradas de índice em um tamanho fixo e ter uma única entrada para cada valor de campo de índice, mas criar um nível de indireção extra para lidar com múltiplos ponteiros, e, assim, esse é um índice denso.
- e) O tipo de índice secundário (não chave) possui número de registros, no caso de incluir entradas de índice duplicadas com um mesmo valor K(i) – um para cada valor, e, assim, é um índice denso.

➡️ **[Ver resposta](#2016--q35-tipos-de-índice)**

---

### Questão 51 — Escalonamentos e recuperabilidade (estrito, sem aborto em cascata)

Quanto à recuperação após falhas, é importante caracterizar os tipos de escalonamentos para determinar se a recuperação é possível e, em caso positivo, a complexidade do processo de recuperação. Nesse sentido, analise as assertivas abaixo sobre os tipos de escalonamento:

- **I)** Escalonamentos estritos são necessariamente escalonamentos seriais.
- **II)** Escalonamentos sem aborto em cascata são necessariamente escalonamentos estritos.
- **III)** Escalonamentos não seriais são necessariamente escalonamentos com aborto em cascata.
- **IV)** Escalonamentos seriais são necessariamente escalonamentos recuperáveis.

Quais estão corretos?

- a) Apenas I.
- b) Apenas IV.
- c) Apenas I e IV.
- d) Apenas II e III.
- e) Apenas II e IV.

➡️ **[Ver resposta](#2016--q51-escalonamentos-e-recuperabilidade)**

---

### Questão 52 — Restrições de chave estrangeira (integridade referencial)

Considere um banco de dados para apoiar a correção das provas do POSCOMP. Sabe-se que há as relações CANDIDATO, QUESTAO e RESPOSTA. O atributo X da relação QUESTAO é uma chave estrangeira. Com base apenas nessas informações, analise as assertivas abaixo sobre a definição de restrições para essa chave estrangeira:

- **I)** Pode ter valores repetidos nas tuplas de QUESTAO.
- **II)** Pode ter valor nulo em algumas das tuplas de QUESTAO.
- **III)** Pode referenciar, ao mesmo tempo, as relações CANDIDATO e RESPOSTA.
- **IV)** Pode referenciar outra chave estrangeira.
- **V)** Pode ter valor não nulo distinto de todos os valores presentes na chave primária da relação que referencia.

Quais estão corretas?

- a) Apenas I e II.
- b) Apenas I e III.
- c) Apenas II e V.
- d) Apenas III e IV.
- e) Apenas IV e V.

➡️ **[Ver resposta](#2016--q52-chave-estrangeira)**

---

### Questão 55 — Bloqueio em duas fases (2PL conservador)

O emprego do protocolo de bloqueio de duas fases (2PL) garante a serialização de escalonamentos não seriais. A variação desse protocolo que garante escalonamentos livres de impasse (*deadlock*) é denominada:

- a) 2PL Básico.
- b) 2PL Restrito.
- c) 2PL Conservador.
- d) 2PL Estrito.
- e) 2PL Rigoroso.

➡️ **[Ver resposta](#2016--q55-2pl)**

---

### Questão 67 — Transações e controle de concorrência (otimista, pessimista, 2PL estrito)

Em relação a transações e controle de concorrência, analise as afirmações abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) Três estratégias alternativas são possíveis na programação da execução de uma operação em uma transação: (1) executá-la imediatamente, (2) retardá-la ou (3) cancelá-la.
- ( ) O controle de concorrência pessimista permite que as transações prossigam, sem qualquer forma de verificação, até que sejam concluídas.
- ( ) A validação backward ocorre devido ao cancelamento repetido de uma transação que não consegue ser validada no controle de concorrência.
- ( ) O travamento de duas fases restrito usa as estratégias de executar imediatamente e retardar uma transação, usando o cancelamento somente quando ocorre um impasse.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) V – F – F – V.
- b) V – V – F – F.
- c) V – F – V – F.
- d) F – V – F – V.
- e) F – F – V – V.

➡️ **[Ver resposta](#2016--q67-transações-e-controle-de-concorrência)**

---

## 2017

> Caderno `2017/caderno_2017_tipo1.pdf` (tipo 1). Gabarito: `2017/gabarito_2017_tipo_1_2.pdf` (coluna do tipo 1).

### Questão 34 — Arquivos hash e hashing extensível

Arquivo direto, também denominado arquivo hash, é uma forma de organização de arquivo baseada em hashing sobre um campo chave (o campo hash). Assinale a alternativa INCORRETA, dentre as afirmações abaixo, sobre arquivos hash.

- a) O espaço do endereço-alvo da função hash são buckets, isto é, blocos de disco (ou grupos consecutivos de blocos de disco), cada qual mantendo múltiplos registros.
- b) O problema de colisão é resolvido utilizando buckets em áreas de overflow.
- c) Arquivos hash possibilitam acesso muito rápido a pesquisas baseadas na igualdade de valor do campo hash.
- d) O hashing extensível possui um diretório com profundida global d, que corresponde aos d dígitos mais significativos de um valor de hash. Já cada bucket possui profundidade local d' possivelmente distinta dos demais buckets, tal que d<=d'.
- e) Uma grande vantagem do hashing extensível é que o desempenho do arquivo não degrada conforme o arquivo cresce, em oposição ao hashing estático.

➡️ **[Ver resposta](#2017--q34-arquivos-hash)**

---

### Questão 35 — Organização primária de arquivos (heap e ordenado)

Analise as seguintes assertivas sobre organização primária de arquivos, assinalando V, se verdadeiras, ou F, se falsas.

- ( ) Em arquivos desordenados (heap), as operações de inserção são bastante eficientes, porque novos registros são acrescentados ao final do arquivo.
- ( ) Em arquivos ordenados, a busca por registros baseados na chave de ordenação é bastante eficiente, desde que seja comparação por igualdade de valor.
- ( ) Uma técnica para tornar o desempenho de operações de inserção mais eficientes em arquivos ordenados é utilizar um arquivo desordenado temporário, sendo que o arquivo ordenado passa a ser chamado arquivo principal (ou mestre).
- ( ) O desempenho da pesquisa baseada em um campo de arquivos desordenados pode ser melhorado através de pesquisa binária.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é

- a) V – V – F – V.
- b) V – F – F – F.
- c) F – F – V – F.
- d) F – V – F – V.
- e) V – F – V – F.

➡️ **[Ver resposta](#2017--q35-organização-primária-de-arquivos)**

---

### Questão 51 — Características de relações no modelo relacional

Qualquer relação r(R), pertinente ao esquema de relação R(A1, A2, ..., An), é um subconjunto do produto cartesiano dos domínios dos atributos que definem R. Em relação às características de relações, analise as afirmações abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) A ordenação das tuplas de uma relação é indiferente, visto que uma relação é definida como um conjunto de tuplas.
- ( ) Uma tupla é uma lista ordenada de valores, então há uma posição relativa pré-definida para cada valor de atributo na tupla (por exemplo, o valor "13/02/2000", pertinente ao atributo "data de nascimento", é o terceiro valor na lista de valores de uma tupla).
- ( ) Os atributos da chave primária são, obrigatoriamente, os primeiros atributos na lista de atributos definida no esquema de relação.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) V – F – F.
- b) F – V – F.
- c) V – F – V.
- d) F – F – V.
- e) V – V – F.

➡️ **[Ver resposta](#2017--q51-características-de-relações)**

---

### Questão 52 — Segurança multinível em BD (poli-instanciação e filtragem)

Considere as descrições de dois mecanismos de segurança de banco de dados: (i) duas ou mais tuplas em diferentes níveis de classificação são gravadas, ambas com o mesmo valor de chave aparente; e (ii) uma única tupla é gravada pertinente ao nível de classificação mais elevado, e ocorre a produção de tuplas correspondentes a níveis inferiores. Tais mecanismos de segurança são denominados, respectivamente,

- a) acesso discricionário e poli-instanciação.
- b) filtragem e poli-instanciação.
- c) poli-instanciação e filtragem.
- d) filtragem e acesso discricionário.
- e) poli-instanciação e acesso discricionário.

➡️ **[Ver resposta](#2017--q52-segurança-multinível)**

---

### Questão 55 — SQL: valores NULL e lógica de três valores

Em consultas escritas em SQL, quando há pelo menos um NULL no predicado da cláusula WHERE, o resultado da avaliação é "desconhecido" (exceto quando são explicitamente empregados IS NULL ou IS NOT NULL); por exemplo, o resultado da avaliação de 3+NULL>7 é "desconhecido". Portanto, "verdadeiro", "falso" e "desconhecido" são os resultados possíveis na avaliação de predicados da cláusula WHERE. A regra geral é que são selecionadas apenas as combinações de tuplas em que o predicado é avaliado como "verdadeiro". Seja a relação R que possui quatro tuplas – (12, 15, 5100), (13, NULL, 3500), (14, NULL, NULL) e (15, 12, NULL) – em que o primeiro, o segundo e o terceiro valores em cada tupla referem-se aos atributos at1, at2 e at3, respectivamente. Os comandos a seguir representam consultas sobre R:

```sql
-- (C1)
select * from R
where (at1>=12) AND (at2>14)

-- (C2)
select * from R
where (at2>12) OR (at3>3000)

-- (C3)
select * from R
where (NOT (at1<at2))
```

A quantidade de tuplas retornadas pelas execuções dos comandos (C1), (C2) e (C3), respectivamente, é:

- a) dois, um e dois.
- b) dois, dois e um.
- c) um, um e dois.
- d) um, dois e um.
- e) dois, dois, dois.

➡️ **[Ver resposta](#2017--q55-null-e-lógica-de-três-valores)**

---

## 2018

> Caderno `2018/caderno_2018.pdf`. Gabarito: `2018/gabarito_2018.pdf`.

### Questão 35 — Árvores B+ como índice

As árvores B+ são estruturas usadas para indexar campos de pesquisa e tornar eficiente o acesso a registros armazenados com base nos valores destes campos. Analise as afirmações abaixo sobre árvores B+, assinalando V, se verdadeiras, ou F, se falsas.

- ( ) Os nodos folha são geralmente ligados entre si para proporcionar acesso ordenado aos registros a partir do campo de pesquisa.
- ( ) Todos os nodos da árvore possuem valores relativos ao campo indexado, bem como ponteiros para o registro correspondente (ou para o bloco que contém o registro).
- ( ) Alguns valores do campo indexado que aparecem em nós folhas são repetidos em nós não folha da árvore.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) V – F – F.
- b) V – V – F.
- c) F – V – V.
- d) F – F – F.
- e) V – F – V.

➡️ **[Ver resposta](#2018--q35-árvores-b)**

---

### Questão 51 — SQL: consultas aninhadas correlacionadas (ALL, ANY, EXISTS)

Quando um predicado da cláusula WHERE de uma consulta SQL aninhada referencia algum atributo de uma relação presente na consulta externa, tais consultas são ditas correlacionadas (ou correlatas). Seja Q uma consulta definida por:

```sql
SELECT DISTINCT SALARIO FROM EMPRESA
WHERE SALARIO > ALL (SELECT Salario FROM EMPRESA)
   OR SALARIO < ANY (SELECT Salario FROM EMPRESA)
```

A expressão SQL que utiliza consultas correlacionadas e cujo resultado é o mesmo resultado de Q é:

- a) `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario = E.Salario)`
- b) `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario >= E.Salario)`
- c) `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario <= E.Salario)`
- d) `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario > E.Salario)`
- e) `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario < E.Salario)`

➡️ **[Ver resposta](#2018--q51-consultas-correlacionadas)**

---

### Questão 52 — BD distribuídos: controle de concorrência por cópia distinguida

Com respeito à abordagem de cópia distinguida para o controle de concorrência de banco de dados distribuídos, analise as afirmações abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) Uma cópia particular de cada item de dados é eleita como cópia distinguida, para que quaisquer solicitações de bloqueio e desbloqueio sejam desviadas do site que contém tal cópia.
- ( ) Na técnica de site primário, quando uma transação obtém um read_lock, todas as cópias do item de dados devem ser atualizadas antes de liberar o bloqueio.
- ( ) A técnica de cópia primária tenta distribuir a carga de coordenação de bloqueio entre vários sites.
- ( ) O uso de site de backup para a técnica de site primário ameniza o problema de sobrecarga do site primário, o que minimiza gargalos no sistema.
- ( ) A técnica de cópia primária em geral possui menor confiabilidade e menor disponibilidade do que a técnica de site primário.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) V – F – F – V – V.
- b) F – V – F – F – F.
- c) F – F – V – F – F.
- d) V – F – F – V – F.
- e) F – V – V – F – V.

➡️ **[Ver resposta](#2018--q52-cópia-distinguida-em-bd-distribuídos)**

---

### Questão 55 — Recuperação: paginação de sombra (shadow paging)

A paginação de sobra (*shadow paging*) é uma técnica útil na recuperação após falhas em sistemas de bancos de dados. Sobre essa técnica, assinale a alternativa INCORRETA.

- a) O uso de logs e checkpoints são dispensáveis no contexto multiusuário com transações concorrentes.
- b) Quando uma página é atualizada, essa página muda de local no disco, se não ocorrer falha na execução da transação.
- c) No início de uma transação, o diretório cujas entradas apontam para as páginas de dados mais recentes no disco (diretório atual) é copiado para um diretório de sombra.
- d) Durante a execução da transação, o diretório de sombra não é modificado.
- e) Na ocorrência de falha, o estado de banco de dados antes da execução da transação está disponível por meio do diretório de sombra.

➡️ **[Ver resposta](#2018--q55-shadow-paging)**

---
## 2019

> Caderno `2019/caderno_2019.pdf`. Gabarito: `2019/gabarito-2019.pdf`.

### Questão 34 — Estruturas de busca de registros por chave (hash, árvores digitais, árvores binárias)

Suponha que existem registros lógicos que agregam vários campos (atributos) e que se deseja encontrar registros com base em algum campo de pesquisa, fornecendo algum valor (chave). Considerando estruturas de dados que tornem essa busca eficiente, analise as assertivas abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) Uma estrutura baseada em hash é bastante eficiente para pesquisas baseadas em chave, pois permite encontrar o(s) registro(s) correspondente(s) à chave em, no máximo, um acesso à estrutura.
- ( ) As árvores digitais de pesquisa não tratam as chaves como elementos indivisíveis e, por isso, são adequadas em casos em que há interesse em fazer buscas sobre parte do valor da chave (ex.: prefixo).
- ( ) Árvores binárias de pesquisa, nas quais os nodos correspondem às chaves, sempre permitem uma busca baseada em chave mais eficiente quando comparada às listas ordenadas pelas chaves.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) V – F – V.
- b) F – V – F.
- c) F – F – F.
- d) F – V – V.
- e) V – V – F.

➡️ **[Ver resposta](#2019--q34-estruturas-de-busca-de-registros-por-chave)**

---

### Questão 51 — Controle de concorrência por ordenação de timestamp

Sobre o controle de concorrência baseado na ordenação de timestamp (rótulo de tempo), considere `r_ts(x)` e `w_ts(x)` os timestamps da última transação a ler e a gravar o item de dados x, respectivamente. Considere que a transação T, cujo timestamp é `ts(T)`, precisa gravar o item de dados x, ou seja, T emite a operação `write(x)`. Conforme o algoritmo de ordenação baseada em timestamp básica, para que as transações sejam serializáveis em conflito sem que haja o aborto e o reinício de T, o seguinte predicado precisa ser verdadeiro:

- a) `(r_ts(x) > ts(T)) or (w_ts(x) > ts(T))`
- b) `(r_ts(x) > ts(T)) and (w_ts(x) > ts(T))`
- c) `(not (r_ts(x) > ts(T))) or (w_ts(x) > ts(T))`
- d) `(not (r_ts(x) > ts(T))) or (not (w_ts(x) > ts(T)))`
- e) `(not (r_ts(x) > ts(T))) and not ((w_ts(x) > ts(T)))`

➡️ **[Ver resposta](#2019--q51-ordenação-por-timestamp)**

---

### Questão 52 — Mineração de dados (agrupamento não supervisionado)

Dentre os algoritmos para mineração de dados, um exemplo de algoritmo para o particionamento de dados pelo aprendizado não supervisionado, que não usa uma amostra de treinamento pré-classificada, é denominado algoritmo de:

- a) Crescimento padrão frequente.
- b) Agrupamento k-means.
- c) Amostragem.
- d) Associação negativa.
- e) Árvore padrão frequente.

➡️ **[Ver resposta](#2019--q52-mineração-de-dados)**

---

### Questão 55 — Recuperação após falha (algoritmo ARIES)

Em relação ao algoritmo ARIES para a recuperação após falha em sistemas de banco de dados, analise as assertivas abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) A aplicação da operação REDO é restrita a transações confirmadas.
- ( ) Uma abordagem steal/no-force é usada para as regras que governam quando uma página do cache do banco de dados pode ser gravada no disco.
- ( ) As operações UNDO são registradas no log, para evitar a repetição das operações UNDO completadas, se ocorrer uma falha durante o processo de recuperação.
- ( ) A Tabela de Transações contém uma entrada para cada página suja no cache, que inclui o identificador da página e o número de sequência de log da atualização mais antiga dessa página.

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) F – V – V – F.
- b) V – F – F – V.
- c) F – V – F – V.
- d) V – F – V – F.
- e) V – F – V – V.

➡️ **[Ver resposta](#2019--q55-aries)**

---

### Questão 64 — Transações aninhadas em sistemas distribuídos

Uma transação, em sistemas distribuídos, pode ser construída com base em uma quantidade de subtransações. A transação do nível mais alto pode se ramificar e gerar “filhos”, que são executados em paralelo, em máquinas diferentes, para obter ganho de desempenho ou simplificar a programação. Esse é um exemplo de:

- a) Transação aninhada.
- b) Isolamento.
- c) Transação isolada.
- d) Transação atômica.
- e) Durabilidade.

➡️ **[Ver resposta](#2019--q64-transações-aninhadas)**

---

## 2022

> Caderno `2022/caderno_2022.pdf`. Gabarito: `2022/gabarito-2022.pdf`.

### Questão 35 — Indexação de arquivos (busca exata e por intervalo)

Considere que um projetista deseja indexar um arquivo que contém registros com diferentes atributos numéricos. Ele deseja poder fazer buscas eficientes sobre registros baseado em valores exatos (e.g. 10), bem como por intervalos de valores (e.g. entre 10 e 20). Qual estrutura de indexação seria a mais apropriada?

- a) Árvore B+.
- b) Árvore binária de pesquisa.
- c) Hash.
- d) Árvore AVL.
- e) Árvore digital de pesquisa.

➡️ **[Ver resposta](#2022--q35-indexação-de-arquivos)**

---

### Questão 51 — Escalonamentos: serializabilidade e recuperabilidade

No escalonamento transações de banco de dados, dois conceitos são pertinentes ao controle de concorrência: serialização e recuperação. O primeiro refere-se a escalonamentos com transações executadas simultaneamente sem interferir umas nas outras, tal que produza um estado de banco de dados que pode ser gerado por uma execução serial das mesmas transações. O segundo busca manter a consistência do banco de dados, quando pelo menos uma das transações do escalonamento falha. Quanto à serialização, escalonamentos são classificados como não serializáveis ou serializáveis. Quanto à recuperação, escalonamentos são classificados como não recuperáveis ou recuperáveis. Nesse sentido, analise as assertivas abaixo sobre o controle de concorrência para as transações T1, T2, …, Tn (n > 2):

- **I)** A interseção entre os conjuntos de escalonamentos serializáveis e recuperáveis é o conjunto vazio.
- **II)** A união entre os conjuntos de escalonamentos serializáveis e seriais é o próprio conjunto de escalonamentos serializáveis.
- **III)** O conjunto de escalonamentos não seriais está contido no conjunto de escalonamentos não serializáveis.
- **IV)** O conjunto de escalonamentos seriais contém o conjunto de escalonamentos não recuperáveis.

Quais estão corretas?

- a) Apenas I.
- b) Apenas II.
- c) Apenas I e III.
- d) Apenas II e IV.
- e) I, II, III e IV.

➡️ **[Ver resposta](#2022--q51-serializabilidade-e-recuperabilidade)**

---

### Questão 52 — Mineração de dados / classificação (classificador de margem máxima)

Suponha um problema de classificação binária (classes A e B), cujo classificador escolhido considera um conjunto de pontos em um plano bidimensional, onde cada ponto se refere a uma amostra conhecida. Há várias linhas no plano, tal que todos os pontos da classe A fiquem para um lado e todos os pontos da classe B fiquem para o outro. Dentre tais linhas, o classificador escolhe a linha cuja distância do ponto mais próximo em qualquer classe (em relação aos pontos no conjunto de dados de treinamento) é máxima. Essa linha (chamada de linha de margem máxima) é então usada para classificar outros pontos, dependendo de qual lado da linha eles estão. O mencionado classificador é denominado:

- a) Árvore de decisão.
- b) Classificador bayesiano.
- c) Máquina de vetor de suporte.
- d) Rede neural artificial.
- e) Regra de associação.

➡️ **[Ver resposta](#2022--q52-classificação--margem-máxima)**

---

### Questão 55 — Álgebra relacional (autojunção com renomeação)

Considere que os produtos de uma loja são modelados pelo esquema de relação PROD(Codigo, Descricao, Preco), em que Codigo é a chave primária da relação. O banco de dados possui vários produtos, onde se observa pelo menos n (n > 10) preços distintos. A consulta a seguir, que está escrita conforme o formalismo da álgebra relacional, usa as operações projeção, seleção, produto cartesiano e renomeação, as quais são representadas pelos símbolos π, σ, × e ρ, respectivamente.

```
π PROD.Codigo ( σ PROD.Preco < CLONE.Preco ( PROD × ρ CLONE (PROD) ) )
```

O processamento dessa consulta resulta no código de todos os produtos:

- a) Cujo preço é o menor ou o maior existente no banco de dados.
- b) Cujo preço é o menor existente no banco de dados.
- c) Exceto os produtos cujo preço é o menor existente no banco de dados.
- d) Cujo preço é o maior existente no banco de dados.
- e) Exceto os produtos cujo preço é o maior existente no banco de dados.

➡️ **[Ver resposta](#2022--q55-álgebra-relacional)**

---

### Questão 64 — Problemas de concorrência em transações

Qual é o tipo falha no qual uma transação atualiza um item de dado e, em seguida, falha, e o item de dados é acessado por uma outra transação antes que a transação que falhou retorne ao seu valor original?

- a) Atualização perdida.
- b) Sumário incorreto.
- c) Deadlock.
- d) Efeito Fantasma.
- e) Atualização temporária.

➡️ **[Ver resposta](#2022--q64-problemas-de-concorrência)**

---

### Questão 67 — Estados de uma transação (transação abortada)

Uma transação entra em um estado de falha quando o sistema determina que ela já não pode prosseguir a sua execução normal. A transação deve ser desfeita e, entra, então, em estado abortado. Nesse momento, o sistema tem duas opções:

- a) Reiniciar ou matar a transação.
- b) Bloquear ou desfazer a transação.
- c) Isolar ou cancelar a transação.
- d) Prosseguir ou bloquear a transação.
- e) Desfazer ou prosseguir a transação.

➡️ **[Ver resposta](#2022--q67-estados-de-uma-transação)**

---

## 2023

> Caderno `2023/caderno_2023.pdf`. Gabarito: `2023/gabarito_2023.pdf`.

### Questão 39 — Organização de arquivos (arquivos ordenados)

Nos arquivos ordenados, os registros são dispostos fisicamente no disco de acordo com os valores de um de seus campos: o campo de ordenação (chave). Analise as seguintes assertivas sobre arquivos ordenados:

- **I)** A leitura dos registros na ordem dos valores da chave de ordenação é mais eficiente se comparada à leitura desses registros em arquivos heap.
- **II)** Permite atender de forma eficiente condições de pesquisa sobre o campo de ordenação no formato `<chave = valor>` ou condição de intervalo (isto é, a chave estar no intervalo entre o valor1 e valor2).
- **III)** Para acelerar o acesso a um registro baseado no valor de uma chave em arquivos ordenados, a melhor técnica de pesquisa é a técnica de hash.

Quais estão corretas?

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) I, II e III.

➡️ **[Ver resposta](#2023--q39-arquivos-ordenados)**

---

### Questão 41 — Indexação de arquivo com árvore trie

Um desenvolvedor de software armazenou registros representando tweets em um arquivo. Ele optou por utilizar uma árvore trie como índice desse arquivo para tornar eficientes alguns tipos de busca de tweets contendo palavras de determinada natureza. Sobre o uso de árvores trie, analise as assertivas abaixo e assinale V, se verdadeiras, ou F, se falsas.

- ( ) São adequadas para encontrar de forma eficiente palavras exatas (por exemplo, as palavras “amor” e “beijo”).
- ( ) São adequadas para encontrar de forma eficiente variações de palavras, tais como diminutivos e aumentativos (por exemplo, palavras que terminam com o sufixo “inho”, como “amorzinho”, “nenezinho”, “beijinho”).
- ( ) São adequadas para encontrar de forma eficiente variações de palavras com o mesmo prefixo (por exemplo, as variações da palavra “amor”, como “amorzinho” e “amorzão”).

A ordem correta de preenchimento dos parênteses, de cima para baixo, é:

- a) F – V – V.
- b) F – F – V.
- c) V – V – V.
- d) V – F – F.
- e) V – F – V.

➡️ **[Ver resposta](#2023--q41-índice-trie)**

---

### Questão 51 — Bancos de dados distribuídos (protocolo de confirmação em duas fases)

Sobre bancos de dados distribuídos, partes do banco de dados residem em diferentes nós (sites) conectados em rede, cada qual dotado de um software gerenciador de dados. Há o nó coordenador, com competência para gerir a recuperação global de uma transação, e os demais nós participantes que gerem a transação em cada site e mantêm seus próprios dados locais. Em uma transação, o coordenador requisita cada participante que processará alguma parte da transação. Quando todos os participantes sinalizarem ao coordenador que a parte da transação envolvendo cada um foi processada, inicia-se o protocolo de confirmação de duas fases (two-phase commit protocol). Nesse protocolo, há o registro do desdobramento da transação nos arquivos de log, bem como a troca de mensagens entre o coordenador e os participantes. Neste último, considere os três tipos de mensagens usualmente enviadas:

- **I)** Mensagem `< prepare for commit >`
- **II)** Mensagem `< ready to commit >` ou `< cannot commit >`
- **III)** Mensagem `< commit >` ou `< roll back >`

Os remetentes das mensagens I, II e III, respectivamente, são:

- a) Participantes, participantes e coordenador.
- b) Participantes, coordenador e coordenador.
- c) Participantes, coordenador e participantes.
- d) Coordenador, participantes e coordenador.
- e) Coordenador, coordenador e participantes.

➡️ **[Ver resposta](#2023--q51-two-phase-commit)**

---

### Questão 52 — Prevenção de deadlock baseada em timestamp

Quando há impasse no controle de concorrência em sistemas de bancos de dados, uma forma para o tratamento é o emprego de protocolos de prevenção, que são pessimistas quanto à efetiva ocorrência de deadlock. Considere as seguintes técnicas usadas em protocolos de prevenção:

- **I)** Esperar-ou-morrer (wait-die).
- **II)** Ferir-ou-esperar (wound-wait).
- **III)** Espera-cautelosa (cautious-waiting).
- **IV)** Sem-espera (no-waiting).

Algumas dessas técnicas usam o conceito de timestamp (TS) de transações: se TS(T1) < TS(T2), então a transação T1 foi iniciada antes da transação T2. Dentre as técnicas acima, as baseadas em timestamp são:

- a) Apenas I e II.
- b) Apenas I e III.
- c) Apenas II e III.
- d) Apenas II e IV.
- e) Apenas III e IV.

➡️ **[Ver resposta](#2023--q52-prevenção-de-deadlock)**

---

### Questão 53 — Normalização (relação entre 2FN, 3FN e FNBC)

A normalização de esquemas de bancos de dados relacionais visa à redução da redundância de dados e à melhoria da integridade dos dados, pelo atendimento a requisitos denominados de formas normais, tais como: segunda forma normal (2NF), terceira forma normal (3NF) e forma normal de Boyce-Codd (BCNF). Um esquema de relação que atende aos requisitos de uma forma normal pode, potencialmente, atender aos requisitos de outras formas normais. Nesse sentido, se o esquema atende à:

- **I)** BCNF, então atende à 2NF.
- **II)** 2NF, então atende à 3NF.
- **III)** BCNF, então atende à 3NF.
- **IV)** 3NF, então atende à BCNF.

As alternativas verdadeiras com respeito à relação entre formas normais são:

- a) Apenas I e II.
- b) Apenas I e III.
- c) Apenas II e III.
- d) Apenas II e IV.
- e) Apenas III e IV.

➡️ **[Ver resposta](#2023--q53-formas-normais)**

---

### Questão 68 — Transações distribuídas (transação plana)

Uma transação cliente se torna distribuída se ativa operações em vários servidores diferentes, isto é, um cliente faz requisições para mais de um servidor. A transação cliente ______________ conclui cada uma de suas requisições antes de passar para a próxima. Portanto, cada transação acessa objetos dos servidores em sequência. Quando os servidores usam locks, uma transação só pode estar esperando um objeto por vez.

Assinale a alternativa que preenche corretamente a lacuna do trecho acima.

- a) plana
- b) aninhada
- c) coordenadora
- d) em duas fases
- e) hierárquica

➡️ **[Ver resposta](#2023--q68-transações-distribuídas)**

---

## 2024

> Caderno `2024/caderno_2024.pdf`. Gabarito: `2024/gabarito_2024.pdf`.

### Questão 51 — SQL (autojunção com RIGHT OUTER JOIN)

Em um banco de dados relacional, considere um esquema de relação para um conjunto de itens, que define uma hierarquia pertinente à composição de peças de uma máquina, a saber: ITEM (Id, Nome, Fk); o atributo Id é a chave primária de ITEM; o atributo Nome rotula o item; o atributo Fk é uma chave estrangeira em ITEM, que determina o item ascendente imediato na hierarquia. Em determinado momento, o conjunto de tuplas em ITEM é: (1, 'Item 1', NULL); (2, 'Item 2', 1); (3, 'Item 3', 1); (4, 'Item 4', 3). Seja uma consulta escrita em SQL, conforme apresentada abaixo:

```sql
SELECT FILHO.Id, FILHO.Nome, PAI.Id, PAI.Nome
FROM ITEM AS FILHO RIGHT OUTER JOIN ITEM AS PAI ON FILHO.Fk = PAI.Id
```

Ao executar essa consulta, a relação resultante possui:

- a) 2 tuplas.
- b) 3 tuplas.
- c) 4 tuplas.
- d) 5 tuplas.
- e) 6 tuplas.

➡️ **[Ver resposta](#2024--q51-sql--right-outer-join)**

---

### Questão 52 — Tratamento de deadlock (detecção × prevenção)

Deadlock (impasse) de transações de banco de dados ocorre quando, em um conjunto de n (n > 1) transações ativas, é caracterizado um ciclo de espera: T1 espera por T2; T2 espera por T3; ...; Tn-1 espera por Tn; e Tn espera por T1. Entre as estratégias de tratamento de deadlock a seguir, aquela que é um protocolo de detecção (em vez de prevenção) é denominada:

- a) Espera cautelosa.
- b) Grafo de espera.
- c) Sem espera.
- d) Esperar ou morrer.
- e) Ferir ou esperar.

➡️ **[Ver resposta](#2024--q52-tratamento-de-deadlock)**

---

### Questão 53 — Indexação com árvores B e B+ (ponteiros de dados)

Árvores B e B+ são árvores de busca empregadas à implementação de estruturas de indexação, conforme a literatura na área de banco de dados. Essencialmente, a pesquisa nessas árvores objetiva encontrar o(s) endereço(s) do(s) bloco(s) de dados onde estão os dados que atendem ao predicado de busca. Em outras palavras, há o ponteiro de árvore, que define a hierarquia entre os nós da árvore, e o ponteiro de dados, que possui o endereço de bloco de dados. Quanto à estrutura das árvores B e B+, é possível abstrair quatro tipos de nós:

- **I)** Nós internos na árvore B.
- **II)** Nós folha na árvore B.
- **III)** Nós internos na árvore B+.
- **IV)** Nós folha na árvore B+.

Entre os tipos apresentados, são nós que possuem ponteiros de dados:

- a) Apenas I, II e III.
- b) Apenas I, II e IV.
- c) Apenas I, III e IV.
- d) Apenas II, III e IV.
- e) I, II, III e IV.

➡️ **[Ver resposta](#2024--q53-árvores-b-e-b)**

---

## 2025

> Caderno `2025/caderno_2025.pdf`. Gabarito: `2025/gabarito_2025.pdf`.

### Questão 51 — SQL (subconsulta correlacionada com COUNT DISTINCT)

Considere o esquema de relação BEM (id, nome, valor), pertinente aos bens de uma pessoa em um banco de dados. BEM é o nome da relação; o atributo id é a chave primária; os atributos nome e valor referem-se à descrição do bem e ao valor monetário avaliado do bem, respectivamente. Seja V o conjunto de valores distintos dos bens avaliados na relação BEM, onde a cardinalidade de V é superior a 10, analise a expressão SQL abaixo:

```sql
SELECT id, nome, valor FROM BEM AS B1 WHERE 1 >= ( SELECT COUNT(DISTINCT B2.valor)
FROM BEM AS B2 WHERE B2.valor < B1.valor )
```

A execução dessa expressão resulta no(s) bem(ns) cujo valor da avaliação é igual ao

- a) maior valor em V.
- b) maior valor em V ou ao segundo maior valor em V.
- c) menor valor em V.
- d) menor valor em V ou ao segundo menor valor em V.
- e) menor valor em V ou ao maior valor em V.

> _Gabarito de 2025 não incluído neste arquivo (ver [observações](#conflitos-e-observações-de-verificação))._

---

### Questão 52 — Escalonamentos serializáveis

Sobre escalonamentos de transações de banco de dados, considere que Estado Inicial é o estado do banco de dados antes da execução do escalonamento, e Estado Final é o estado do banco de dados após a execução do escalonamento. Um escalonamento não serial S de n transações é dito serializável se:

- **I)** For equivalente em conflito a algum escalonamento serial das mesmas n transações.
- **II)** O estado final de S for o mesmo estado final de algum dos escalonamentos seriais das mesmas n transações, com relação a pelo menos um estado inicial.
- **III)** O estado final de S for o mesmo estado final de algum dos escalonamentos seriais das mesmas n transações, com relação a todos os estados iniciais.

Quais estão corretas?

- a) Apenas I.
- b) Apenas II.
- c) Apenas III.
- d) Apenas I e II.
- e) Apenas I e III.

> _Gabarito de 2025 não incluído neste arquivo (ver [observações](#conflitos-e-observações-de-verificação))._

---

### Questão 53 — Recuperação após falha (regras steal/no-steal, force/no-force)

Seja cache os buffers da memória principal mantidos pelo SGBD, o processo de recuperação após falha em geral aplica regras que determinam quando uma página do banco de dados pode ser gravada do cache para a memória secundária. Algumas dessas regras são: steal, no-steal, force e no-force. Sobre o tema, analise as assertivas abaixo e assinale a alternativa correta.

- **I)** A regra force determina que todas as páginas atualizadas por uma transação são imediatamente gravadas em memória secundária antes que a transação confirme.
- **II)** Na regra no-force, uma página atualizada por uma transação já confirmada pode ainda estar em cache quando outra transação necessitar atualizá-la.
- **III)** Na regra no-steal, operações do tipo UNDO nunca serão necessárias durante o processo de recuperação.

- a) Todas as assertivas estão corretas.
- b) Todas as assertivas estão incorretas.
- c) Apenas as assertivas I e II estão corretas.
- d) Apenas as assertivas I e III estão corretas.
- e) Apenas as assertivas II e III estão corretas.

> _Gabarito de 2025 não incluído neste arquivo (ver [observações](#conflitos-e-observações-de-verificação))._

---

### Questão 69 — Controle de concorrência otimista (transações distribuídas)

Em sistemas distribuídos, o controle de concorrência _____________ permite que as transações prossigam sem qualquer forma de verificação até que sejam concluídas. As transações são validadas antes de poderem ser confirmadas.

Assinale a alternativa que preenche corretamente a lacuna do trecho acima.

- a) por separação
- b) ordenação por carimbo de tempo
- c) por bloqueios em duas fases
- d) otimista
- e) por aninhamento

> _Gabarito de 2025 não incluído neste arquivo (ver [observações](#conflitos-e-observações-de-verificação))._

---

## Índice de anos processados

| Ano  | Caderno usado | Questões no escopo |
|------|---------------|--------------------|
| 2002 | `2002/caderno_tecnologia_2002.pdf` (fundamentos e matemática verificados: 0) | 6 (41, 42, 43, 44, 45, 57) |
| 2003 | `2003/caderno_tecnologia_2003.pdf` (fundamentos e matemática verificados: 0) | 5 (41, 42, 43, 44, 45) |
| 2004 | `2004/caderno_2004.pdf` | 5 (41, 42, 43, 44, 45) |
| 2005 | `2005/caderno_2005.pdf` | 5 (27, 41, 42, 43, 44) |
| 2006 | `2006/caderno_2006.pdf` | 5 (41, 42, 43, 44, 45) |
| 2007 | `2007/caderno_2007.pdf` | 4 (41, 42, 43, 44) |
| 2008 | 2008/caderno_2008.pdf | 2 (1, 2) |
| 2009 | 2009/caderno_2009.pdf | 4 (67, 68, 69, 70) |
| 2010 | 2010/caderno_2010.pdf | 6 (47, 48, 49, 61, 69, 70) |
| 2011 | 2011/caderno_2011.pdf | 2 (51, 53) |
| 2012 | 2012/caderno_2012.pdf | 6 (33, 34, 39, 51, 53, 56) |
| 2013 | 2013/caderno_2013.pdf | 3 (51, 53, 55) |
| 2014 | `2014/caderno_2014.pdf` | 3 (51, 52, 55) |
| 2015 | `2015/caderno_2015.pdf` | 4 (34, 51, 52, 55) |
| 2016 | `2016/caderno_2016.pdf` | 6 (29, 35, 51, 52, 55, 67) |
| 2017 | `2017/caderno_2017_tipo1.pdf` (tipo 1) | 5 (34, 35, 51, 52, 55) |
| 2018 | `2018/caderno_2018.pdf` | 4 (35, 51, 52, 55) |
| 2019 | `2019/caderno_2019.pdf` (caderno único) | 5 (34, 51, 52, 55, 64) |
| 2022 | `2022/caderno_2022.pdf` (caderno único) | 6 (35, 51, 52, 55, 64, 67) |
| 2023 | `2023/caderno_2023.pdf` (caderno único) | 6 (39, 41, 51, 52, 53, 68) |
| 2024 | `2024/caderno_2024.pdf` (caderno único; gabarito idêntico para Mestrado/Doutorado e Autoavaliação) | 3 (51, 52, 53) |
| 2025 | `2025/caderno_2025.pdf` (caderno único) | 4 (51, 52, 53, 69) |

> **Total: 99 questões** em 22 anos (2020 e 2021 não têm prova nesta pasta).

---

## Gabarito comentado

> Resolva as questões acima antes de consultar esta seção. As respostas estão agrupadas por ano.

### 2002

#### 2002 — Q41 (Restrição de integridade referencial)

**Resposta: c)** Uma restrição de integridade de chave primária em PROJ. [↩ voltar](#questão-41--restrição-de-integridade-referencial-chave-estrangeira)

> _Observação:_ A asserção exige que todo PNO de DSG exista em PROJ: é a integridade referencial (chave estrangeira) de DSG, que define estado consistente e deve ser verificada em inserções e atualizações de DSG. Ela nada diz sobre unicidade/não nulidade de PNO em PROJ (integridade de chave primária).

#### 2002 — Q42 (Normalização)

**Resposta: d)** As relações que obedecem à primeira forma normal não apresentam anomalias. [↩ voltar](#questão-42--normalização-conceitos)

> _Observação:_ Relações apenas em 1FN ainda podem ter dependências parciais e transitivas, que causam anomalias de inserção, remoção e atualização; é justamente por isso que existem 2FN, 3FN, FNBC etc.

#### 2002 — Q43 (Visões)

**Resposta: b)** Uma visão relacional é uma relação virtual que nunca é materializada. [↩ voltar](#questão-43--visões-no-modelo-relacional)

> _Observação:_ Visões podem ser materializadas (visões materializadas), armazenando fisicamente o resultado para acelerar consultas; "nunca" torna a afirmação falsa.

#### 2002 — Q44 (SQL × álgebra relacional)

**Resposta: e)** `π ENome (PROJ ⋈_PNO (EMP ⋈_ENO σ Dur>36 (π Dur (DSG))))`. [↩ voltar](#questão-44--equivalência-entre-sql-e-álgebra-relacional)

> _Observação:_ Ao projetar DSG apenas sobre Dur, perdem-se os atributos ENO e PNO, de modo que as junções por ENO e PNO deixam de ser possíveis/equivalentes. As demais expressões apenas reordenam seleções/projeções preservando os atributos de junção.

#### 2002 — Q45 (Modelo relacional × modelo de objetos)

**Resposta: a)** O relacionamento de herança é diretamente representado no modelo relacional. [↩ voltar](#questão-45--modelo-relacional--modelo-de-objetos)

> _Observação:_ O modelo relacional não possui construção nativa de herança/especialização; ela precisa ser mapeada (tabela única, uma tabela por classe etc.). No modelo de objetos a herança é direta.

#### 2002 — Q57 (Bloqueio em duas fases)

**Resposta: b)** Todas as ações de travamento (lock) ocorrem antes da primeira ação de destravamento. [↩ voltar](#questão-57--bloqueio-em-duas-fases-2pl)

> _Observação:_ O 2PL divide a transação em fase de crescimento (só adquire bloqueios) e fase de encolhimento (só libera); após o primeiro unlock nenhum novo lock pode ser obtido, o que garante serializabilidade.

### 2003

#### 2003 — Q41 (Junção externa)

**Resposta: c)** Junção externa. [↩ voltar](#questão-41--álgebra-relacional-junção-externa)

> _Observação:_ Manter departamentos sem empregados, completando com NULL os campos de Empregado, é a junção externa (à esquerda, Departamento ⟕ Empregado). A junção interna descartaria esses departamentos.

#### 2003 — Q42 (Integridade referencial)

**Resposta: e)** Sempre que uma nova linha for inserida em Departamento, deve ser garantido que o valor de Departamento.CodDepto aparece na coluna Empregado.CodDepto [↩ voltar](#questão-42--integridade-referencial-on-deleteon-update-restrict)

> _Observação:_ A chave estrangeira restringe a tabela referenciadora (Empregado) e, com RESTRICT, exclusões/alterações na referenciada. Nada obriga um departamento a ter empregados ao ser inserido.

#### 2003 — Q43 (Formas normais)

**Resposta: a)** A tabela encontra-se na primeira forma normal, mas não na segunda forma normal. [↩ voltar](#questão-43--dependências-funcionais-e-formas-normais)

> _Observação:_ CodAluno → NomeAluno e CodDisciplina → NomeDisciplina são dependências parciais da chave composta, violando a 2FN (há ainda a transitiva CodNota → DescricaoNota, que violaria a 3FN).

#### 2003 — Q44 (GROUP BY/HAVING)

**Resposta: b)** Para cada departamento que tem mais que dois empregados e cuja média salarial é maior que 40, obter o código de departamento, seguido do nome do departamento, seguido da soma dos salários dos empregados do departamento. [↩ voltar](#questão-44--sql-com-group-by-e-having)

> _Observação:_ O agrupamento é por departamento; HAVING filtra grupos com COUNT(*) > 2 (mais de dois empregados) e AVG(Salario) > 40; cada grupo gera uma única linha com a soma dos salários.

#### 2003 — Q45 (Índice árvore B composto)

**Resposta: b)** Apenas as afirmativas 1), 2), 3) e 4) estão corretas [↩ voltar](#questão-45--índice-em-árvore-b-sobre-chave-composta)

> _Observação:_ Um índice sobre (CodEmp, CodDepto) serve para buscas pelo prefixo (CodEmp, ou CodEmp+CodDepto), mas não para busca só por CodDepto. A árvore B é balanceada (custo de acesso semelhante a qualquer folha) e é adequada a muitas inserções/remoções, pois se reorganiza localmente (splits/merges), sem reorganizações globais — logo 5) é falsa.

### 2004

#### 2004 — Q41 (Departamentos sem empregados)

**Resposta: c)** `(SELECT NomeDepto FROM Departamento D) EXCEPT (SELECT NomeDepto FROM Departamento D, Empregado E WHERE D.CodDepto=E.CodDepto)`. [↩ voltar](#questão-41--sql-departamentos-sem-empregados-except)

> _Observação:_ A diferença retira do conjunto de todos os departamentos aqueles que aparecem na junção com Empregado. (a) nunca retorna linhas (junção interna não gera CodEmp nulo), (b) e (e) retornam os departamentos COM empregados, (d) gera pares quaisquer com códigos diferentes.

#### 2004 — Q42 (ER → relacional, auto-relacionamento n:n)

**Resposta: a)** Peca (CodPeca, NomePeca, PesoPeca); Composicao (CodPecaComposto, CodPecaComponente, Quantidade), com chave primária composta pelos dois códigos, ambos referenciando Peca. [↩ voltar](#questão-42--mapeamento-er--relacional-auto-relacionamento-nn)

> _Observação:_ Relacionamento n:n vira tabela própria cuja chave é a combinação das chaves das entidades participantes (aqui, duas vezes Peca em papéis diferentes). Na alternativa c) a chave é só CodPecaComposto, o que permitiria apenas um componente por composto (1:n).

#### 2004 — Q43 (Junção interna)

**Resposta: a)** Concatenar cada linha da tabela A com cada linha da tabela B sempre que o critério de junção C for verdadeiro. Linhas de A e B para as quais o critério de junção não é verdadeiro não aparecem no resultado. [↩ voltar](#questão-43--álgebra-relacional-junção-interna)

> _Observação:_ b) descreve a junção externa à esquerda, d) o produto cartesiano e e) a união.

#### 2004 — Q44 (WHERE × HAVING)

**Resposta: e)** Para departamentos com mais que 20 empregados que tenham salário maior que 300, obter o código do departamento e a média salarial dos empregados do departamento que ganham mais que 300. [↩ voltar](#questão-44--sql-where--having-com-agregação)

> _Observação:_ O WHERE filtra as linhas (salário > 300) antes do agrupamento; assim, COUNT(*) conta e AVG calcula apenas sobre os empregados com salário > 300.

#### 2004 — Q45 (ACID)

**Resposta: b)** Somente as afirmativas I) e IV) são corretas. [↩ voltar](#questão-45--transações-propriedades-acid-isolamento-e-durabilidade)

> _Observação:_ Isolamento: alterações de T não são visíveis a outras até T terminar. Durabilidade: efeitos de uma transação efetivada (COMMIT) persistem e não são perdidos. II descreve bloqueio exclusivo (mecanismo, não definição) e III ignora transações não efetivadas, que podem ser desfeitas.

### 2005

#### 2005 — Q27 (Árvore B de ordem n)

**Resposta: d)** As características (I), (II), (III) e (IV) são verdadeiras. [↩ voltar](#questão-27--árvore-b-de-ordem-n-propriedades)

> _Observação:_ Na definição de Bayer–McCreight (usada em livros como Wirth/Ziviani), uma árvore B de ordem n tem no máximo 2n e, exceto a raiz, no mínimo n chaves por página; páginas internas com m chaves têm m+1 filhos; todas as folhas estão no mesmo nível.

#### 2005 — Q41 (FNBC, 3FN e DMV)

**Resposta: e)** Uma dependência funcional multivalorada na relação R, na forma X ↠ Y, é dita trivial se Y ⊆ X ou XY = R [↩ voltar](#questão-41--formas-normais-fnbc-3fn-e-dependências-multivaloradas)

> _Observação:_ É a definição de DMV trivial. (a) é falsa (toda FNBC está na 3FN); (b) é falsa (uma única chave não impede dependências de não-chave para não-chave); (c) é falsa (3FN com chaves simples implica FNBC); (d) é falsa por omitir o caso Y ⊆ X.

#### 2005 — Q42 (Operações de álgebra relacional)

**Resposta: b)** Junção Natural de Pessoa, Trabalha e Firma. [↩ voltar](#questão-42--álgebra-relacional-operações-necessárias-a-uma-consulta)

> _Observação:_ A profissão está em Pessoa e o nome da firma em Firma; o vínculo é Trabalha. É preciso juntar as três relações (por CPF e CGC), além de seleção (nome = X) e projeção (Profissao).

#### 2005 — Q43 (Custo de E/S com índice)

**Resposta: b)** A consulta C2 porque pode ser processada diretamente via índice de CPF para acessar Pessoa. [↩ voltar](#questão-43--processamento-de-consultas-e-uso-de-índices-custo-de-es)

> _Observação:_ C2 é uma seleção por igualdade sobre a chave com índice: poucos acessos (percorrer o índice e ler uma página). C1 e C3 exigem varrer praticamente toda a relação; C4 exige varrer Trabalha.

#### 2005 — Q44 (2PL e deadlock)

**Resposta: c)** Somente (II) e (III) [↩ voltar](#questão-44--controle-de-concorrência-2pl-e-deadlock)

> _Observação:_ T1 libera C (unlock) e depois pede lockW(B): viola o 2PL. Além disso, T1 espera B (com bloqueio de leitura de T2) e T2 espera A (com bloqueio de leitura de T1): espera circular, ou seja, deadlock.

### 2006

#### 2006 — Q41 (Operadores da álgebra relacional)

**Resposta: d)** A aplicação das operações de UNIÃO e INTERSEÇÃO requerem que as relações envolvidas sejam compatíveis quanto à união. [↩ voltar](#questão-41--operadores-da-álgebra-relacional)

> _Observação:_ União/interseção/diferença exigem mesmo grau e domínios compatíveis. Seleção escolhe linhas (não colunas) e pode retornar todas as tuplas; projeção pode reduzir o número de tuplas (elimina duplicatas); a junção é subconjunto do produto cartesiano.

#### 2006 — Q42 (Cálculo relacional)

**Resposta: a)** "Quais são os nomes dos empregados que trabalham na cidade em que moram?" [↩ voltar](#questão-42--cálculo-relacional-de-tuplas)

> _Observação:_ A expressão liga o empregado e à empresa a por meio de Trabalha e exige e.cidade = a.cidade; o atributo rg-gerente não é usado.

#### 2006 — Q43 (Junção por laço aninhado em blocos)

**Resposta: e)** 700 [↩ voltar](#questão-43--custo-de-junção-por-laço-aninhado-em-blocos)

> _Observação:_ A ocupa 1000/5 = 200 páginas e B, 800/16 = 50 páginas. Com 22 páginas, 20 ficam para blocos de A (uma para B e uma para a saída): ⌈200/20⌉ = 10 blocos. Custo = 200 + 10 × 50 = 700.

#### 2006 — Q44 (Isolamento e ACID)

**Resposta: b)** Apenas I e II são verdadeiras. [↩ voltar](#questão-44--transações-níveis-de-isolamento-e-propriedades-acid)

> _Observação:_ I lista os quatro níveis de isolamento do padrão SQL; II é correto (o gerenciador de recuperação usa o log para garantir atomicidade e durabilidade). III é falsa: o "I" de ACID é Isolamento, não Integridade.

#### 2006 — Q45 (HAVING com ALL)

**Resposta: e)** Nenhuma das afirmativas acima está correta. [↩ voltar](#questão-45--sql-having-com-subconsulta-e-all)

> _Observação:_ `AVG(...) > ALL (subconsulta)` seleciona departamentos cuja MÉDIA salarial é maior que TODOS os salários individuais de vendas (isto é, maior que o maior salário de vendas), o que não corresponde a a), b) nem c).

### 2007

#### 2007 — Q41 (Otimização de consultas)

**Resposta: c)** Seleção de linhas em cursos em que nome-curso = "Computação", projeção do resultado sobre código-curso, junção com alunos, projeção do resultado sobre nome-aluno. [↩ voltar](#questão-41--otimização-de-consultas-ordem-de-seleção-projeção-e-junção)

> _Observação:_ Heurística de otimização: aplicar seleções e projeções o mais cedo possível, reduzindo o tamanho das relações intermediárias antes da junção. e) é incorreta, pois nome-aluno não está em CURSOS.

#### 2007 — Q42 (Recuperação UNDO/REDO)

**Resposta: a)** VIII, V e II. [↩ voltar](#questão-42--recuperação-após-falha-log-checkpoint-undoredo)

> _Observação:_ T2 efetivou antes do checkpoint (suas alterações já foram gravadas): nada a fazer. T3 iniciou e efetivou após o checkpoint: REDO. T1 não efetivou até a falha: UNDO.

#### 2007 — Q43 (2PC)

**Resposta: e)** avisar a todos os nodos participantes para não completarem a transação. [↩ voltar](#questão-43--bd-distribuído-protocolo-de-efetivação-em-duas-fases-2pc)

> _Observação:_ No 2PC, basta um voto negativo na fase de preparação para o coordenador decidir abortar globalmente (atomicidade distribuída).

#### 2007 — Q44 (Chaves candidatas)

**Resposta: b)** S2 e S3 são chaves candidatas de R. [↩ voltar](#questão-44--dependências-funcionais-e-chaves-candidatas)

> _Observação:_ E e F não aparecem em nenhum lado direito, logo pertencem a toda chave; {E,F}⁺ = {E,F,C,B}. {D,E,F}⁺: E→C, C→B, CDE→A ⇒ todos. {A,E,F}⁺: A→D, E→C, C→B ⇒ todos. Ambas são mínimas. S1 não contém F, logo não é chave.

### 2008

#### 2008 — Q1 (Mapeamento do modelo E-R para tabelas relacionais)

**Resposta: b)** ARTISTAS (<ins>cod-art</ins>, nome, gênero); PARTICIPANTES (<ins>cod-art</ins>, <ins>cod-disco</ins>); DISCOS (<ins>cod-disco</ins>, título, data, cod-grav, estúdio); GRAVADORA (<ins>cod-grav</ins>, nome-grav). [↩ voltar](#questão-1--mapeamento-do-modelo-e-r-para-tabelas-relacionais)

> _Observação:_ o relacionamento N:M PARTICIPANTES vira uma tabela própria, com chave composta (cod-art, cod-disco). Já o relacionamento 1:N PRODUÇÃO não precisa de tabela: a chave da GRAVADORA (lado 1) vai como chave estrangeira cod-grav para DISCOS (lado N), junto com o atributo do relacionamento (estúdio). nome-grav fica só em GRAVADORA; repeti-lo em DISCOS, como faz a alternativa c), criaria dependência transitiva.

#### 2008 — Q2 (Propriedades ACID de transações)

**Resposta: e)** Isolamento e Durabilidade. [↩ voltar](#questão-2--propriedades-acid-de-transações)

> _Observação:_ em I, T2 lê o valor de A gravado por T1 antes de T1 terminar (leitura suja). Como T1 é abortada depois, T2 enxergou um efeito intermediário de outra transação, o que viola o isolamento. Em II, a transação foi confirmada ao usuário, mas suas alterações se perderam na falha, o que viola a durabilidade.

### 2009

#### 2009 — Q67 (Normalização 2FN/3FN)

**Resposta: b)** Todas as três relações R1, R2 e R3 encontram-se na segunda forma normal (2FN). [↩ voltar](#questão-67--normalização-2fn3fn-e-dependências-funcionais)

> _Observação:_ Emp tem chave composta (CodEmp, CodDept, CodMaq) e atributos que dependem só de parte dela (por exemplo, CodEmp → Nome), então não está na 2FN; isso elimina a). R1, R2 e R3 têm chave primária de um único atributo, logo não existe dependência parcial e todas estão na 2FN. Por isso c) é falsa ("somente R1 e R3"). d) também é falsa: R2 e R3 estão na 3FN, e não só R3.

#### 2009 — Q68 (Operações da álgebra relacional)

**Resposta: d)** JOIN constrói uma relação a partir de duas relações específicas, consistindo em todas as possibilidades de pares de tuplas, uma de cada uma das relações específicas. [↩ voltar](#questão-68--operações-da-álgebra-relacional)

> _Observação:_ formar todos os pares possíveis de tuplas é o produto cartesiano (TIMES). A junção combina apenas os pares que satisfazem a condição de junção, ou seja, é um produto cartesiano seguido de seleção.

#### 2009 — Q69 (Mapeamento E-R 1:N)

**Resposta: e)** Aluno (<ins>registroAcad</ins>, nomeAluno, nomeCurso); Curso (<ins>nomeCurso</ins>). [↩ voltar](#questão-69--mapeamento-de-diagrama-e-r-relacionamento-1n-para-tabelas)

> _Observação:_ cada aluno estuda exatamente um curso, e um curso tem zero ou mais alunos: é um relacionamento 1:N. Basta uma tabela por entidade, com a chave do lado 1 (nomeCurso) como chave estrangeira no lado N (Aluno). Uma tabela Estuda separada não é estritamente necessária.

#### 2009 — Q70 (SQL com subconsulta AVG)

**Resposta: c)** Mercado Fácil/Barbeador/18,4; Mercado Fácil/Caneta/0,92; Lojas Livres/Escova/8,8; Lojas Cacique/Pente/9. [↩ voltar](#questão-70--sql-junção-subconsulta-com-avg-e-order-by)

> _Observação:_ a média dos descontos é (10+12+8+6+0)/5 = 7,2. Só C001 (10), C002 (12) e C003 (8) ficam acima dela. Ordenando por NOME, a sequência é Barbeador, Caneta, Escova, Pente. Os preços finais são 20·0,92 = 18,4; 1·0,92 = 0,92; 10·0,88 = 8,8; 10·0,90 = 9.

### 2010

#### 2010 — Q47 (Índices)

**Resposta: b)** Somente as afirmativas II e IV são corretas. [↩ voltar](#questão-47--índices-densos-esparsos-primários-e-secundários)

> _Observação:_ I troca as definições: o índice **denso** tem uma entrada por valor de chave, e o **esparso** só para alguns valores. III também inverte os papéis: um arquivo tem no máximo um índice primário/de agrupamento, ligado à ordenação física, e pode ter vários índices secundários. II e IV estão corretas.

#### 2010 — Q48 (Organização de arquivos)

**Resposta: d)** Somente as afirmativas I, II e IV são corretas. [↩ voltar](#questão-48--organização-de-arquivos-sequencial-hashing-heap)

> _Observação:_ III é falsa. Campos repetidos, campos de tamanho variável e vários tipos de registro no mesmo arquivo são justamente o que leva ao uso de registros de tamanho **variável**, e não fixo.

#### 2010 — Q49 (Árvore B)

**Resposta: a)** O particionamento de nós em uma Árvore B ocorre quando um registro precisa ser inserido em um nó com 2m registros. [↩ voltar](#questão-49--árvore-b-particionamento-de-nós)

> _Observação:_ o split acontece quando o nó já está cheio (2m registros) e recebe mais um. O registro do meio sobe para o pai. A altura só aumenta quando o split chega à raiz, por isso e) é falsa.

#### 2010 — Q61 (SQL e divisão relacional)

**Resposta: b)** Somente as afirmativas I e IV são corretas. [↩ voltar](#questão-61--sql-not-exists--minus-e-divisão-relacional)

> _Observação:_ para cada aluno, a consulta verifica se o conjunto "disciplinas do depto. 5 MINUS disciplinas em que o aluno está matriculado" é vazio. Ela retorna, portanto, os alunos matriculados em **todas** as disciplinas do departamento 5. Esse é o padrão clássico de divisão relacional em SQL (NOT EXISTS ... MINUS/EXCEPT). O EXISTS final evita que todos os alunos sejam retornados quando o departamento 5 não tem disciplinas.

#### 2010 — Q69 (SQL com GROUP BY/HAVING)

**Resposta: e)** Na consulta do item I, para cada departamento que tenha mais de cinco empregados, a consulta retorna o número do departamento e o número dos empregados que recebem mais de 40 mil reais. Na consulta do item II, para cada departamento, a consulta retorna o número do departamento, o número de empregados que nele trabalham e a média de seus salários. [↩ voltar](#questão-69--sql-group-by-having-e-subconsulta)

> _Observação:_ em I, a subconsulta seleciona os departamentos com mais de 5 empregados. A consulta externa conta, por departamento, apenas os empregados com salário acima de 40000. Em II, o agrupamento é por departamento e devolve COUNT(*) e AVG(SALARIO), que é média e não soma.

#### 2010 — Q70 (Normalização)

**Resposta: d)** Somente as afirmativas I, II e III são corretas. [↩ voltar](#questão-70--normalização-1fn-2fn-3fn-dependências-parcial-e-transitiva)

> _Observação:_ IV troca as definições. Dependência **parcial** é quando um atributo depende de apenas parte de uma chave composta. Dependência **transitiva** é quando um atributo não chave depende de outro atributo não chave.

### 2011

#### 2011 — Q51 (Consultas SQL equivalentes)

**Resposta: e)** Apenas as consultas C1, C2 e C3 são equivalentes. [↩ voltar](#questão-51--sql-consultas-equivalentes-max-all-minus)

> _Observação:_ C1 tira de todos os empregados aqueles que ganham menos que algum outro, e sobra quem tem o maior salário. C2 (= MAX) e C3 (>= ALL) também retornam quem tem o maior salário. C4 retorna quem ganha mais que algum outro, ou seja, todos exceto os de menor salário. Isso assume salários não nulos: com NULL, C3 pode não retornar nada.

#### 2011 — Q53 (Serializabilidade de conflito e de visão)

**Resposta: e)** Somente as afirmativas II, III e IV são corretas. [↩ voltar](#questão-53--escalonamentos-serializabilidade-de-conflito-e-de-visão)

> _Observação:_ em S1, todos os conflitos vão de T1 para T2. O grafo de precedência é acíclico, então S1 é serializável por conflito e, portanto, também por visão. Em S2, R1(A) antes de W2(A) gera a aresta T1→T2, e W2(A) antes de W1(A) gera T2→T1. Há ciclo, logo S2 não é serializável por conflito. Ainda assim, S2 é equivalente por visão à execução serial T1, T2, T3: T1 lê o valor inicial e T3 faz a última escrita. São escritas cegas.

### 2012

#### 2012 — Q33 (Métodos de acesso a arquivos)

**Resposta: e)** O método de acesso sequencial é simples, pois consiste em acessar os dados na ordem em que estão armazenados, porém não é o método mais rápido. [↩ voltar](#questão-33--métodos-de-acesso-a-arquivos-sequencial-e-direto)

> _Observação:_ o acesso sequencial percorre os registros na ordem física em que estão armazenados. É simples, mas lento para localizar um registro específico. As demais alternativas trocam as características do acesso sequencial com as do acesso direto ou indexado.

#### 2012 — Q34 (Índices densos e esparsos)

**Resposta: d)** Somente as afirmativas I, II e III são corretas. [↩ voltar](#questão-34--arquivos-indexados-índices-densos-e-esparsos)

> _Observação:_ o índice esparso tem menos entradas que o denso, então ocupa **menos** espaço, e IV é falsa. Em compensação, a busca com índice denso costuma ser mais rápida (III).

#### 2012 — Q39 (Pesquisa em arquivos)

**Resposta: c)** Para a pesquisa binária funcionar, o arquivo precisa estar ordenado de acordo com o campo de busca. [↩ voltar](#questão-39--pesquisa-sequencial-e-binária-em-arquivos)

> _Observação:_ a pesquisa binária só funciona com o arquivo ordenado pelo campo usado na busca. A pesquisa sequencial (linear) funciona com o arquivo em qualquer ordem.

#### 2012 — Q51 (Mapeamento E-R 1:N em 3FN)

**Resposta: c)** EntA (<ins>idA</ins>, atrib1, atrib2), EntB (<ins>idB</ins>, atrib3, <ins>idA</ins>). [↩ voltar](#questão-51--mapeamento-e-r-relacionamento-1n-para-o-modelo-relacional-em-3fn)

> _Observação:_ no relacionamento 1:N, a chave do lado 1 (idA) entra como chave estrangeira na tabela do lado N (EntB). Como cada EntB tem exatamente um EntA (participação total), não é preciso tabela intermediária. O caderno sublinha idA em EntB, provavelmente para indicar a chave estrangeira.

#### 2012 — Q53 (Junção em SQL)

**Resposta: e)** As consultas C1 e C2 são equivalentes e retornam o nome e o salário dos chefes dos departamentos. [↩ voltar](#questão-53--sql-junção-theta-join-e-inner-join)

> _Observação:_ C1 (junção na cláusula WHERE) e C2 (INNER JOIN ... ON) expressam a mesma junção com o mesmo filtro. C3 é sintaticamente inválida, porque não há tabelas no FROM.

#### 2012 — Q56 (Grafo de precedência)

**Resposta: a)** É serializável. [↩ voltar](#questão-56--grafo-de-precedência-e-serializabilidade)

> _Observação:_ o grafo de precedência não tem ciclos, então a agenda é serializável por conflito. Uma ordem serial equivalente é a ordenação topológica T1, T2, T3, T4, T5, T6. A alternativa e) também descreve uma consequência verdadeira; ver as notas.

### 2013

#### 2013 — Q51 (Autojunção em SQL)

**Resposta: b)** `SELECT M1.nome, M1.crm, M2.crm FROM Medicos M1 JOIN Medicos M2 ON M1.nome = M2.nome WHERE M1.crm > M2.crm ORDER BY M1.nome;` [↩ voltar](#questão-51--sql-autojunção-self-join-para-encontrar-homônimos)

> _Observação:_ a autojunção por nome com M1.crm > M2.crm devolve cada par de homônimos uma única vez, ordenado por nome. As outras alternativas falham: a) e e) usam colunas inexistentes (crm1, crm2) e GROUP BY em vez de ORDER BY. c) referencia M2.crm fora do escopo da subconsulta. d) usa NATURAL JOIN, que junta por todas as colunas comuns, inclusive crm, e então M1.crm > M2.crm nunca é verdadeiro.

#### 2013 — Q53 (Arquitetura de SGBD)

**Resposta: a)** Somente as afirmativas I e II são corretas. [↩ voltar](#questão-53--arquitetura-de-sgbd-conflitos-recuperação-aries-bloqueios-e-acid)

> _Observação:_ III é falsa porque bloqueios compartilhados permitem que várias transações leiam o mesmo item ao mesmo tempo; só o bloqueio exclusivo impede o acesso concorrente. IV é falsa porque ACID significa Atomicidade, Consistência, Isolamento e Durabilidade, e essas são propriedades das transações, não um mecanismo de controle de concorrência.

#### 2013 — Q55 (Entidade fraca e atributo multivalorado)

**Resposta: a)** V, V, F, V, F. [↩ voltar](#questão-55--mapeamento-e-r-entidade-fraca-e-atributo-multivalorado)

> _Observação:_ a entidade fraca Telefone vira uma tabela cuja chave primária é (CRM, número), com CRM como chave estrangeira para Médico. O relacionamento identificador 1:N não gera tabela própria. O atributo multivalorado especialidade vai para uma tabela separada, com chave estrangeira para Médico.
### 2014

#### 2014 — Q51 (Fundamentos de banco de dados)

**Resposta: a)** Considerando uma aplicação em C++ que utiliza um SGBD orientado a objetos, um objeto é considerado persistente se sobrevive ao término da execução, podendo ser recuperado posteriormente por outro programa C++. [↩ voltar](#questão-51--fundamentos-de-banco-de-dados-sgbd-restrições-gatilhos-impedância)

> _Observação:_ (b) descreve integridade referencial, não restrição de chave. (c) descreve o otimizador de consultas, não o buffer. (d) descreve um gatilho (trigger), não hashing. (e) a divergência de impedância ocorre entre o modelo relacional (conjuntos de tuplas) e as estruturas da linguagem hospedeira. Nos SGBDs OO ela é justamente minimizada.

#### 2014 — Q52 (SGBDs cliente/servidor)

**Resposta: e)** Somente as afirmativas II, III e IV são corretas. [↩ voltar](#questão-52--sgbds-em-arquitetura-clienteservidor-odbc-jdbc-três-camadas)

> _Observação:_ I é falsa: o padrão de conectividade para Java é o JDBC (não "ODBJ"). II, III e IV seguem a descrição do Elmasri/Navathe sobre ODBC e a arquitetura de três camadas.

#### 2014 — Q55 (SQL: DDL e tipos)

**Resposta: b)** V, F, V, V, F. [↩ voltar](#questão-55--sql-ddl-e-tipos-de-dados-esquema-visões-domínios-unique-blob)

> _Observação:_ CREATE VIEW cria tabelas virtuais, que não são tabelas de base armazenadas (F). BLOB guarda grandes valores binários. Para textos longos o tipo é CLOB (CHARACTER LARGE OBJECT) (F). As demais afirmativas são verdadeiras.

### 2015

#### 2015 — Q34 (Índices)

**Resposta: b)** secundário sobre um campo não chave de um arquivo de dados implica que vários registros podem ter o mesmo valor para o campo de indexação. Esse índice pode ser denso, com várias entradas no índice com o mesmo valor, uma para cada registro. [↩ voltar](#questão-34--índices-densos-esparsos-primários-secundários)

> _Observação:_ (a) inverte as definições de denso e esparso. (c) com uma entrada por registro, o índice é denso, não esparso. (d) há no máximo um índice primário (ordenação física) e podem existir vários secundários. (e) descreve o comportamento de um índice denso.

#### 2015 — Q51 (Consulta SQL com GROUP BY/HAVING)

**Resposta: d)** junção de PACIENTE, MEDICO, MEDICAMENTO, CONSULTA e PRESCRICAO com `WHERE V.NOME = W.NOME GROUP BY Y.CPF, Y.CRM, X.CODIGO, X.NOME HAVING COUNT(*) > 1`. [↩ voltar](#questão-51--consulta-sql-com-junções-group-by-e-having)

> _Observação:_ Agrupar por paciente, médico e medicamento e exigir `COUNT(*) > 1` dá "mais de uma prescrição do mesmo medicamento pelo mesmo médico ao mesmo paciente". (b) não tem HAVING. (a) e (c) contam sem agrupar por médico e paciente e usam limiares errados. (e) usa NATURAL JOIN, que também casaria colunas homônimas como Nome e Sexo, e agrupa só por medicamento.

#### 2015 — Q52 (Prevenção de deadlock)

**Resposta: c)** espera-cautelosa (*cautious-waiting*). [↩ voltar](#questão-52--prevenção-de-deadlock-em-transações-espera-cautelosa)

> _Observação:_ Na espera cautelosa, se Tj (que detém o bloqueio) não estiver bloqueada, Ti espera. Caso contrário, Ti é abortada. O protocolo não usa timestamps. Wait-die e wound-wait usam timestamps. Timeout e o grafo wait-for não são protocolos de prevenção.

#### 2015 — Q55 (Recuperação baseada em log)

**Resposta: a)** após a gravação do commit da transação no log, e antes da gravação do commit da transação no log. [↩ voltar](#questão-55--recuperação-baseada-em-log-no-undoredo-e-undono-redo)

> _Observação:_ NO-UNDO/REDO é a atualização adiada: nada vai ao BD antes do commit, então nunca há o que desfazer. UNDO/NO-REDO é a atualização imediata com todas as escritas forçadas ao BD antes do commit, então nunca há o que refazer.

### 2016

#### 2016 — Q29 (Organização de arquivos)

**Resposta: d)** armazenados em ordem da chave de busca, enquanto a Heap file mantém registros distribuídos aleatoriamente nas páginas. [↩ voltar](#questão-29--organização-de-arquivos-heap-ordenado-hash)

> _Observação:_ Na classificação de Ramakrishnan, o heap file guarda os registros sem ordem, o sorted file os guarda ordenados pela chave de busca e o hashed file os distribui em buckets por uma função hash.

#### 2016 — Q35 (Tipos de índice)

**Resposta: e)** O tipo de índice secundário (não chave) possui número de registros, no caso de incluir entradas de índice duplicadas com um mesmo valor K(i) – um para cada valor, e, assim, é um índice denso. [↩ voltar](#questão-35--tipos-de-índice-número-de-entradas-e-densidade)

> _Observação:_ Pela tabela de Elmasri/Navathe: o primário tem uma entrada por bloco e é não denso. O de agrupamento tem uma entrada por valor distinto e é não denso. O secundário de chave tem uma entrada por registro e é denso. O secundário não chave tem uma entrada por registro (denso) ou uma por valor distinto com indireção (não denso). Por isso (d) erra ao chamar o segundo caso de denso.

#### 2016 — Q51 (Escalonamentos e recuperabilidade)

**Resposta: b)** Apenas IV. [↩ voltar](#questão-51--escalonamentos-e-recuperabilidade-estrito-sem-aborto-em-cascata)

> _Observação:_ A hierarquia é estrito ⊂ sem aborto em cascata ⊂ recuperável. Escalonamentos estritos podem ser não seriais (I F). Nem todo escalonamento sem cascata é estrito (II F). Um escalonamento não serial pode evitar aborto em cascata (III F). Todo escalonamento serial é recuperável (IV V).

#### 2016 — Q52 (Chave estrangeira)

**Resposta: a)** Apenas I e II. [↩ voltar](#questão-52--restrições-de-chave-estrangeira-integridade-referencial)

> _Observação:_ Uma chave estrangeira pode repetir valores e, se a definição permitir, ser nula. Ela referencia uma única relação (III F). Um valor não nulo tem de existir na chave referenciada (V F). O gabarito também considera IV falsa.

#### 2016 — Q55 (2PL)

**Resposta: c)** 2PL Conservador. [↩ voltar](#questão-55--bloqueio-em-duas-fases-2pl-conservador)

> _Observação:_ No 2PL conservador (estático), a transação obtém todos os bloqueios antes de começar. Se algum não estiver disponível, ela não bloqueia nada e espera, o que impede deadlock. As variantes estrita e rigorosa garantem escalonamentos estritos, mas não evitam deadlock.

#### 2016 — Q67 (Transações e controle de concorrência)

**Resposta: a)** V – F – F – V. [↩ voltar](#questão-67--transações-e-controle-de-concorrência-otimista-pessimista-2pl-estrito)

> _Observação:_ A segunda afirmativa descreve o controle otimista, não o pessimista. A validação backward compara a transação com as transações sobrepostas já validadas. O cancelamento repetido é inanição (starvation). A primeira e a quarta seguem Coulouris et al.

### 2017

#### 2017 — Q34 (Arquivos hash)

**Resposta: d)** O hashing extensível possui um diretório com profundida global d, que corresponde aos d dígitos mais significativos de um valor de hash. Já cada bucket possui profundidade local d' possivelmente distinta dos demais buckets, tal que d<=d'. [↩ voltar](#questão-34--arquivos-hash-e-hashing-extensível)

> _Observação:_ A alternativa é a INCORRETA porque a profundidade local nunca excede a global. O correto é d' ≤ d.

#### 2017 — Q35 (Organização primária de arquivos)

**Resposta: e)** V – F – V – F. [↩ voltar](#questão-35--organização-primária-de-arquivos-heap-e-ordenado)

> _Observação:_ Em arquivo ordenado, a busca pela chave de ordenação também é eficiente em consultas por intervalo, não só por igualdade (2ª F). Pesquisa binária exige arquivo ordenado, e em heap a busca é linear (4ª F). O arquivo de overflow/transação desordenado junto ao arquivo mestre é a técnica clássica (3ª V).

#### 2017 — Q51 (Características de relações)

**Resposta: e)** V – V – F. [↩ voltar](#questão-51--características-de-relações-no-modelo-relacional)

> _Observação:_ Pela definição de Elmasri/Navathe, a relação é um conjunto de tuplas (sem ordem) e cada tupla é uma lista ordenada de valores. Não há exigência de que a chave primária ocupe as primeiras posições.

#### 2017 — Q52 (Segurança multinível)

**Resposta: c)** poli-instanciação e filtragem. [↩ voltar](#questão-52--segurança-multinível-em-bd-poli-instanciação-e-filtragem)

> _Observação:_ Na poli-instanciação, várias tuplas com a mesma chave aparente existem em níveis de classificação diferentes. Na filtragem, uma tupla de nível alto é armazenada e as visões de nível inferior são derivadas dela, com valores mascarados.

#### 2017 — Q55 (NULL e lógica de três valores)

**Resposta: d)** um, dois e um. [↩ voltar](#questão-55--sql-valores-null-e-lógica-de-três-valores)

> _Observação:_ C1: só (12,15,5100) dá verdadeiro. C2: (12,15,…) e (13,NULL,3500) dão verdadeiro, (14,NULL,NULL) dá desconhecido e (15,12,NULL) dá falso OR desconhecido = desconhecido. C3: só (15,12,NULL) dá verdadeiro, pois 15<12 é falso. As tuplas com at2 NULL dão desconhecido.

### 2018

#### 2018 — Q35 (Árvores B+)

**Resposta: e)** V – F – V. [↩ voltar](#questão-35--árvores-b-como-índice)

> _Observação:_ Na árvore B+, só as folhas têm ponteiros para os registros, e os nós internos guardam apenas chaves de roteamento (2ª F). Essas chaves repetem valores que aparecem nas folhas, e as folhas são encadeadas.

#### 2018 — Q51 (Consultas correlacionadas)

**Resposta: d)** `SELECT DISTINCT Salario FROM EMPRESA AS E WHERE EXISTS (SELECT * FROM EMPRESA AS I WHERE I.Salario > E.Salario)` [↩ voltar](#questão-51--sql-consultas-aninhadas-correlacionadas-all-any-exists)

> _Observação:_ `> ALL` sobre a própria tabela nunca é satisfeito, pois o salário não é maior que ele mesmo. Q se reduz a `SALARIO < ANY (...)`, ou seja, os salários para os quais existe algum salário maior. É exatamente o EXISTS com `I.Salario > E.Salario`.

#### 2018 — Q52 (Cópia distinguida em BD distribuídos)

**Resposta: c)** F – F – V – F – F. [↩ voltar](#questão-52--bd-distribuídos-controle-de-concorrência-por-cópia-distinguida)

> _Observação:_ As solicitações de bloqueio são enviadas ao site da cópia distinguida, não desviadas dele. No site primário, ter um read_lock não obriga a atualizar as cópias. O site de backup melhora a recuperação, não a sobrecarga. A cópia primária distribui a carga e tem maior confiabilidade e disponibilidade que o site primário (Elmasri/Navathe).

#### 2018 — Q55 (Shadow paging)

**Resposta: a)** O uso de logs e checkpoints são dispensáveis no contexto multiusuário com transações concorrentes. [↩ voltar](#questão-55--recuperação-paginação-de-sombra-shadow-paging)

> _Observação:_ A alternativa é a INCORRETA porque a paginação de sombra dispensa log apenas em ambiente monousuário. Com transações concorrentes, logs e checkpoints continuam necessários.
### 2019

#### 2019 — Q34 (Estruturas de busca de registros por chave)

**Resposta: b)** F – V – F. [↩ voltar](#questão-34--estruturas-de-busca-de-registros-por-chave-hash-árvores-digitais-árvores-binárias)

> _Observação:_ Hash não garante "no máximo um acesso" (colisões exigem acessos adicionais); árvores digitais (tries) decompõem a chave e suportam busca por prefixo; uma árvore binária de pesquisa degenerada tem busca O(n), não sendo "sempre" melhor que busca binária em lista ordenada.

#### 2019 — Q51 (Ordenação por timestamp)

**Resposta: e)** `(not (r_ts(x) > ts(T))) and not ((w_ts(x) > ts(T)))`. [↩ voltar](#questão-51--controle-de-concorrência-por-ordenação-de-timestamp)

> _Observação:_ No protocolo básico, `write(x)` de T é rejeitado (T aborta) se `r_ts(x) > ts(T)` ou `w_ts(x) > ts(T)`; para gravar sem abortar, ambas as condições devem ser falsas.

#### 2019 — Q52 (Mineração de dados)

**Resposta: b)** Agrupamento k-means. [↩ voltar](#questão-52--mineração-de-dados-agrupamento-não-supervisionado)

> _Observação:_ k-means é um algoritmo de agrupamento (clustering), isto é, particionamento não supervisionado; crescimento/árvore de padrões frequentes (FP-growth/FP-tree) e associação referem-se a regras de associação.

#### 2019 — Q55 (ARIES)

**Resposta: a)** F – V – V – F. [↩ voltar](#questão-55--recuperação-após-falha-algoritmo-aries)

> _Observação:_ O REDO do ARIES "repete a história" (refaz todas as atualizações, inclusive de transações não confirmadas); usa steal/no-force; as operações de UNDO geram CLRs no log; a entrada por página suja com recLSN pertence à Tabela de Páginas Sujas, não à Tabela de Transações.

#### 2019 — Q64 (Transações aninhadas)

**Resposta: a)** Transação aninhada. [↩ voltar](#questão-64--transações-aninhadas-em-sistemas-distribuídos)

> _Observação:_ Transações aninhadas são construídas a partir de subtransações (filhas) que podem executar em paralelo em servidores diferentes.

### 2022

#### 2022 — Q35 (Indexação de arquivos)

**Resposta: a)** Árvore B+. [↩ voltar](#questão-35--indexação-de-arquivos-busca-exata-e-por-intervalo)

> _Observação:_ A árvore B+ atende buscas por igualdade e, graças às folhas ordenadas e encadeadas, buscas por intervalo; hash só é eficiente para igualdade, e árvores binárias/AVL não são adequadas a memória secundária.

#### 2022 — Q51 (Serializabilidade e recuperabilidade)

**Resposta: b)** Apenas II. [↩ voltar](#questão-51--escalonamentos-serializabilidade-e-recuperabilidade)

> _Observação:_ I é falsa (escalonamentos seriais são serializáveis e recuperáveis); II é verdadeira (todo serial é serializável); III é falsa (há escalonamentos não seriais serializáveis); IV é falsa (escalonamentos seriais são recuperáveis).

#### 2022 — Q52 (Classificação / margem máxima)

**Resposta: c)** Máquina de vetor de suporte. [↩ voltar](#questão-52--mineração-de-dados--classificação-classificador-de-margem-máxima)

> _Observação:_ A SVM escolhe o hiperplano separador de margem máxima, definido pelos vetores de suporte (pontos mais próximos).

#### 2022 — Q55 (Álgebra relacional)

**Resposta: e)** Exceto os produtos cujo preço é o maior existente no banco de dados. [↩ voltar](#questão-55--álgebra-relacional-autojunção-com-renomeação)

> _Observação:_ Um produto aparece no resultado se existir outro (CLONE) com preço estritamente maior; somente os produtos com o maior preço não têm tal par.

#### 2022 — Q64 (Problemas de concorrência)

**Resposta: e)** Atualização temporária. [↩ voltar](#questão-64--problemas-de-concorrência-em-transações)

> _Observação:_ É o problema da atualização temporária (leitura suja, dirty read), na terminologia de Elmasri e Navathe.

#### 2022 — Q67 (Estados de uma transação)

**Resposta: a)** Reiniciar ou matar a transação. [↩ voltar](#questão-67--estados-de-uma-transação-transação-abortada)

> _Observação:_ Segundo Silberschatz, uma transação abortada pode ser reiniciada (se a falha não decorreu de erro lógico interno) ou morta (killed).

### 2023

#### 2023 — Q39 (Arquivos ordenados)

**Resposta: d)** Apenas I e II. [↩ voltar](#questão-39--organização-de-arquivos-arquivos-ordenados)

> _Observação:_ Arquivos ordenados favorecem leitura em ordem e buscas por igualdade/intervalo no campo de ordenação (busca binária); III é falsa, pois hash não se aplica à organização ordenada (a técnica natural é a busca binária).

#### 2023 — Q41 (Índice trie)

**Resposta: e)** V – F – V. [↩ voltar](#questão-41--indexação-de-arquivo-com-árvore-trie)

> _Observação:_ Tries são eficientes para busca exata e por prefixo comum; buscas por sufixo ("inho") exigiriam percorrer toda a árvore (ou uma trie de sufixos/palavras invertidas).

#### 2023 — Q51 (Two-phase commit)

**Resposta: d)** Coordenador, participantes e coordenador. [↩ voltar](#questão-51--bancos-de-dados-distribuídos-protocolo-de-confirmação-em-duas-fases)

> _Observação:_ Na fase 1 o coordenador envia "prepare" e os participantes respondem "ready"/"cannot commit"; na fase 2 o coordenador envia a decisão global "commit"/"roll back".

#### 2023 — Q52 (Prevenção de deadlock)

**Resposta: a)** Apenas I e II. [↩ voltar](#questão-52--prevenção-de-deadlock-baseada-em-timestamp)

> _Observação:_ Wait-die e wound-wait decidem com base nos timestamps das transações; espera cautelosa e sem espera não usam timestamps.

#### 2023 — Q53 (Formas normais)

**Resposta: b)** Apenas I e III. [↩ voltar](#questão-53--normalização-relação-entre-2fn-3fn-e-fnbc)

> _Observação:_ As formas normais são cumulativas: FNBC ⇒ 3FN ⇒ 2FN; as recíprocas (2FN ⇒ 3FN, 3FN ⇒ FNBC) não valem em geral.

#### 2023 — Q68 (Transações distribuídas)

**Resposta: a)** plana. [↩ voltar](#questão-68--transações-distribuídas-transação-plana)

> _Observação:_ Em Coulouris et al., a transação distribuída plana acessa os servidores sequencialmente; a aninhada permite subtransações em paralelo.

### 2024

#### 2024 — Q51 (SQL / RIGHT OUTER JOIN)

**Resposta: d)** 5 tuplas. [↩ voltar](#questão-51--sql-autojunção-com-right-outer-join)

> _Observação:_ Pares casados (filho, pai): (2,1), (3,1), (4,3) = 3 tuplas; os itens 2 e 4, que não são pais de ninguém, aparecem do lado PAI com FILHO nulo = mais 2 tuplas; total 5.

#### 2024 — Q52 (Tratamento de deadlock)

**Resposta: b)** Grafo de espera. [↩ voltar](#questão-52--tratamento-de-deadlock-detecção--prevenção)

> _Observação:_ O grafo de espera (wait-for graph) detecta ciclos já formados; espera cautelosa, sem espera, wait-die e wound-wait são protocolos de prevenção.

#### 2024 — Q53 (Árvores B e B+)

**Resposta: b)** Apenas I, II e IV. [↩ voltar](#questão-53--indexação-com-árvores-b-e-b-ponteiros-de-dados)

> _Observação:_ Na árvore B todos os nós (internos e folhas) guardam ponteiros de dados; na B+ somente as folhas os guardam, e os nós internos têm apenas ponteiros de árvore.

## Conflitos e observações de verificação

Registro das divergências, ajustes e ressalvas encontrados ao cruzar as transcrições com os gabaritos oficiais:

### 2002–2007

- O texto extraído de `caderno_fundamentos_2002.pdf` e `caderno_fundamentos_2003.pdf` está ilegível (fontes Type3); esses cadernos foram lidos visualmente pelo PDF — nenhuma questão de BD neles.
- 2002 Q44: os símbolos de junção (⋈) se perderam no .txt; transcritos a partir da imagem do PDF.
- Chaves primárias sublinhadas no original (2003 Q42/Q43, 2004 Q42, 2005 Q42/Q43) foram indicadas entre `[ ]`, conferidas na imagem do PDF. Em 2004 Q42 as alternativas a) e c) diferem só no sublinhado (a: chave {CodPecaComposto, CodPecaComponente}; c: só CodPecaComposto).
- 2005 Q41: os símbolos "↠" (DMV) e "⊆" vieram mal extraídos; conferidos na imagem.
- 2006 Q45: a consulta do caderno tem erros de digitação (usa `sal` em vez de `salario` e falta o apóstrofo de fechamento em `'vendas`); transcrita como está. O gabarito oficial é e) (e não d), "formulada incorretamente"), ou seja, a banca desconsiderou esses erros.
- 2002 Q57 (2PL) está no meio de questões de Sistemas Operacionais, mas trata de transações/bloqueio em duas fases: incluída.
- 2005 Q27 (propriedades de árvore B de ordem n, caderno de Fundamentos): caso limite, incluída por ser a estrutura clássica de indexação em disco ("páginas").
- Excluídas (caso limite): 2002 Q35 (fundamentos, bloqueios/deadlock em sistema distribuído, de SO/SD); 2002 Q28, 2004 Q24 (tabela hash em memória, estruturas de dados); 2003 Q58 (formalismos de representação de conhecimento; só uma alternativa cita "descoberta de conhecimento em bases de dados"); 2004 Q47 (pergunta qual diagrama não é da UML; resposta: Diagramas ER, mas o tema é UML); 2004 Q65, 2006 Q70, 2007 Q68 (replicação/consistência em sistemas distribuídos/de arquivos, não BD); 2006 Q39/Q40 e 2007 Q36 (associações/multiplicidade/agregação em UML/OO).
- Nenhuma questão de BD anulada nesses anos (anuladas no gabarito: 2003 Q2, Q61, Q67, Q70; 2006 Q16, Q27; 2007 Q45, nenhuma de BD).
- Nenhuma discordância conceitual com o gabarito oficial nas questões incluídas.

### 2008–2013

- Dependem de figura (transcritas como descrição textual e marcadas com o aviso): 2008 Q1 (diagrama E-R), 2009 Q69 (diagrama E-R em notação pé de galinha), 2012 Q51 (diagrama E-R), 2012 Q56 (grafo de precedência), 2013 Q55 (diagrama E-R). Em 2010 Q69 (esquema EMPRESA com setas de chaves estrangeiras) e 2011 Q53 (tabelas das escalas S1/S2), a figura foi transcrita por completo em texto ou tabela, sem o aviso.
- Nenhuma das questões de BD selecionadas está anulada nos gabaritos de 2008 a 2013.
- 2012: o único gabarito disponível no repositório (`2012/gabarito_2012.pdf`) é o "GABARITO OFICIAL PROVISÓRIO". As respostas de 2012 foram conferidas contra ele.
- 2012 Q51: no caderno original, as alternativas b) e d) são idênticas, "EntAB (<u>idA</u>, <u>idB</u>, atrib1, atrib2, atrib3)". Na alternativa c), idA aparece sublinhado também em EntB, provavelmente para indicar a chave estrangeira. A transcrição mantém o original.
- 2012 Q56: possível divergência. A resposta oficial é a) "É serializável", mas e) "Possui uma agenda serial equivalente" também é verdadeira para um grafo de precedência acíclico, porque as duas afirmações são equivalentes. Foi mantida a resposta oficial.
- 2012 Q53: a consulta C3 está, no original, sem tabelas no FROM ("SELECT nome, salario FROM E.ecod = D.chefe;"). Foi transcrita como está; o erro parece proposital.
- 2008 Q2: a resposta oficial é e) (Isolamento e Durabilidade). Daria para argumentar que a situação I também envolve atomicidade, mas a leitura suja por T2 caracteriza violação de isolamento. Foi mantida a resposta oficial.
- 2011 Q51: a resposta oficial e) assume SALARIO sem nulos. Com NULL, `>= ALL` (C3) pode não retornar nenhuma linha.
- Dúvidas de escopo, incluídas: 2010 Q49 (Árvore B de ordem m com "registros", tratada no bloco de organização de arquivos e índices); 2010 Q48 e 2012 Q33/Q39 (organização de arquivos, métodos de acesso e pesquisa em arquivos, no estilo dos capítulos de armazenamento de Elmasri/Silberschatz).
- Dúvidas de escopo, excluídas, por serem de sistemas operacionais ou estruturas de dados puras: 2011 Q45 (arquivos: rewind, metadados, arquivos estruturados em árvore, com viés de SO); 2011 Q49 e 2012 Q37 (diretórios); 2013 Q22, Q24 e Q26 (alocação contígua e encadeada em disco, sistemas de arquivos virtuais); 2011 Q70 (Google File System, um sistema de arquivos distribuído); 2009 Q31 e 2011 Q23 (tabela hash como estrutura de dados); 2008 Q39–Q41 e demais questões de UML/OO.

### 2014–2018

- Nenhuma das questões incluídas depende de figura. Nenhuma foi anulada (as anuladas desses anos estão fora de BD: 2014 Q24/32/33; 2015 Q53/61; 2016 Q30/38/40/47; 2017 Q5/16/21/22/24/45; 2018 Q63).
- 2015 Q51: o sublinhado das chaves primárias foi conferido na imagem da página 19 do PDF e transcrito com `<ins>`. Na alternativa d), "X.NOME-HAVING" era hifenização da extração e foi corrigido para "X.NOME HAVING". As alternativas usam a sintaxe `A JOIN B JOIN C ... ON <todas as condições>`, que não é SQL padrão; transcrevi como está.
- 2016 Q52: o gabarito oficial (a, I e II) trata a IV ("pode referenciar outra chave estrangeira") como falsa. Ela é discutível, porque uma PK referenciada pode ser também FK na sua relação. Mantive o oficial.
- 2016 Q67: o tema vem de Sistemas Distribuídos (Coulouris: controle de concorrência otimista, validação backward, 2PL estrito). Incluí porque trata de transações e controle de concorrência.
- 2016 Q29 e 2017 Q34/Q35 estão na seção "Fundamentos da Computação", mas tratam de organização de arquivos e hashing em disco no sentido de BD (Elmasri/Ramakrishnan). Incluídas.
- 2017 Q52 (segurança multinível: poli-instanciação e filtragem) foi incluída como segurança de BD.
- 2017 Q34 d): "profundida global" está assim no original e foi mantido.
- Excluídas no limite do escopo (sistemas operacionais, arquitetura ou estrutura de dados, não BD): 2014 Q29, Q34 e Q35 (estrutura, metadados e operações de arquivos do SO) e Q44 (métodos de acesso à memória); 2015 Q29 (metadados no formato FITS) e Q35 (diretórios); 2016 Q34 (VFS); 2017 Q46 (FAT) e Q48 (RAID); 2018 Q26 (funções de hashing em memória, Ziviani) e Q34 (alocação de espaço em disco).
- Não discordo conceitualmente de nenhuma outra resposta oficial.

### 2019–2025

- Nenhuma questão anulada entre as selecionadas; nenhuma depende de figura.
- Nenhuma divergência conceitual com os gabaritos oficiais (2019, 2022, 2023, 2024). **2025 — gabarito deixado de fora**, a pedido (mesmo critério do arquivo de engenharia de software); o `gabarito_2025.pdf` é uma imagem sem camada de texto. As questões de 2025 aparecem só com enunciado e alternativas.
- 2022 Q55: os símbolos da álgebra relacional (π, σ, ×, ρ) vêm de fonte Symbol e somem no pdftotext; foram reconstruídos a partir dos códigos de glifo (F070/F073/F0B4/F072) e do próprio enunciado.
- Classificação oficial (2019 e 2022 trazem o componente no gabarito): "Banco de Dados" = 2019 Q51, Q52, Q55; 2022 Q51, Q52, Q55.
- Mineração de dados/aprendizado incluídos por estarem classificados como "Banco de Dados" no gabarito oficial: 2019 Q52 (k-means) e 2022 Q52 (SVM). A 2022 Q52 é, na prática, de aprendizado de máquina.
- Incluídas no limite do escopo (classificadas oficialmente como "Organização de Arquivos e Dados" ou "Sistemas Distribuídos", mas que tratam de tema de BD):
  - 2019 Q34 (busca de registros por chave: hash/trie/ABP), 2022 Q35 (índice B+), 2023 Q39 (arquivos ordenados), 2023 Q41 (trie como índice de arquivo): organização de arquivos e indexação.
  - 2022 Q64 (atualização temporária/leitura suja) e 2022 Q67 (estados da transação): oficialmente "Sistemas Distribuídos", mas são conteúdo típico de BD (Elmasri/Silberschatz).
  - 2019 Q64 (transação aninhada), 2023 Q68 (transação distribuída plana), 2025 Q69 (controle de concorrência otimista): transações em sistemas distribuídos (Coulouris/Tanenbaum).
- Excluídas no limite: 2019 Q29, 2022 Q34, 2024 Q44 (gerência de espaço/alocação em sistema de arquivos, SO); 2023 Q24, 2024 Q23, 2025 Q26 (hashing como estrutura de dados pura); 2023 Q40 (metadados de arquivo no SO); 2024 Q21 (busca sequencial em arquivo, análise de algoritmos); 2024 Q39 (arquivos/blocos em memória secundária, genérico); 2024 Q41 e 2025 Q39 (gestão arquivística de documentos); 2025 Q41 (busca full-text em sistemas de arquivos virtuais); 2023 Q62 e 2025 Q61 (árvores de decisão, IA); 2025 Q60 (reengenharia, cita esquema de BD apenas de passagem).
