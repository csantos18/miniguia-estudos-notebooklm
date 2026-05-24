# Miniguia de Estudos com NotebookLM - Fundamentos de Cloud com AWS

## Contexto

Este projeto foi criado como parte do desafio da DIO sobre uso de Inteligência Artificial como ferramenta de aprendizagem ativa.

O tema escolhido para o caderno temático foi **Fundamentos de Cloud com AWS**, conectando conceitos de computação em nuvem, serviços essenciais da AWS, boas práticas de arquitetura, infraestrutura como código e atenção a custos.

O objetivo foi usar o NotebookLM como apoio para organizar fontes, gerar perguntas estratégicas, comparar respostas, identificar lacunas de entendimento e consolidar um miniguia de estudo.

## Objetivos de Estudo

- Compreender os conceitos fundamentais de computação em nuvem;
- Revisar serviços essenciais da AWS;
- Entender boas práticas de arquitetura em cloud;
- Relacionar segurança, custo, escalabilidade e automação;
- Criar prompts reutilizáveis para revisar o conteúdo;
- Documentar o raciocínio usado durante o estudo.

## Curadoria de Fontes

As fontes selecionadas foram materiais abertos e oficiais, usados como base para o caderno no NotebookLM.

| Fonte | Tipo | Uso no estudo |
|---|---|---|
| AWS Cloud Practitioner Essentials | Curso/documentação | Revisar conceitos de nuvem, regiões, zonas de disponibilidade e serviços principais |
| AWS Well-Architected Framework | Documentação | Entender boas práticas e pilares de arquitetura |
| AWS CloudFormation User Guide | Documentação | Estudar infraestrutura como código |
| AWS Free Tier | Página oficial | Revisar cuidados com custos e uso gratuito |
| AWS Documentation | Documentação geral | Consultar serviços e termos técnicos |

Links das fontes:

- https://aws.amazon.com/training/digital/aws-cloud-practitioner-essentials/
- https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
- https://aws.amazon.com/free/
- https://docs.aws.amazon.com/

## Engenharia de Prompts

Durante o estudo, foram testadas perguntas com diferentes níveis de detalhe para extrair respostas mais úteis do NotebookLM.

### Prompt 1

```text
Explique os principais conceitos de computação em nuvem para uma pessoa iniciante, usando exemplos simples.
```

**Resultado esperado:** visão geral sobre nuvem, escalabilidade, pagamento sob demanda e serviços gerenciados.

**Observação:** resposta útil para introdução, mas muito ampla. Foi necessário pedir exemplos práticos para fixar melhor.

### Prompt 2

```text
Com base nas fontes enviadas, compare os pilares do AWS Well-Architected Framework e explique por que eles são importantes em projetos reais.
```

**Resultado esperado:** comparação entre excelência operacional, segurança, confiabilidade, eficiência de performance, otimização de custos e sustentabilidade.

**Observação:** esse prompt trouxe uma resposta mais estruturada e conectada com tomada de decisão técnica.

### Prompt 3

```text
Crie um resumo de estudo sobre AWS CloudFormation, explicando o que é uma stack, o que é um template e quais cuidados devo ter antes de criar recursos.
```

**Resultado esperado:** resumo sobre infraestrutura como código, templates, stacks e risco de custos.

**Observação:** a resposta ficou melhor quando o prompt pediu cuidados antes da criação dos recursos.

### Prompt 4

```text
Gere 10 perguntas de revisão sobre fundamentos de AWS, com respostas curtas e exemplos práticos.
```

**Resultado esperado:** perguntas para revisar o conteúdo de forma ativa.

**Observação:** útil para transformar leitura em prática. As perguntas ajudaram a identificar pontos que ainda precisavam de revisão.

## Cicatrizes e Troubleshooting

Durante o uso da IA, alguns pontos exigiram ajustes:

- Prompts muito genéricos geraram respostas superficiais;
- Foi necessário pedir exemplos práticos para melhorar a compreensão;
- Algumas respostas precisaram ser confrontadas com a fonte original;
- Termos parecidos, como template, stack e recurso, precisaram ser separados em perguntas diferentes;
- A parte de custos exigiu atenção especial, pois nem todo recurso usado em laboratório é gratuito.

## Miniguia de Estudo

