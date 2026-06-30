# ☁️ Anotações de Aprendizado: Infraestrutura e Gerenciamento de EC2 na AWS

Este repositório foi criado para consolidar os conhecimentos adquiridos durante as aulas práticas e teóricas do bootcamp da DIO. O objetivo é documentar os conceitos fundamentais de computação, armazenamento, backup e ciclo de vida de recursos na Amazon Web Services (AWS), servindo como material de apoio para futuras implementações (como o deploy de aplicações backend).

---

## 🖥️ 1. Gerenciamento de Instâncias EC2

### O que é?
O **Amazon EC2 (Elastic Compute Cloud)** é o serviço da AWS que fornece capacidade de computação em nuvem segura e redimensionável. Na prática, ele funciona como um servidor ou computador virtual (chamado de "instância") rodando nos data centers da AWS.

### Para que serve?
Serve para rodar aplicações, serviços ou bancos de dados na internet. No contexto de desenvolvimento de software (como uma API criada em Java Spring Boot), o EC2 é a máquina Linux onde o arquivo `.jar` da aplicação será executado e disponibilizado para o mundo.

* **Tipo de Instância (`t2.micro`):** Escolha ideal para ambientes de aprendizado e testes por ser elegível ao *Free Tier* (nível gratuito da AWS).
* **Segurança com Security Groups:** Funciona como um firewall virtual que controla o tráfego que entra e sai da instância. Para um ambiente seguro, liberamos a porta `22` (SSH) apenas para o IP da nossa máquina local (manutenção) e a porta da aplicação (ex: `8080`) para o público geral acessar a API.

![Diagrama de Infraestrutura EC2](images/diagrama-ec2.png)

---

## 💾 2. Volumes EBS e Snapshots

### O que é?
O **Amazon EBS (Elastic Block Store)** é o serviço de armazenamento em bloco de alto desempenho da AWS, feito para ser usado com o EC2. Ele funciona exatamente como o "SSD" ou "Disco Rígido" virtual do servidor. O **Snapshot**, por sua vez, é uma foto instantânea (backup) desse disco em um momento específico.

### Para que serve?
O EBS serve para guardar o sistema operacional, os arquivos do projeto e os dados que precisam persistir mesmo se o servidor EC2 for desligado.

O **Snapshot** serve como a nossa principal linha de defesa e backup. Ele possui características cruciais para o mercado:
* **Backup Incremental:** O primeiro snapshot copia o disco inteiro, mas os próximos salvam apenas os blocos de dados que foram alterados desde o último backup. Isso economiza muito espaço e reduz custos na nuvem.
* **Armazenamento Seguro:** Por baixo dos panos, a AWS armazena os snapshots no ecossistema do Amazon S3, garantindo altíssima durabilidade (99.999999999% de proteção contra perdas).
* **Boas Práticas de Custo:** Durante a criação do EC2, é fundamental manter a opção *Delete on Termination* ativa para o volume principal, garantindo que o disco seja apagado junto com a instância quando ela for destruída, evitando cobranças surpresas.

![Diagrama de Volumes e Snapshots](images/diagrama-snapshots.png)

---

## 🚀 3. Criação e Uso de Imagens AMI

### O que é?
A **AMI (Amazon Machine Image)** é uma imagem de máquina gerenciada pela AWS que fornece as informações necessárias para iniciar uma instância EC2. Na prática, ela funciona como um "molde", "template" ou "carimbo" completo de um servidor.

### Para que serve?
Serve para automatizar e acelerar a criação de novos servidores idênticos, garantindo padronização e escalabilidade.

Imagine o cenário real: passamos horas configurando um servidor Linux, instalando a versão correta do Java JDK, configurando variáveis de ambiente e preparando o ambiente para o nosso gerenciador de estoque. Em vez de repetir todo esse trabalho manual caso precisemos de mais servidores, nós criamos uma **AMI a partir do Snapshot** daquela máquina.

A partir dessa AMI, podemos disparar 2, 5 ou 10 novas instâncias EC2 idênticas em segundos, com todo o software já instalado e pronto para rodar.

![Fluxo de Criação de AMIs](images/diagrama-ami.png)

---

## 🎯 Conclusão e Insights

A compreensão do ecossistema do EC2, EBS e AMI é a base para qualquer profissional de desenvolvimento que deseja trabalhar com a cultura Cloud/DevOps. Dominar esses conceitos garante a criação de arquiteturas que não apenas funcionam, mas que são **seguras**, **resilientes a falhas** (através de Snapshots) e **altamente escaláveis** (através de AMIs).