# Roadmap — ARC.IA

Ideias de novas funcionalidades para a evolução do projeto. São propostas, sem prazo ou compromisso de implementação.

## Diagramas

- **Agrupamento por rede:** representar VPCs, subnets e zonas de disponibilidade como contêineres no diagrama.
- **Suporte a módulos Terraform:** expandir módulos locais e remotos para exibir os recursos que eles criam.
- **Separação por ambiente:** gerar um diagrama ou uma aba para cada ambiente (dev, homologação, produção).
- **Novos formatos de exportação:** PNG, SVG e Mermaid, além do `.drawio`.
- **Rótulos nas conexões:** indicar o tipo de relação entre os recursos.
- **Mais ícones:** ampliar a cobertura de tipos de recursos AWS.

## Novas fontes de código

- **CloudFormation, AWS SAM e CDK**, além de Terraform.
- **GitLab e Bitbucket**, além do GitHub.
- **Upload de arquivo `.zip`** para analisar projetos sem repositório remoto.

## Análise de arquitetura

- **Relatório Well-Architected:** organizar as recomendações pelos seis pilares, com prioridade e fonte.
- **Comparação entre versões:** mostrar o que mudou na arquitetura entre duas branches ou commits.
- **Estimativa de custos:** apresentar uma visão aproximada do custo mensal dos recursos identificados.
- **Sugestões em Terraform:** acompanhar cada recomendação com um exemplo de código.

## Integrações

- **Comentário automático em pull requests**, com o diagrama atualizado e o resumo das mudanças.
- **Atualização da documentação:** salvar o diagrama no próprio repositório analisado, por meio de um pull request.
- **Bot para Slack ou Microsoft Teams.**

## Experiência de uso

- **Interface web** para informar o repositório, visualizar o diagrama e baixar o arquivo.
- **Histórico de análises** por repositório.
- **Respostas em streaming** para acompanhar o andamento.
- **Memória de conversa** com o AgentCore Memory, para perguntas de acompanhamento sobre um diagrama.

## Sugestão de primeiros passos

1. Suporte a módulos Terraform
2. Agrupamento por rede
3. Comentário automático em pull requests
