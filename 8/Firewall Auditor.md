# Firewall Auditor

## Informações do Desafio

**Nome:** Firewall Auditor  

**Objetivo:**  
Identificar todas as portas TCP que estão aceitando conexões de qualquer IP (0.0.0.0/0) a partir de um dump de regras de firewall.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- rules.txt

---

## Hipóteses Iniciais

Ao analisar o enunciado, foi identificado que seria necessário interpretar regras de firewall no formato iptables.

Suspeita inicial:
- Filtrar regras com ação ACCEPT  
- Considerar apenas protocolo TCP  
- Identificar regras com origem 0.0.0.0/0  
- Extrair as portas associadas  

---

## Comandos Utilizados

### Visualização do arquivo

    cat rules.txt

---

### Filtragem por regras ACCEPT com protocolo TCP

    grep "ACCEPT" rules.txt | grep "tcp"

---

### Filtragem por origem aberta (qualquer IP)

    grep "ACCEPT" rules.txt | grep "tcp" | grep "0.0.0.0/0"

---

### Extração das portas

    grep "ACCEPT" rules.txt | grep "tcp" | grep "0.0.0.0/0" | grep -oE '[0-9]+$'

---

### Ordenação das portas

    grep "ACCEPT" rules.txt | grep "tcp" | grep "0.0.0.0/0" | grep -oE '[0-9]+$' | sort -n

---

## Descobertas

### Descoberta 1

O arquivo continha regras de firewall no formato iptables, incluindo ações como ACCEPT, DROP e REJECT.

---

### Descoberta 2

A ação ACCEPT representa regras que permitem conexões.

---

### Descoberta 3

A filtragem por protocolo TCP eliminou regras relacionadas a UDP e ICMP.

---

### Descoberta 4

A filtragem por origem 0.0.0.0/0 identificou regras abertas a qualquer endereço IP.

---

### Descoberta 5

As portas TCP abertas encontradas foram:

    4636
    11122
    26331
    29208
    47611
    63558

---

## Raciocínio Utilizado

1. Identificação do tipo de conteúdo (regras de firewall)  
2. Filtragem por regras que permitem conexões  
3. Restrição ao protocolo TCP  
4. Identificação de regras abertas para qualquer origem  
5. Extração das portas de destino  
6. Ordenação numérica dos resultados  
7. Montagem da resposta no formato solicitado  

---

## Flag

```text
FIAP{4636,11122,26331,29208,47611,63558}