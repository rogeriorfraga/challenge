# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 11/01/2026
Empresa: Abstergo Industries 
Responsável: Rogerio R Fraga

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries , realizado por Rogerio R Fraga. O objetivo do projeto foi elencar 3 serviÃ§os AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos especí­ficos. A seguir, serão descritas as etapas do projeto:

Etapa 1: AWS CloudFront (CDN)
Foco da ferramenta: reduzir custo e carga do ambiente atual do site, melhorando desempenho e disponibilidade.
Descrição de caso de uso: Colocar o CloudFront na frente do site (e de arquivos estáticos como imagens, CSS, JS e downloads).
Efeito imediato: grande parte do tráfego passa a ser atendida por cache na borda, reduzindo consumo de banda e esforço dos servidores on-premises (menos CPU/RAM/IO e menos necessidade de “aumentar máquina” por pico).
Pode manter o site onde está no início (on-prem) e ainda assim usar CloudFront como camada de distribuição.

Etapa 2: Amazon S3 (armazenamento de objetos)
Foco da ferramenta: reduzir custo de armazenamento e simplificar gestão de arquivos (especialmente logs, relatórios, assets do site, backups/exportações).
Descrição de caso de uso: Migrar conteúdos estáticos do site e/ou repositórios de arquivos (ex.: PDFs, imagens, pacotes, relatórios, dumps de banco) para o S3.
Efeito imediato: diminui dependência de storage local caro (SAN/NAS), reduz crescimento descontrolado de disco nos servidores e habilita políticas simples de retenção/expiração (ex.: mover versões antigas/arquivos pouco acessados).

Combina muito bem com a Etapa 1: CloudFront + S3 para entregar conteúdo com baixo custo e alta performance.

Etapa 3: Amazon RDS (banco de dados gerenciado)
Foco da ferramenta: reduzir custo operacional e risco (manutenção, patching, backups) do banco on-premises, com ganho de previsibilidade.
Descrição de caso de uso: Migrar o banco do ambiente local para o Amazon RDS (motor compatível com o atual, quando aplicável).
Efeito imediato: elimina parte do custo de operação (rotinas de backup, janelas de manutenção, alta disponibilidade, substituição de hardware, tempo de equipe) e reduz indisponibilidade por falha de infraestrutura local.
Começa com uma migração “simples” (lift-and-shift lógico) e depois otimiza tamanho/armazenamento conforme uso real.

## Conclusão
A implementação de CloudFront, S3 e RDS tem como esperado redução de custo imediata (banda/infra do site, storage local e esforço de operação do banco), além de aumentar eficiência e produtividade com serviços gerenciados e escaláveis. Recomenda-se a continuidade da utilização das ferramentas implementadas e a evolução gradual da migração dos servidores on-premises conforme priorização de sistemas.

Rogerio R Fraga