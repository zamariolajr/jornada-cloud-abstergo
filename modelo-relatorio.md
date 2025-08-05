

# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 05/08/2025
**Empresa:** Abstergo Industries
**Responsável:** José Zamariola

---

## Introdução

Este relatório apresenta o processo de implementação inicial de serviços da AWS na empresa Abstergo Industries, realizado por José Zamariola. A empresa, que até então utilizava apenas infraestrutura local (on-premises), buscava soluções para reduzir custos operacionais, melhorar a disponibilidade de sistemas e modernizar sua arquitetura de TI. O projeto concentrou-se em três serviços essenciais da AWS: EC2, S3 e RDS.

---

## Descrição do Projeto

O projeto foi dividido em três etapas, cada uma focada na substituição de componentes críticos da infraestrutura local por soluções em nuvem, com benefícios imediatos de economia, escalabilidade e simplicidade de manutenção.

---

### Etapa 1:

* **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud)
* **Foco da ferramenta:** Substituição de servidores físicos por servidores em nuvem
* **Descrição de caso de uso:**
  Servidores físicos utilizados para rodar aplicações internas, gerando custos com energia, refrigeração e manutenção. Com o Amazon EC2, essas aplicações migradas para instâncias otimizadas para custo (como t4g.small com Amazon Linux), irá resultar em redução de despesas operacionais e maior disponibilidade. O uso de agendamento de desligamento automático fora do horário comercial também contribuirá para a economia.

---

### Etapa 2:

* **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
* **Foco da ferramenta:** Armazenamento seguro e escalável de arquivos corporativos
* **Descrição de caso de uso:**
  Arquivos importantes e backups em servidores de arquivos locais, com limitações de espaço e alto risco de falhas. O Amazon S3 foi será implementado para centralizar documentos, planilhas e arquivos operacionais com alta durabilidade e acesso controlado. Além disso, serão aplicadas políticas de ciclo de vida para mover arquivos pouco acessados para classes de armazenamento mais baratas, como S3 Glacier Instant Retrieval.

---

### Etapa 3:

* **Nome da ferramenta:** Amazon RDS (Relational Database Service)
* **Foco da ferramenta:** Banco de dados gerenciado com alta disponibilidade
* **Descrição de caso de uso:**
  Bancos de dados locais sujeitos a falhas e exigem manutenção manual. Com o Amazon RDS, é possível migrar os dados para um ambiente gerenciado com backups automáticos, alta disponibilidade (multi-AZ) e escalabilidade vertical sob demanda. Isso eliminará custos com licenciamento de sistemas operacionais e bancos de dados, além de reduzir o tempo gasto com administração de infraestrutura.

---

## Conclusão

A implementação dos serviços EC2, S3 e RDS na Abstergo Industries marcará o início bem-sucedido da jornada da empresa para a nuvem. Com essa mudança, serão alcançados os seguintes benefícios imediatos:

* Redução de custos com servidores físicos, manutenção e energia elétrica;
* Aumento da segurança e durabilidade no armazenamento de dados;
* Maior confiabilidade e desempenho dos bancos de dados críticos para o negócio.

Recomenda-se a expansão progressiva da arquitetura em nuvem, incluindo o uso de ferramentas de monitoramento (como CloudWatch), segurança (IAM, Backup), e possíveis automações (como AWS Lambda) conforme o amadurecimento do uso da nuvem na organização.

---

## Anexos

* EC2 - https://aws.amazon.com/pt/ec2/
* S3 - https://aws.amazon.com/pt/s3/
* RDS - https://aws.amazon.com/pt/rds/


---

**Assinatura do Responsável pelo Projeto:**
José Zamariola

---