### 1. Computação em Nuvem

Computação em nuvem é o uso de recursos de tecnologia, como servidores, armazenamento, bancos de dados e redes, por meio da internet. Em vez de comprar e manter infraestrutura física, a empresa usa serviços sob demanda.

Principais vantagens:

- Escalabilidade;
- Pagamento conforme o uso;
- Maior velocidade para criar ambientes;
- Redução de manutenção física;
- Acesso a serviços gerenciados.

### 2. Fundamentos da AWS

A AWS organiza sua infraestrutura global em regiões e zonas de disponibilidade.

- **Região:** área geográfica onde os serviços são disponibilizados;
- **Zona de disponibilidade:** datacenter ou conjunto de datacenters dentro de uma região;
- **Serviço gerenciado:** serviço em que parte da administração fica sob responsabilidade da AWS.

### 3. Boas Práticas de Arquitetura

O AWS Well-Architected Framework ajuda a avaliar soluções em nuvem com base em pilares importantes:

- Excelência operacional;
- Segurança;
- Confiabilidade;
- Eficiência de performance;
- Otimização de custos;
- Sustentabilidade.

Esses pilares ajudam a criar soluções mais seguras, resilientes, eficientes e alinhadas ao negócio.

### 4. Infraestrutura como Código

Infraestrutura como código significa descrever recursos de infraestrutura usando arquivos versionados.

No AWS CloudFormation, os recursos são definidos em templates YAML ou JSON. Esses templates são usados para criar stacks, que representam conjuntos de recursos provisionados na AWS.

Benefícios:

- Padronização;
- Reutilização;
- Histórico de mudanças;
- Menos erro manual;
- Facilidade para replicar ambientes.

### 5. Custos e Free Tier

Mesmo em estudos, é importante verificar se o recurso escolhido faz parte do nível gratuito da AWS.

Boas práticas:

- Verificar se existe indicação de Free Tier;
- Conferir região e tipo de recurso;
- Evitar deixar recursos ligados sem necessidade;
- Apagar recursos criados em laboratório;
- Consultar a página de preços antes de provisionar.

## Glossário

| Termo | Significado |
|---|---|
| Cloud Computing | Uso de recursos de tecnologia pela internet |
| AWS | Plataforma de serviços de nuvem da Amazon |
| Região | Local geográfico onde serviços AWS são oferecidos |
| Zona de disponibilidade | Estrutura isolada dentro de uma região |
| EC2 | Serviço de servidores virtuais |
| S3 | Serviço de armazenamento de objetos |
| IAM | Serviço de gerenciamento de identidade e acesso |
| CloudFormation | Serviço de infraestrutura como código da AWS |
| Template | Arquivo que descreve recursos a serem criados |
| Stack | Conjunto de recursos criados por um template |
| Free Tier | Camada gratuita da AWS com limites de uso |
| Well-Architected | Framework de boas práticas para arquitetura em nuvem |

## Prompts Reutilizáveis

```text
Explique este tema como se eu estivesse começando agora, usando exemplos simples e evitando termos complicados.
```

```text
Crie um resumo em tópicos com os conceitos mais importantes das fontes enviadas.
```

```text
Monte uma tabela comparando os principais serviços AWS citados nas fontes, incluindo finalidade e exemplo de uso.
```

```text
Gere perguntas de revisão com respostas curtas para eu testar meu entendimento.
```

```text
Aponte possíveis dúvidas ou confusões que uma pessoa iniciante pode ter sobre este conteúdo.
```

```text
Crie um glossário com os principais termos técnicos e definições simples.
```

```text
Com base nas fontes, explique quais cuidados devo ter para evitar custos inesperados na AWS.
```

## Conclusão

O uso do NotebookLM ajudou a transformar fontes técnicas em um material de estudo mais organizado. A prática mostrou que a IA gera melhores resultados quando recebe fontes confiáveis, perguntas bem definidas e pedidos objetivos.

Além de estudar o conteúdo de AWS, o projeto reforçou a importância de registrar o processo de aprendizagem, incluindo perguntas, ajustes, dificuldades e decisões tomadas ao longo do estudo.

## Estrutura do Repositório

```text
.
├── README.md
├── images/
├── notes/
│   └── estudo-ativo.md
└── sources/
    └── fontes.md
```
