# Roteamento Estratégico (VLSM)

## Informações do Desafio

**Nome:** Roteamento Estratégico  

**Objetivo:**  
Analisar a divisão de uma rede utilizando VLSM e identificar o endereço de broadcast da sub-rede atribuída ao setor de RH.

**Data da Resolução:**  
29/05/2026  

---

## Informações Iniciais

A rede fornecida foi:

192.168.10.0/24

Setores e requisitos:

- Engenharia: 60 hosts  
- RH: 30 hosts  
- Financeiro: 25 hosts  
- TI: 10 hosts  

---

## Hipóteses Iniciais

- Utilizar VLSM (Variable Length Subnet Masking) para dividir a rede.
- Alocar sub-redes conforme necessidade de cada setor.
- Evitar desperdício de IPs.
- Descobrir o broadcast da sub-rede do setor de RH.

---

## Metodologia Utilizada

### 1. Ordenação dos setores

Para aplicar VLSM corretamente, organiza-se do maior para o menor:

60 → Engenharia  
30 → RH  
25 → Financeiro  
10 → TI  

---

### 2. Cálculo do tamanho das sub-redes

Foi utilizado o conceito de potências de 2 para definir o tamanho adequado.

Engenharia (60 hosts):  
2⁶ = 64 → /26  

RH (30 hosts):  
2⁵ = 32 → /27  

Financeiro (25 hosts):  
2⁵ = 32 → /27  

TI (10 hosts):  
2⁴ = 16 → /28  

---

### 3. Distribuição das sub-redes

Rede base:

192.168.10.0/24

---

#### Engenharia (/26)

Faixa: 192.168.10.0 – 192.168.10.63  

- Rede: 192.168.10.0  
- Primeiro host: 192.168.10.1  
- Último host: 192.168.10.62  
- Broadcast: 192.168.10.63  

---

#### RH (/27)

Próximo bloco inicia após Engenharia:

Faixa: 192.168.10.64 – 192.168.10.95  

- Rede: 192.168.10.64  
- Primeiro host: 192.168.10.65  
- Último host: 192.168.10.94  
- Broadcast: 192.168.10.95  

---

#### Financeiro (/27)

Faixa: 192.168.10.96 – 192.168.10.127  

- Broadcast: 192.168.10.127  

---

#### TI (/28)

Faixa: 192.168.10.128 – 192.168.10.143  

- Broadcast: 192.168.10.143  

---

## Comandos Utilizados (validação)

Para validar o cálculo:

ipcalc 192.168.10.64/27

Saída relevante:

Broadcast: 192.168.10.95

---

## Descobertas

- A rede não pode ser dividida igualmente, sendo necessário usar VLSM.
- A ordem de alocação influencia diretamente no resultado.
- Cada sub-rede deve ter capacidade mínima suficiente para seus hosts.
- O endereço de broadcast é o último IP da faixa da sub-rede.
- O setor de RH corresponde à segunda sub-rede alocada.

---

## Raciocínio Utilizado

1. Identificação da rede base (/24)  
2. Ordenação dos setores  
3. Cálculo do tamanho das sub-redes  
4. Conversão para máscaras CIDR  
5. Distribuição sequencial  
6. Identificação da sub-rede do RH  
7. Determinação do broadcast  
8. Validação com ipcalc  

---

## Flag

FIAP{192.168.10.95}

---

## Prints Necessários

- Enunciado do desafio  
- Organização dos setores  
- Cálculo das sub-redes  
- Comando ipcalc  
- Resultado do broadcast  
- Flag final  

---

## Resumo

O desafio consistiu na divisão de uma rede utilizando VLSM para atender diferentes setores com quantidades específicas de hosts. Após ordenar os requisitos, foram realizados cálculos baseados em potências de 2 para definir o tamanho mínimo de cada sub-rede. As redes foram distribuídas sequencialmente a partir da base 192.168.10.0/24. O setor de RH foi alocado na segunda sub-rede, cujo endereço de broadcast foi identificado como 192.168.10.95.